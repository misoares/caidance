---
name: cAIdance/feature-implement
description: cAIdance Phase 4 — execute tasks from tasks.edn one at a time, with language-aware tooling when available, persisting status and modified files after each
---

# cAIdance Phase 4: Implement

Executes tasks from `tasks.edn` one at a time, persisting status and modified files after each.

---

## Trigger

`cAIdance:implement [task-id ...]`

The task-id arguments are optional. When provided, only those tasks are candidates for execution (they must still satisfy dependency rules). When omitted, all ready tasks are candidates.

## Statechart

```edn
{:statechart/id :cAIdance/implement
 :initial :reading

 :states
 {:reading
  {:entry {:action "read features/<feature>/tasks.edn; read features/<feature>/spec.allium — both required before any work begins"}
   :on    {:empty       {:target :aborted}
           :in-progress {:target :resuming}
           :present     {:target :building-ready-set}}}

  :resuming
  {:entry {:action "target the :in-progress task; re-execute from scratch"}
   :on    {:done {:target :dispatching}}}

  :building-ready-set
  {:entry {:action "collect :pending tasks whose deps are all :done or :skipped; filter by requested task-ids if provided"}
   :on    {:ready    {:target :dispatching}
           :no-ready {:target :reporting-stuck}}}

  :dispatching
  {:entry {:action "pick first ready task in file order; write :status=:in-progress to tasks.edn; read spec.allium rules whose :spec-ref matches task :meta; detect implementation language from task :meta :layer and file paths"}
   :on    {:clojure     {:target :checking-repl}
           :frontend    {:target :checking-frontend-tools}
           :generic     {:target :executing-generic}}}

  ;; ── Clojure path (activates when clojure-mcp tools are available) ─────────

  :checking-repl
  {:entry {:action "check if mcp__clojure-mcp__list_nrepl_ports tool is available; if yes, call it to verify nREPL is reachable; if tool not available, fall through to :executing-generic"}
   :on    {:repl-available {:target :executing-clojure}
           :repl-missing   {:target :waiting-for-repl}
           :no-mcp-tools   {:target :executing-generic}}}

  :waiting-for-repl
  {:entry {:action "tell user: nREPL required for Clojure MCP tooling — start a REPL, then confirm; or proceed without MCP tools"}
   :on    {:user-confirmed {:target :checking-repl}
           :proceed-generic {:target :executing-generic}}}

  :executing-clojure
  {:entry {:action "implement using mcp__clojure-mcp__clojure_edit and mcp__clojure-mcp__clojure_edit_replace_sexp; enforce spec.allium requires: as guards, ensures: as side effects, traces: as fn call targets, @guidance as structural hints; track all file paths"}
   :on    {:written {:target :verifying-clojure}}}

  :verifying-clojure
  {:entry {:action "eval (require 'the.namespace :reload) via mcp__clojure-mcp__clojure_eval; if compile error → fix and retry; if ok → proceed"}
   :on    {:ok    {:target :testing-clojure}
           :error {:target :executing-clojure}}}

  :testing-clojure
  {:entry {:action "if task :meta :layer = :test — eval (clojure.test/run-tests 'the.test-ns); all tests must pass; if failures → fix and retry"}
   :on    {:pass    {:target :confirming}
           :failure {:target :executing-clojure}
           :no-test {:target :confirming}}}

  ;; ── Frontend path (activates when next-devtools tools are available) ───────

  :checking-frontend-tools
  {:entry {:action "check if mcp__next-devtools__init tool is available; if yes, call it to establish session; if tool not available, fall through to :executing-generic"}
   :on    {:ready      {:target :executing-frontend}
           :missing    {:target :waiting-for-dev-server}
           :no-mcp-tools {:target :executing-generic}}}

  :waiting-for-dev-server
  {:entry {:action "tell user: frontend dev server required for MCP verification — start it, then confirm; or proceed without MCP tools"}
   :on    {:user-confirmed {:target :checking-frontend-tools}
           :proceed-generic {:target :executing-generic}}}

  :executing-frontend
  {:entry {:action "fetch relevant framework docs via MCP tools if available; read project design system docs (DESIGN.md, design tokens, screen mockups) if they exist in the project; implement using Write (new files) or Edit (modifications); enforce spec.allium requires:/ensures:/traces:/@guidance; track all file paths"}
   :on    {:written {:target :verifying-frontend}}}

  :verifying-frontend
  {:entry {:action "use mcp__next-devtools__browser_eval to load the affected page; check for hydration errors, console errors, and visual correctness; if errors → fix and retry"}
   :on    {:ok    {:target :confirming}
           :error {:target :executing-frontend}}}

  ;; ── Generic path (always available) ───────────────────────────────────────

  :executing-generic
  {:entry {:action "implement using Write (new files) or Edit (modifications); enforce spec.allium requires:/ensures:/traces:/@guidance; read project design docs if task is UI-related and docs exist; track all file paths"}
   :on    {:done {:target :confirming}}}

  ;; ── Shared confirmation / persistence ─────────────────────────────────────

  :confirming
  {:entry {:action "present work; summarise spec.allium clauses satisfied; ask user: task <id> complete — mark done?"}
   :on    {:confirmed {:target :persisting}
           :rejected  {:target :dispatching}}}

  :persisting
  {:entry {:action "write :status=:done and :files-modified=[actual paths] to tasks.edn"}
   :on    {:done {:target :checking-completion}}}

  :checking-completion
  {:on {:all-done   {:target :complete}
        :more-ready {:target :dispatching}
        :stuck      {:target :reporting-stuck}}}

  :reporting-stuck
  {:entry {:action "report which tasks are stuck and what deps they are waiting on; stop"}}

  :complete
  {:entry {:action "report: all tasks in scope done or skipped; list files modified; suggest running /simplify on modified files; suggest cAIdance:close to finalize the feature"}}

  :aborted
  {:entry {:action "tell user: tasks.edn empty or missing — run cAIdance:plan first"}}}

 :data
 {:status-transitions
  [[:pending     :in-progress "automatic — before work begins"]
   [:in-progress :done        "user confirms"]
   [:pending     :skipped     "user request — intentional bypass"]
   [:in-progress :blocked     "user request — external blocker"]
   [:blocked     :pending     "user request — blocker resolved"]
   [:blocked     :skipped     "user request — task abandoned"]]

  :guards
  {:clojure  "task :meta :layer ∈ #{:db :domain :schema :backend :test} AND file extension ∈ #{.clj .cljc .cljs} AND clojure-mcp tools detected"
   :frontend "task :meta :layer = :frontend AND (next-devtools tools detected OR file extension ∈ #{.ts .tsx .jsx .vue .svelte})"
   :generic  "fallback — always available; used when no specialized MCP tools detected or for non-specialized layers"}

  :spec-alignment
  {:requires: "→ precondition / guard clause / 4xx response"
   :ensures:  "→ observable outcome: DB write, response field, notification, status change"
   :traces:   "→ must call the cited fn; never re-implement inline"
   :@guidance "→ naming, HTTP method, structural decisions"}

  :invariants
  ["read spec.allium before any task execution"
   "mark :in-progress in tasks.edn before any file changes"
   "prefer MCP tools when available; fall back to Write/Edit gracefully"
   "read project design docs before any UI work if they exist"
   "never batch multiple tasks before user confirmation"
   "track every file path touched in :files-modified"
   "spec violation → surface to user, do not silently skip"]}}
```
