---
name: cAIdance/feature-close
description: cAIdance Phase 5 — close a completed feature: update project state, propose learnings for persistence, suggest system-knowledge refresh if domain changed
---

# cAIdance Phase 5: Close

Finalizes a completed feature by updating project state and capturing learnings.

Trigger: `cAIdance:close`

## Statechart

```edn
{:statechart/id :cAIdance/close
 :initial :reading-tasks
 :states
 {:reading-tasks      {:entry {:action "read features/<feature>/tasks.edn; verify all tasks :done or :skipped"}
                       :on    {:incomplete {:target :aborted}
                               :complete   {:target :scanning-artifacts}}}
  :scanning-artifacts {:entry {:action "collect :files-modified across all tasks; read spec.allium to recall intended scope; identify what was hard, surprising, or non-obvious during implementation — these are learning candidates"}
                       :on    {:done {:target :updating-project-state}}}
  :updating-project-state
  {:entry {:action "look for project state tracking: CLAUDE.md status sections, state.md, CHANGELOG, or equivalent; update with: feature name, completion date, key files created/modified, any deferred items or known limitations discovered during implementation; if no state file exists, report completion summary to user instead"}
   :on    {:done {:target :proposing-learnings}}}
  :proposing-learnings
  {:entry {:action "for each surprising or non-obvious finding: propose persisting it (memory file, CLAUDE.md addition, or project doc — whichever fits the project's persistence model); include: what was learned, why it matters for future work; ask user approval before writing anything"}
   :on    {:approved {:target :writing-learnings}
           :skipped  {:target :suggesting-refresh}}}
  :writing-learnings
  {:entry {:action "write approved learnings to the project's persistence system (memory files, CLAUDE.md, docs — whatever the user confirmed)"}
   :on    {:done {:target :suggesting-refresh}}}
  :suggesting-refresh
  {:entry {:action "if :files-modified includes domain logic, DB schema, or core API files → suggest refreshing system documentation (VSM, architecture docs, API docs) to capture structural changes; this is a suggestion, not an action"}
   :on    {:done {:target :done}}}
  :done
  {:entry {:action "report: feature closed; list what was updated and what was suggested"}}
  :aborted
  {:entry {:action "tell user: not all tasks are :done or :skipped — finish implementation first then re-run cAIdance:close"}}}}
```
