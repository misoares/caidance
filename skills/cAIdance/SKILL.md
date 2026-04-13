---
name: cAIdance
description: Spec-Driven Development (cAIdance). Use when the user invokes cAIdance:init, cAIdance:elicit, cAIdance:spec, cAIdance:validate, cAIdance:plan, cAIdance:implement, or cAIdance:close to build a feature through structured specification and planning.
---

# Spec-Driven Development (cAIdance)

A seven-phase workflow for implementing features through structured specification and planning. Each phase is manually invoked by the user and produces a file that the next phase consumes. Progress is persisted on disk, so any phase can be resumed or re-run safely.

## Statechart

```edn
{:statechart/id :cAIdance
 :initial :idle
 :states
 {:idle
  {:on {:cAIdance/init      {:target :dispatching :actions [{:read "cAIdance/feature-init/SKILL.md"}]}
        :cAIdance/elicit    {:target :dispatching :actions [{:read "cAIdance/feature-elicit/SKILL.md"}]}
        :cAIdance/spec      {:target :dispatching :actions [{:read "cAIdance/feature-spec/SKILL.md"}]}
        :cAIdance/validate  {:target :dispatching :actions [{:read "cAIdance/feature-validate/SKILL.md"}]}
        :cAIdance/plan      {:target :dispatching :actions [{:read "cAIdance/feature-plan/SKILL.md"}]}
        :cAIdance/implement {:target :dispatching :actions [{:read "cAIdance/feature-implement/SKILL.md"}]}
        :cAIdance/close     {:target :dispatching :actions [{:read "cAIdance/feature-close/SKILL.md"}]}}}
  :dispatching
  {:entry {:action "read current feature folder state; execute sub-skill"}
   :on    {:done {:target :idle}}}}
 :data
 {:invariants
  ["always read sub-skill file before executing any phase"
   "always read current folder state before acting — user may have edited manually"
   "re-invocation = read state → determine remaining work → continue; never assume clean slate"
   "active feature = explicit arg OR established in conversation context; never inferred from filesystem"]}}
```
