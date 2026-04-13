# cAIdance Phase 1: Init

Creates the feature folder and placeholder files for a new feature.

---

## Trigger

`cAIdance:init <feature-name>`

---

## Statechart

```edn
{:statechart/id :cAIdance/init
 :initial :normalizing
 :states
 {:normalizing {:entry {:action "convert feature-name arg to kebab-case"}
                :on    {:done {:target :checking}}}
  :checking    {:on    {:exists     {:target :aborted}
                        :not-exists {:target :scaffolding}}}
  :scaffolding {:entry {:action "create features/<kebab-name>/{prompt.md,spec.allium,tasks.edn} — all empty"}
                :on    {:done {:target :done}}}
  :aborted     {:entry {:action "tell user: folder already exists; do not overwrite"}}
  :done        {:entry {:action "tell user: path created; fill prompt.md then run cAIdance:spec"}}}}
```
