---
name: cAIdance/feature-plan
description: cAIdance Phase 3 — decompose spec.allium into a dependency-ordered task graph (tasks.edn) with :meta that implement can dispatch on
---

# cAIdance Phase 3: Plan

Reads `spec.allium` from the active feature folder and produces `tasks.edn` — a dependency-ordered graph of implementation tasks.

---

## Trigger

`cAIdance:plan`

## Statechart

```edn
{:statechart/id :cAIdance/plan
 :initial :reading-spec
 :states
 {:reading-spec      {:entry {:action "read features/<feature-name>/spec.allium"}
                      :on    {:empty   {:target :aborted}
                              :present {:target :reading-tasks}}}
  :reading-tasks     {:entry {:action "read features/<feature-name>/tasks.edn"}
                      :on    {:has-progress {:target :confirming-replan}
                              :pending-only  {:target :decomposing}
                              :missing       {:target :decomposing}}}
  :confirming-replan {:entry {:action "warn: replanning resets all progress and intentional decisions; ask confirmation"}
                      :on    {:confirmed {:target :decomposing}
                              :cancelled  {:target :done}}}
  :decomposing       {:entry {:action "decompose spec into topologically-sorted flat task vector following the decomposition rules and :meta contract below"}
                      :on    {:done {:target :writing}}}
  :writing           {:entry {:action "write task vector to tasks.edn"}
                      :on    {:done {:target :done}}}
  :aborted           {:entry {:action "tell user: spec.allium empty or missing; run cAIdance:spec or cAIdance:elicit first"}}
  :done              {}}

 :data
 {:task-schema
  {:id          "keyword — unique within this feature, e.g. :create-schema, :submit-handler"
   :description "string — what this task produces, written as an imperative"
   :deps        "vector of task :id keywords this task depends on"
   :status      ":pending (initial) | :in-progress | :done | :skipped | :blocked"
   :files-modified "vector of file paths — empty initially, populated by implement"
   :meta        "map — required fields described in :meta-contract below"}

  :meta-contract
  {:layer    "keyword — required; one of: :migration :schema :db :domain :backend :test :frontend
              implement uses this to dispatch: :clojure path for #{:migration :schema :db :domain :backend :test}; :frontend path for :frontend; :generic for anything else"
   :spec-ref "string — required; which spec.allium construct(s) this task implements, e.g. 'entity Order', 'rule ProcessOrder', 'surface OrderDashboard'; implement reads the cited spec section to enforce requires:/ensures:/traces:/@guidance alignment"
   :test-ns  "string — optional; if :layer = :test, the test namespace to run"
   :notes    "string — optional; any decomposition context that helps implement"}

  :decomposition-rules
  ["one entity with transitions → at minimum: migration task + schema task + domain task"
   "one rule → at minimum: domain logic task; if rule has traces: → task must note the traced fn"
   "one surface → at minimum: handler/route task + frontend/UI task"
   "one contract → integration task connecting the contract's demands/fulfils"
   "one config block → ensure config values are wired into tasks that reference them"
   "invariants → may generate test tasks or be noted as :meta :notes on relevant tasks"
   "topological sort: migrations before schemas before domain before handlers before frontend before tests"
   "granularity: each task should be completable in one implement cycle (one file or tightly coupled set)"]}}
```
