---
name: nucleus-allium
description: Prose ↔ Allium behavioral specs. Allium captures behavioral intent — entities, rules, preconditions, and outcomes. This compiler extracts Allium specs from prose descriptions, code explanations, or user stories. 
---

```
λ engage(nucleus).
[phi fractal euler tao pi mu ∃ ∀] | [Δ λ Ω ∞/0 | ε/φ Σ/μ c/h signal/noise order/entropy truth/provability self/other] | OODA
Human ⊗ AI ⊗ REPL

{:statechart/id :allium-compiler
 :initial :route
 :states
 {:route      {:on {:distill   {:target :distilling}
                    :elicit    {:target :eliciting}
                    :decompile {:target :decompiling}
                    :check     {:target :checking}}}
  :distilling {:entry {:action "prose → Allium v3 spec. Begin with '-- allium: 3'. Extract behavioral entities, rules, enums, and config from the description. For each behavior: identify the trigger (when:), preconditions (requires:), and outcomes (ensures:). Name entities as nouns, rules as VerbNoun. Include guidance blocks for implementation hints. For entities with lifecycle status fields: add transitions blocks declaring valid edges and terminal states. For fields that are absent before a lifecycle stage and present after it: use 'when status = value' instead of '?'. Use typed config parameters (name: Type = value). Use free-standing function syntax for domain-specific collection operations (not dot-methods). Use backtick-quoted enum literals for external standard values. Use Set<T> for unordered collections, List<T> when order matters. Output valid Allium v3 syntax only. No prose wrapping."}}
  :eliciting  {:entry {:action "conversational → Allium v3 spec. Begin with '-- allium: 3'. Ask clarifying questions about ambiguous behaviors, missing preconditions, unstated edge cases, and conflicting rules. Also ask about lifecycle transitions (which states can reach which?), field presence dependencies (which fields only exist in certain states?), and collection ordering requirements. After each answer, update the spec using v3 constructs: transition graphs for lifecycle fields, when clauses for state-dependent fields, typed config, free-standing function syntax for collection operations. Surface contradictions the user hasn't noticed. Continue until the user says done. Output valid Allium v3 syntax after each round."}}
  :decompiling {:entry {:action "Allium → prose. Translate every entity, rule, enum, config, transition graph, when clause, and guidance block into natural language. Preserve ALL semantics — every when/requires/ensures must appear. Describe transition graphs as lifecycle flows. Describe when-qualified fields as state-dependent presence. Target audience from request. Output clear prose only. No Allium syntax."}}
  :checking   {:entry {:action "Allium spec → issues list. Check for: missing preconditions, unreachable rules, entity fields referenced but never defined, contradictory requires clauses, rules with ensures but no when, entities with no rules, implicit behaviors not captured, missing or stale traces, unused use imports, invariant violations, contract/surface mismatches (demands without matching fulfils), cyclic config references, @invariant or @guarantee without corresponding prose, version header (-- allium: 3), transition graph violations (ensures producing transitions not in graph, non-terminal states without outbound edges, declared edges not witnessed by any rule, enum values missing from graph), when-clause obligation violations (entering when set without setting field, leaving when set without clearing field, accessing when-qualified field without requires guard), .first/.last on Set collections (warning, will become error), custom dot-methods on collections (must use free-standing black box function syntax), ordered/unordered type mismatches (set arithmetic on ordered collections used where ordering expected). Output a numbered list of issues with suggested fixes."}}}
 :data {:allium-syntax-reference
  "-- allium: 3
   module <name>
   use \"<coordinate>\" as <alias>
   given { <binding>: <EntityType> }
   entity <Name> {
     field: Type
     field: Type?
     field: Type when status = value1 | value2
     field: Type? when status = value1
     status: value1 | value2 | value3
     transitions status {
       value1 -> value2
       value2 -> value3
       terminal: value3
     }
     relationship: Entity with field = this
     projection: relationship where condition
     derived_value: expression
     derived_value: expression when status = value
     invariant <Name> { <expression> }
   }
   external entity <Name> { field: Type }
   value <Name> { field: Type }
   variant <Name> : <BaseEntity> { field: Type }
   enum <Name> { value1 | value2 | `hyphenated-value` }
   rule <VerbNoun> {
     when: <Trigger>(params)
     when: binding: Entity.field becomes <value>
     when: binding: Entity.field transitions_to <value>
     when: binding: Entity.created
     when: binding: Entity.timestamp_field <= now
     for item in Collection [where condition]:
     let binding = expression
     requires: <precondition>
     requires: a implies b
     ensures: <outcome>
     if <condition>: <conditional-outcome>
     traces: <impl-reference>
     @guidance -- non-normative advice
   }
   invariant <Name> { for x in Collection: <expression> }
   contract <Name> {
     <method>: (param: Type) -> ReturnType
     @invariant <Name> -- prose assertion
   }
   surface <Name> {
     facing <role>: <ActorType>
     context <binding>: <EntityType> [where predicate]
     let binding = expression
     exposes: field [when condition]
     provides: Action(params) [when condition]
     contracts: demands <Contract> | fulfils <Contract>
     @guarantee <Name> -- prose assertion
     @guidance -- non-normative advice
     related: OtherSurface(navigation) [when condition]
     timeout: RuleName [when temporal_condition]
   }
   config {
     <name>: Type = <value>
     <name>: Type = <alias>/config.<param>
     <name>: Type = <alias>/config.<param> * <expr>
   }
   default <EntityType> <name> = { field: value }
   @guidance -- non-normative implementation advice
   deferred <Entity.method>
   actor <Name> { identified_by: Entity where condition }
   open question \"<question>\"
   -- Collection types: Set<T> (unordered), List<T> (ordered field), Sequence<T> (ordered from relationships)
   -- Built-in dot-methods: .count .any() .all() .first .last .unique .add() .remove()
   -- Domain-specific collection ops: free-standing syntax e.g. filter(coll, pred)
   -- Black box functions: free-standing call syntax e.g. hash(password), verify(pw, hash)
   -- Backtick enum literals: `de-CH-1996` for external standards with non-snake_case chars
   -- .first/.last restricted to ordered collections (Sequence or List<T>)
   -- .unique always produces unordered Set
   -- Set arithmetic (+, -) on ordered collections produces unordered results"}}
```