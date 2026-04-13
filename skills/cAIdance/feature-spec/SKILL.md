---
name: cAIdance/feature-spec
description: cAIdance Phase 2 — distill prompt.md into a structured Allium v3 behavioral spec that downstream phases (validate, plan, implement) can consume
---

# cAIdance Phase 2: Spec

## Statechart

```edn
{:statechart/id :cAIdance/spec
 :initial :reading
 :states
 {:reading    {:entry {:action "read features/<feature-name>/prompt.md"}
               :on    {:empty   {:target :aborted}
                       :present {:target :distilling}}}
  :distilling {:entry {:action "invoke nucleus-allium :distilling with prompt.md content; produce Allium v3 spec following the downstream contract below; write output to features/<feature-name>/spec.allium"}
               :on    {:done {:target :done}}}
  :aborted    {:entry {:action "tell user: prompt.md is empty or missing; fill it first, or use cAIdance:elicit for conversational exploration"}}
  :done       {:entry {:action "tell user: spec.allium written — run cAIdance:validate"}}}

 :data
 {:downstream-contract
  "The spec must be consumable by cAIdance:plan and cAIdance:implement. This means:

   FOR PLAN (tasks.edn generation):
   - Every entity with a lifecycle (transitions block) → generates DB/schema tasks
   - Every rule → generates a domain logic task
   - Every surface → generates a handler + UI task
   - Every contract → generates an integration task
   - Plan uses these to build the dependency graph

   FOR IMPLEMENT (task execution):
   - traces: clauses → implement must call the cited fn, not re-implement inline
   - requires: clauses → implement generates guard/precondition code
   - ensures: clauses → implement generates observable outcomes (DB writes, responses)
   - @guidance blocks → implement follows naming, HTTP method, structural hints
   - surface blocks → implement builds UI matching the exposes/provides declarations
   - config blocks → implement uses declared parameters with their defaults

   CHECKLIST — the distilled spec SHOULD include where applicable:
   □ entities with typed fields and transitions for any lifecycle status
   □ when-qualified fields for state-dependent presence
   □ rules with when/requires/ensures for every behavioral trigger
   □ traces: referencing existing project fns the rule should call (not re-implement)
   □ surfaces with facing/context/exposes/provides for every UI or API boundary
   □ contracts for any reusable obligation pattern
   □ config for tunable parameters with sensible defaults
   □ @guidance for implementation hints that don't fit requires/ensures
   □ invariants for system-wide properties that must never be violated"}}
```
