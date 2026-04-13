---
name: cAIdance/feature-elicit
description: cAIdance Phase 1.5 — conversational spec elicitation via nucleus-allium :eliciting before writing spec.allium
---

# cAIdance Phase 1.5: Elicit

Trigger: `cAIdance:elicit <feature-name>`

## Statechart

```edn
{:statechart/id :cAIdance/elicit
 :initial :reading
 :states
 {:reading   {:entry {:action "read features/<feature-name>/prompt.md if present; treat as optional seed context"}
              :on    {:present {:target :eliciting :actions [{:seed "prompt.md content → initial context"}]}
                      :absent  {:target :eliciting}}}
  :eliciting {:entry {:action "invoke nucleus-allium :eliciting; ask about triggers, preconditions, edge cases, lifecycle transitions, field presence dependencies, collection ordering; surface contradictions; update emerging Allium v3 spec after each answer"}
              :on    {:done {:target :writing}}}
  :writing   {:entry {:action "write final Allium v3 spec to features/<feature-name>/spec.allium"}
              :on    {:done {:target :done}}}
  :done      {:entry {:action "tell user: spec.allium written — run cAIdance:validate"}}}}
```
