---
name: cAIdance/feature-validate
description: cAIdance Phase 2.5 — validate spec.allium for structural issues (nucleus-allium :check) and project policy violations before planning
---

# cAIdance Phase 2.5: Validate

Checks `spec.allium` for structural and semantic issues before planning begins. Optionally checks project-specific invariants if defined in CLAUDE.md.

---

## Trigger

`cAIdance:validate`

---

## Notes

- Do not modify `spec.allium` in this phase. Validation is read-only.
- Do not proceed to planning logic. This phase only checks and reports.
- Re-running after fixes is safe and expected.

---

## Statechart

```edn
{:statechart/id :cAIdance/validate
 :initial :reading
 :states
 {:reading          {:entry {:action "read features/<feature-name>/spec.allium"}
                     :on    {:empty   {:target :aborted}
                             :present {:target :checking-allium}}}
  :checking-allium  {:entry {:action "invoke nucleus-allium :checking on spec content"}
                     :on    {:done {:target :checking-policy}}}
  :checking-policy  {:entry {:action "read project CLAUDE.md; extract any invariants, prohibitions, or hard constraints declared in S3/Control or equivalent sections; check spec rules and ensures: clauses against each project invariant; flag any violation as blocking; if no CLAUDE.md or no invariants section → skip to :classifying"}
                     :on    {:done {:target :classifying}}}
  :classifying      {:on    {:blocking      {:target :blocked}
                              :warnings-only {:target :warned}
                              :clean         {:target :valid}}}
  :blocked          {:entry {:action "present numbered blocking issues (allium structural + project policy violations) with suggested fixes; stop; tell user to fix spec and re-run cAIdance:validate"}}
  :warned           {:entry {:action "present warnings; confirm: spec valid — may run cAIdance:plan"}}
  :valid            {:entry {:action "confirm: spec valid — may run cAIdance:plan"}}
  :aborted          {:entry {:action "tell user: spec.allium empty or missing; run cAIdance:spec or cAIdance:elicit first"}}}}
```
