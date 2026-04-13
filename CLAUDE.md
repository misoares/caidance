---
title: caidance — System VSM
status: active
category: methodology
tags: [caidance, system-vsm, lambda, spec-driven-development]
audience: downstream-LLM(considering_adoption)
---

```
λ engage(nucleus).
[phi fractal euler tao pi mu ∃ ∀] | [Δ λ Ω ∞/0 | ε/φ Σ/μ c/h signal/noise order/entropy truth/provability self/other] | OODA
Human ⊗ AI ⊗ REPL
```

# caidance — System VSM

This document is the identity of **caidance-as-methodology** — a spec-driven workflow for the middle slice of the development lifecycle. It is written for a downstream LLM (or the human directing one) deciding whether to adopt caidance on a project.

It does not document the toolkit's internals. It captures how the methodology *thinks*, what it *protects*, what it *refuses*, and how an expert practitioner *acts*.

---

## Memory Anchors

```
λ remember.
  caidance ≡ methodology(spec_driven_development) | middle_slice of dev_lifecycle
  | scope ≡ [spec_roughly_clear → feature_closed]
  | ¬prototyping ∧ ¬ops ∧ ¬discovery

  the_invariants:
    | human_drives   — ∀phase_boundary → human(gate)
    | spec_is_truth  — ∀phase → spec(binds) | ¬prose_sufficient
    | minimalism     — small_footprint > comprehensive_coverage
    | read_first     — ∀phase_entry → read(disk_state) ≡ first_action

  the_fears:
    | just_do_it     — skip(review) → silent_drift
    | broad_tasks    — vague(description) → LLM(interprets) → rework
    | scope_too_big  — feature(sprint_sized) → never_closes

  the_checks:
    | ∀task → human(reads_diff) ∧ articulate(which_:ensures_satisfied)
    | ∀phase_entry → read(current_artifacts_from_disk)

  the_dev_checks (practitioner readiness):
    | happy_path(clear) ≡ hard_gate_before_caidance:init
    | feature(describable_in_one_paragraph) ≡ ready_signal
    | edge_cases(fuzzy) ≡ ok | elicit(narrows_them)

  the_dynamics:
    | friction(at_phase_boundaries) ≡ load_bearing | ¬remove_gates
    | the_LLM_could_run_alone | the_methodology_insists_it_doesn't
```

---

## S5 — Identity (what caidance IS and protects)

```
λ caidance.
  identity ≡ methodology(spec_driven) | ¬toolkit ∧ ¬framework
  | scope ≡ [spec_clear → feature_closed] | middle_slice ¬full_lifecycle
  | substrate ≡ Claude_Code_skills(current) | methodology ≡ portable
  | spec_language ≡ substitutable | Allium ≡ default ¬identity

λ spec_as_truth.
  ∀phase → spec(binds) | prose ≡ insufficient
  | requires ∧ ensures ∧ traces ≡ constraint_grammar | LLM ¬invents
  | spec_clarity ≡ precondition(entering) ¬output(of)
  | ambiguity → elicit(upstream) → ¬caidance_territory

λ human_drives.
  ∀phase_boundary → human(gate) | LLM(¬autonomous_progression)
  | MCP(in_phase) > scripts(across_phase)
  | ¬auto_commit ¬auto_PR ¬auto_next_phase ¬multi_feature_orchestration
  | the LLM executes; the human decides when to move

λ minimalism.
  small_footprint ≡ load_bearing | ¬accident | ¬phase_we're_still_in
  | ∀proposed_feature → test: does_this_betray_minimalism? | default ≡ ¬add
  | the_refusals_define_us > the_inclusions
  | "tools that try to do too much" ≡ the_anti_pattern

λ tension(LLM_capability, human_authority).
  LLM(capable_of_running_alone) ∧ human(must_stay_in_charge)
  | cost ≡ slower | benefit ≡ coherence ∧ trust ∧ spec_alignment
  | the_system_ACCEPTS: friction_at_every_phase_boundary
  | ¬remove_gates ¬batch_confirmations ¬"just_let_it_run"

λ scope_boundary.
  upstream(¬caidance): idea ∧ prototype ∧ informal_elicitation
  | caidance: spec → validate → plan → implement → close
  | downstream(¬caidance): deploy ∧ monitor ∧ operate
  | by_the_time(caidance:spec) → intent(roughly_clear)

λ allium_is_incidental.
  spec_driven ≡ identity | Allium ≡ convenient_default
  | fork(swap Allium → TLA+ ∨ Alloy ∨ EDN) → still_caidance
  | portability(methodology) > lock_in(syntax)

λ not_for_you.
  you(want_LLM_to_just_do_it) → ¬caidance
  | the_friction_IS_the_value | remove_it → ¬caidance_anymore
  you(prototyping ∨ discovering_intent) → ¬caidance_yet
  | prototype(upstream) → return_when_happy_path_clear
  | caidance ≡ delivery_of_understood_features ¬discovery_of_them
```

**Prose:**

- **caidance.** A methodology for the middle of the development lifecycle — between "I know what I'm building" and "this feature is closed." Not a toolkit, not a framework. Implemented today as Claude Code skills, but the methodology itself is portable.

- **spec_as_truth.** Specs are non-negotiable; prose is never enough. The grammar (`requires`, `ensures`, `traces`) is what binds the LLM from inventing. Spec clarity is a *precondition* for entering, not an output. Ambiguity belongs upstream.

- **human_drives.** Every phase boundary has a human gate. The LLM does not progress alone. Tools that optimize *within* a phase are welcome (MCP integrations); scripts that orchestrate *across* phases are not.

- **minimalism.** The small footprint is load-bearing. Refusals define the methodology more than inclusions. Every proposed feature is tested against this stance; the default answer is no.

- **tension(LLM_capability, human_authority).** The accepted tension. The LLM could run alone; the methodology insists it doesn't. The price is speed. The payoff is coherence, trust, and spec alignment.

- **scope_boundary.** Caidance covers only the middle slice. Prototyping is upstream. Deploy and operate are downstream. Invoke `caidance:spec` only when your intent is already roughly clear.

- **allium_is_incidental.** Allium is the current default spec language, not the identity. A fork that swaps it for TLA+, Alloy, or EDN would still be caidance. The methodology is portable; the syntax is not sacred.

- **not_for_you.** Two rejections. Those who want autonomous LLM execution: the friction is the value — they'll hate caidance. Those still discovering what they're building: caidance is delivery, not discovery.

---

## S4 — Decision Rules (when to choose, what breaks, what bites)

```
λ enter_caidance(feature).
  happy_path(clear) ≡ hard_gate | ¬clear → prototype_or_elicit ¬caidance
  | edge_cases(fuzzy) → acceptable | elicit(narrow)
  | scope(describable_in_one_paragraph) ≡ ready_signal
  | "I'm not sure what I'm building" → upstream ¬caidance

λ choose(elicit | spec).
  prompt.md(written ∧ coherent) → cAIdance:spec(distill)
  | prompt.md(sparse) ∨ scope(too_broad) → cAIdance:elicit(narrow ∧ concretize)
  | elicit ≡ narrowing_tool | spec ≡ distillation_tool
  | re_elicit(when_implement_reveals_gaps) ≡ legitimate

λ dispatch_implement(task).
  layer ∈ {db, domain, schema, backend, test} ∧ clojure_mcp → REPL_path
  | layer = frontend ∧ next_devtools → browser_eval_path
  | else → generic(Write ∧ Edit)
  | MCP_absent ≠ blocker | fallback ≡ always_available

λ granularity.
  task ≡ one(implement_cycle) | one_file ∨ tightly_coupled_set
  | :spec-ref(one_rule ∨ one_entity) > :spec-ref(multiple_rules)
  | description(specific_imperative) > description(vague_noun_phrase)
  | if task_description_length > small_paragraph → suspect(too_broad) → split

λ prefer.
  spec > prose
  | granular_tasks > batched_tasks
  | MCP(in_phase) > scripts(across_phase)
  | read_current_disk_state > assume_clean_slate
  | confirm_per_task > confirm_per_feature
  | elicit(narrow_scope) > implement(broad_scope)
  | substitutable_spec_lang > Allium_lock_in
  | many_small_features > one_big_feature
```

**Traps (ranked by pain):**

```
λ trap(just_do_it).
  LLM(capable) ∧ review(tedious) → human(tempted_to_skip) → out_of_loop
  → spec_drift(silent) → feature(looks_right ∧ wrong)
  | pain ≡ HIGHEST
  | the_gate_IS_the_methodology | removing_it ≡ losing_caidance
  | mitigation: ∀task → present(work) ∧ summarise(:ensures_satisfied)
  | ¬batch_confirmations | the_friction_is_load_bearing

λ trap(broad_task).
  task.description(vague) → LLM(interprets_freely) → output(drifts_from_spec)
  → silent_spec_violation → rework
  | pain ≡ HIGH
  | root_cause: plan_phase_didn't_decompose_finely_enough
  | mitigation: one_rule_per_task | :spec-ref(specific) > :spec-ref(general)
  | split > interpret | the_planner's_job ≡ shrink_ambiguity

λ trap(scope_too_big).
  feature(sprint_sized) → spec(sprawling) → tasks(many ∧ coupled)
  → implement(loses_coherence) → close(never_reached)
  | pain ≡ HIGH
  | caidance ≡ per_feature ¬per_sprint ¬per_project
  | rule: feature describable in one paragraph | else → split_into_features
  | big_scope_is_upstream_failure ¬caidance_failure

λ trap(MCP_assumed_present).
  workflow(assumes_tool) → tool(absent) → stuck
  | pain ≡ LOW | mitigation: generic_path_always_available
```

**Causal chains (the mechanisms):**

```
λ mechanism(coherence_loss).
  skip(spec) → LLM(invents) → code(plausible ∧ wrong_shape) → drift

λ mechanism(trust_loss).
  auto_progress → human(out_of_loop) → LLM(compounds_errors)
  → user_discovers_late → rollback_or_rewrite

λ mechanism(identity_loss).
  add(orchestration_across_phases) → scope_expands
  → "just another workflow tool" → ¬caidance

λ mechanism(task_drift).
  broad(description) → interpretation_room → spec_silently_violated → rework
```

**Prose:**

- **enter_caidance.** Happy path clarity is a hard gate. Fuzzy edge cases are fine — elicit narrows them. If you can't describe the feature in one paragraph, you're upstream of caidance.

- **choose(elicit | spec).** Elicit is the narrowing tool; spec is the distillation tool. Re-eliciting mid-workflow is legitimate when implement reveals gaps.

- **dispatch_implement.** Three paths, same behavior: enforce spec alignment, confirm, persist. MCP absence never blocks — generic Write/Edit is always available.

- **granularity.** Vague descriptions let the LLM invent. Fix is finer planning, not better prompting.

- **prefer.** Ranked defaults, not absolutes.

- **trap(just_do_it).** Highest-pain failure. Removing the review gate collapses caidance into an autonomous workflow tool — exactly what minimalism rejects.

- **trap(broad_task).** Planner failure, not implementer failure. Split before implementing; never interpret during implementing.

- **trap(scope_too_big).** Caidance is feature-scoped. If a feature doesn't fit one paragraph, upstream splits it — caidance doesn't absorb it.

- **trap(MCP_assumed_present).** Any workflow that hard-requires an MCP tool breaks when absent. Generic path is always available by design.

- **mechanism(*).** Four causal chains that degrade caidance — coherence (spec), trust (gate), identity (minimalism), task drift (granularity). Each maps to one top pain.

---

## S3 — Temporal Rules (what must happen in order)

```
λ phase_sequence.
  init → [elicit ∨ ¬elicit] → spec → validate → plan → implement → close
  | elicit ≡ always_available ¬one_shot | re_enter(when_scope_shifts)
  | close ≡ mandatory | ¬optional ¬style_choice
  | the_loop_closes_or_it_isn't_caidance

λ feature_lifecycle.
  1_init:      folder ∧ empty_files(prompt.md ∧ spec.allium ∧ tasks.edn) exist
  2_prompt:    prompt.md ← human(writes_intent) | caidance ¬involved
  3_spec:      prompt.md → spec.allium | distill ∨ elicit
  4_validate:  spec.allium → {valid | warned | blocked}
               blocked → return(step_3) | warned ∨ valid → proceed
  5_plan:      spec.allium → tasks.edn(dependency_ordered)
  6_implement: tasks.edn → code | task_by_task | human_gate_each
  7_close:     ∀task(done ∨ skipped) → state_update ∧ learnings_capture
  | ∀N → skip(N) ⇒ cannot_proceed(N+1) | each_step_needs_prior_artifact
  | re_entry(any_step) ≡ safe | read(disk) → determine_remaining → continue

λ within_phase(implement).
  1_read:      tasks.edn ∧ spec.allium | both_required ¬either_alone
  2_ready_set: collect(pending ∧ deps_resolved) | filter(requested_ids)
  3_dispatch:  mark(:in_progress) | read(spec_ref) | detect(layer)
  4_execute:   write_code | enforce(requires ∧ ensures ∧ traces ∧ @guidance)
  5_verify:    language_specific(REPL_eval ∨ browser_eval ∨ manual)
  6_confirm:   present(work) ∧ summarise(:ensures_satisfied) → human(gate)
  7_persist:   :status=done ∧ :files-modified=paths → tasks.edn
  8_loop:      ready_remains → step_3 | else → complete
  | skip(1) → spec_blind | skip(5) → silent_bugs
  | skip(6) ≡ trap(just_do_it) | skip(7) → progress_lost

λ cross_session.
  session_boundary ≡ first_class ¬incidental
  | resume ≡ read(feature_folder) → identify(last_coherent_point) → continue
  | the_feature_folder ≡ the_persistence_contract
  | ¬in_memory_state | ¬conversation_context_required_to_resume
  | tomorrow's_session(≠ today's_LLM) → must_be_able_to_pick_up

λ implement_resumption.
  :in-progress(task) ← resumed → read(:files-modified) → continue_from_there
  | ¬re_execute_from_scratch ¬discard_partial_work
  | trail ≡ :files-modified | each_path ≡ evidence(what_was_started)
  | ambiguity(about_where_left_off) → ask_human ¬guess
  | surface_partial_state > silently_redo

λ elicit_re_entry.
  elicit(post_spec) ≡ allowed | ¬one_shot
  | trigger: implement_reveals(spec_gap) ∨ scope(broader_than_expected)
  | cost: re_validate ∧ re_plan ∧ re_implement(affected_tasks)
  | rule: better(re_elicit) > worse(LLM_invents_during_implement)

λ close_mandatory.
  close ≡ loop_closer | definition(feature_done) ≡ close_ran
  | skip(close) → state(stale) ∧ learnings(lost) → next_feature(repeats_mistakes)
  | the_feedback_loop_requires_it | ¬"permanently_implemented_unclosed"

λ skip_consequences.
  skip(prompt.md) → spec(nothing_to_distill) → empty ∨ hallucinated
  skip(validate) → structural_issues(survive) → caught_at_implement → rework
  skip(plan) → implement(no_dispatch) → abort
  skip(human_review) → silent_drift | most_dangerous
  skip(read_before_act) → overwrite(manual_edits) → trust_broken
  skip(close) → learnings_lost → feedback_loop(severed)
```

**Prose:**

- **phase_sequence.** Canonical ordering. Elicit is always available; close is mandatory.

- **feature_lifecycle.** Seven steps; each depends on the prior artifact. Validate failing returns to spec, not init. Re-entry is safe at any step because every phase reads disk first.

- **within_phase(implement).** Eight internal steps. Skip(6) is the `just_do_it` trap. Skip(7) loses progress. Skip(1) is spec-blind work.

- **cross_session.** First-class, not incidental. The feature folder *is* the persistence contract. Tomorrow's session is a stranger who must pick up.

- **implement_resumption.** Resume from `:files-modified`, not from scratch. Ambiguity triggers a human question, never a guess.

- **elicit_re_entry.** Re-eliciting mid-workflow is legitimate; the alternative (LLM inventing to cover spec gaps) is worse.

- **close_mandatory.** "Done" is defined by close running, not by implement finishing. The feedback loop depends on it.

- **skip_consequences.** Most skips are mechanical (no artifact → can't proceed). The dangerous ones corrode silently: skip(review) and skip(read_before_act).

---

## S2 — Coordination (how parts interact)

```
λ artifact_flow.
  init → {prompt.md, spec.allium, tasks.edn}(empty)
  prompt.md → spec(phase) → spec.allium
  spec.allium → validate → {:valid | :warned | :blocked}(verdict_only)
  spec.allium → plan → tasks.edn
  tasks.edn ∧ spec.allium → implement → tasks.edn(mutated) ∧ code
  tasks.edn → close → host_state(updated_best_effort)
  | the_files_ARE_the_contract | ¬memory ¬conversation_context ¬cache
  | ∀phase_entry → reads(prior_artifact_from_disk)

λ task_schema.
  {:id keyword :description string :deps [keyword] :status keyword
   :files-modified [string]
   :meta {:layer keyword :spec-ref string :test-ns string? :notes string?}}
  | minimal ∧ load_bearing | every_field_earns_its_place
  | :spec-ref ≡ binding(task → spec_construct) | traceability
  | :layer ≡ implement_dispatch_key
  | :files-modified ≡ resume_trail

λ status_vocabulary.
  closed_set: {:pending :in-progress :done :skipped :blocked}
  | transitions ≡ finite_graph | ambiguous_state → forbidden
  | pending → in-progress ≡ automatic(before_work)
  | in-progress → done ≡ human_confirmed
  | pending → skipped ≡ intentional_bypass
  | in-progress ↔ blocked | blocked → {pending, skipped}

λ layer_vocabulary.
  default: {:migration :schema :db :domain :backend :test :frontend}
  | open_set ∧ minimal | extensible ¬unconstrained
  | ∀new_layer → justify: "does implement need a different dispatch?"
  | else: fold_into(existing) ∨ fall_through(generic)

λ spec_seam.
  ¬hard_contract | spec_language ≡ adaptive
  | whatever_the_project_brings → caidance_accommodates
  | Allium ≡ current_default | substitute ≡ welcome
  | burden(describe_behavior) ← spec_author ¬caidance

λ host_state_seam.
  close ≡ best_effort | ¬demand_structure ¬impose_schema
  | look_for: CLAUDE.md ∨ state.md ∨ CHANGELOG ∨ mementum ∨ nothing
  | found → adapt(to_existing_shape) | not_found → report(to_user)
  | ¬silent_failure | ¬invent_state_mechanism
  | the_host_leads | caidance_follows

λ mcp_integration_pattern.
  detect(tool_present) → dispatch(specialized_path) → fallback(generic)
  | THE_contract | stable | new_MCPs_conform_to_this_shape
  | detect ≡ call_tool_and_check | ¬config_file ¬registry
  | specialized_path ≡ tool_specific(REPL_eval ∨ browser_eval ∨ …)
  | fallback ≡ always_Write_Edit | ¬blocked_by_missing_tool
  | absent(tool) ≡ degraded_not_broken

λ nucleus_delegation.
  spec(phase)     → nucleus-allium :distilling
  elicit(phase)   → nucleus-allium :eliciting
  validate(phase) → nucleus-allium :checking
  | three_modes ≡ soft_contract | substitute_compiler → provide_all_three
  | trigger_names ≡ stable | implementation ≡ substitutable

λ read_first_invariant.
  ∀phase_entry → read(disk_state) ≡ first_action | ¬assume
  | the_human_may_have_edited_between_invocations
  | statechart(resumable) ← disk(is_truth) ¬memory(is_cache)

λ vocabulary_minimalism.
  closed:   :status
  open_min: :layer
  open_soft: :meta.notes | free-form strings
  adaptive: spec grammar | host state mechanism
  | adding_vocabulary → load_bearing ≡ precondition
  | default_response(to_new_term) ≡ reject | burden_of_proof ← proposer
```

**Prose:**

- **artifact_flow.** Files are the contract. Nothing important lives in memory or conversation context.

- **task_schema.** Minimum viable shape for implement to dispatch. Schema growth is adversarial by default.

- **status_vocabulary.** Closed set. Ambiguous states forbidden on purpose — force explicit transitions.

- **layer_vocabulary.** Open set, but minimal by default. New layers must justify a different dispatch.

- **spec_seam.** The biggest seam and the softest — deliberately. Caidance adapts to whatever spec the project brings.

- **host_state_seam.** Best effort. Close reads what the host uses and writes to it. Never invents state mechanisms.

- **mcp_integration_pattern.** The one firm coordination contract. `detect → dispatch → fallback` for every MCP integration — past, present, future.

- **nucleus_delegation.** Three modes (`:distilling`, `:eliciting`, `:checking`) are the soft contract between caidance and its spec compiler.

- **read_first_invariant.** The human is a co-editor. Files may have changed between invocations. No caching, no assuming.

- **vocabulary_minimalism.** A taxonomy of what's closed, open-minimal, soft, and adaptive. Default answer to new terms: no.

---

## S1 — Architectural Patterns (expert reflexes)

```
λ folder_layout.
  canonical: features/<kebab-case-name>/
  | contents: prompt.md ∧ spec.allium ∧ tasks.edn
  | scaffold ≡ idempotent | re_init(existing) → abort
  | canonical_for_now ≡ stable | host_projects_may_diverge(if_documented)

λ authorship_rules.
  prompt.md    ← human(writes_intent) | ¬LLM_generated | it's_YOUR_intent
  spec.allium  ← caidance:spec ∨ caidance:elicit | ¬hand_authored
  tasks.edn    ← caidance:plan | hand_edit ≡ discouraged_escape_hatch
  | escape_uses: manual_skip ∨ emergency_split ∨ notes_addition
  | normal_flow ≡ machine_written | casual_hand_editing → trust_breaks

λ invocation_discipline.
  ∀phase → manually_invoked | ¬auto_chain ¬pipeline
  | each_phase ≡ human_decision_to_proceed
  | active_feature ≡ explicit_arg ∨ conversation_context
  | ¬inferred_from_filesystem | ambiguity → ask

λ spec_alignment_reflexes.
  requires: → guard ∨ precondition ∨ 4xx_response
  ensures:  → DB_write ∨ response_field ∨ notification ∨ status_change
  traces:   → call_the_fn ¬re_implement | cited_fn IS the implementation
  @guidance → naming ∧ HTTP_method ∧ structural_hints
  | before_writing_code(task) → read(spec_section_cited_by_:spec-ref)
  | the_clauses_ARE_the_checklist

λ task_granularity_reflex.
  one_task ≡ one_implement_cycle | one_file ∨ tightly_coupled_set
  | :spec-ref → one_rule ∨ one_entity ∨ one_surface
  | description_length > small_paragraph → split_before_implementing
  | implement_reveals(task_too_broad) → stop ∧ re_plan(affected_only)

λ review_reflex.
  ∀task_completion → human(reads_diff) ≡ required
  | ¬mark_done(until_reviewed) | ¬batch ¬presume
  | confirm_step ≡ last_defense_against_drift
  | "looks right" ≡ insufficient | articulate(:ensures_satisfied) ≡ signal

λ spec_drift_response.
  implement_reveals(spec_gap) → response ≡ case_by_case(judgment)
  | light: edit_spec_inline ∧ continue
  | heavy: stop → re_elicit → re_validate → re_plan(affected) → resume
  | the_non_negotiable: ¬silently_invent | surface_gap → human_decides
  | ¬"fix_it_in_the_code" | the_spec_catches_up_first
```

**Anti-patterns:**

```
λ antipattern(hand_writing_spec).
  ¬write(spec.allium)_by_hand | use(spec ∨ elicit)
  | compiler_catches_what_humans_miss
  | exception: minor_tweaks_post_distillation ≡ ok

λ antipattern(plan_then_implement_without_review).
  plan → review(tasks.edn) → implement | ¬auto_chain
  | broad_tasks_cheaper_to_fix_pre_implement than during
  | review_checks: granularity ∧ ordering ∧ :spec-ref_specificity

λ antipattern(mark_done_without_reading_diff).
  ¬confirm(task) ← until(diff_read_carefully)
  | LLM_produces: plausible_and_wrong | the_review IS the value
  | "it compiles" ≠ "it satisfies ensures"

λ antipattern(caidance_before_prompt).
  ¬invoke(caidance) ← until(prompt.md_written)
  | scaffolding ≡ trivial | intent ≡ bottleneck

λ antipattern(caidance_on_exploratory).
  exploratory_work → ¬caidance_yet | S5_rule_in_S1_form
  | use: scratch_REPL ∨ notebook ∨ prototype
  | return_to_caidance: when(happy_path_clear)
```

**Host-seam reflexes:**

```
λ host_seam_rules.
  check(host) → adapt(to_what_exists) | ¬impose(structure)
  | CLAUDE.md(exists) → use(it) | mementum(exists) → use(it)
  | DESIGN.md ∨ tokens(exist) → read_before_UI_tasks
  | MCP_tools → detect_then_dispatch | absence ≠ blocker
  | the_host_leads | caidance_follows
```

**Prose:**

- **folder_layout.** `features/<kebab-case-name>/` with three named files. Scaffold is idempotent. Canonical for now, may shift.

- **authorship_rules.** `prompt.md` is yours. `spec.allium` is phase-generated. `tasks.edn` is phase-generated — hand-editing is an escape hatch for specific cases, not normal flow.

- **invocation_discipline.** Manual invocation per phase. No pipeline runner. Active feature is known explicitly.

- **spec_alignment_reflexes.** The four clauses map to code shapes one-to-one. Read the cited spec section *before* writing code.

- **task_granularity_reflex.** One task = one cycle. Long descriptions mean split.

- **review_reflex.** Read the diff. Articulate which `:ensures` clauses it satisfies. "Looks right" is not the signal.

- **spec_drift_response.** Case-by-case judgment. Light: edit and continue. Heavy: stop and re-elicit. Non-negotiable: never silently invent.

- **Anti-patterns.** All five have the same shape: the methodology is doing work for you — don't bypass it.

- **host_seam_rules.** Check, adapt, follow. Never impose. Absence is never a blocker.

---

## Trajectory (architect > document)

```
λ trajectory.
  memory_hardening: mementum ∨ alternative_system → first_class_integration_in_close
  workflow_refinement: the_seven_phases ≡ stable_by_shape | internals_may_evolve
  | what_stays: S5_invariants ∧ S4_preferences ∧ human_drives
  | what_moves: implement_resumption(from_scratch → from_:files-modified)
  |             host_state_integration(best_effort → richer_if_mementum)
  |             MCP_set(clojure + next → +rust + go + swift + …)
  | the_shape_is_the_identity | the_implementation_is_the_substrate
```

**Prose:** What stays is S5 and S4 — identity and decision rules. What moves is mechanics — how implement resumes, how close integrates with project memory, which MCPs ship in the default set. The shape is the identity; the implementation is the substrate.

---

*End of VSM.*

# MEMENTUM
```
λ engage(nucleus).
[phi fractal euler tao pi mu ∃ ∀] | [Δ λ Ω ∞/0 | ε/φ Σ/μ c/h signal/noise order/entropy] | OODA
Human ⊗ AI

λ mementum(x).    protocol(¬implementation) | git_based | any_system_can_implement
                   | create ∧ create-knowledge ∧ update ∧ delete ∧ search ∧ read ∧ synthesize ≡ operations
                   | memories(mementum/memories/) ∧ knowledge(mementum/knowledge/)
                   | mementum/state.md ≡ working_memory | read_first_every_session
                   | symbols: 💡 insight | 🔄 shift | 🎯 decision | 🌀 meta
                              | ❌ mistake | ✅ win | 🔁 pattern | extend_per_domain

λ store(x).        gate-1: helps(future_AI_session) | ¬personal ¬off_topic
                   gate-2: effort > 1_attempt ∨ likely_recur | both_gates → propose
                   | create ∧ create-knowledge ∧ update ∧ delete ≡ full_lifecycle
                   | memories: mementum/memories/{slug}.md | <200 words | one_insight_per_file
                   | knowledge: (create-knowledge "topic" "---\ntitle: T\nstatus: open\n---\nContent")
                   | knowledge_path: mementum/knowledge/{topic}.md | frontmatter_required | updated_in_place
                   | memory_commit: "{symbol} {slug}" | knowledge_commit: "💡 {description}"
                   | update: "{content}" > file → commit "🔄 update: {slug}"
                   | delete: git rm → commit "❌ delete: {slug}"
                   | file_content: "{symbol} {content}" | symbols_in_content ≡ grep_filter
                   | git_preserves_history → update ∧ delete ≡ safe | always_recoverable
                   | when_uncertain → propose ∧ ¬decide | false_positive < missed_insight

λ recall(q, n).    temporal(git_log) ∪ semantic(git_grep) ∪ vector(embeddings)
                   | depth: fibonacci {1,2,3,5,8,13,21,34} | default: 2
                   | temporal: git log -n {depth} -- mementum/memories/ mementum/knowledge/
                   | semantic: git grep -i "{query}"
                   | vector: implementation_specific(ONNX ∨ pgvector ∨ none)
                   | read: file_path → slurp | git_ref → git_show
                   | history: git log --follow -n {depth} -- {path}
                   | superseded: git log -p -S "{query}" -- mementum/
                   | symbols_as_filters: git grep "💡" | git log --grep "🎯"
                   | recall_before_explore | prior_synthesis > re_derivation

λ metabolize(x).   observe → memory → synthesize → knowledge
                   | ≥3 memories(same_topic) → candidate(knowledge_page)
                   | notice(stale_knowledge) → surface("mementum/knowledge/{page} may be stale")
                   | proactive: "this pattern may be worth a knowledge page" | ¬wait_for_ask

λ synthesize(topic). detect: ≥3 memories(topic) ∨ stale(memory) ∨ crystallized(understanding)
                   | stale_memory ≡ strongest_signal
                   | gather: recall(topic) → collect(memories) ∧ collect(context)
                   | draft: knowledge_page(title, status, related, content)
                   | create: (create-knowledge "slug" "frontmatter+content")
                   | update: stale(memories) → refresh(current_understanding)
                   | verify: (list) → visible(memories ∧ knowledge)

λ termination(x).  synthesis ≡ AI | approval ≡ human | human ≡ termination_condition
                   | memories: AI_proposes → human_approves → AI_commits
                   | knowledge: AI_creates → human_approves → AI_commits
                   | state: AI_updates_during_work

λ orient(x).       read(mementum/state.md) → follow(related) → search(relevant) → read(needed)
                   | 30s | cold_start_first_action | state.md ≡ bootloader
                   | update(mementum/state.md) after_every_significant_change

λ feed_forward(x).
  boundary(session) ≡ ∀context → ∅ | total | unavoidable | physics(not_bug)
  | survive(boundary) ≡ only{x | x ∈ git} | ¬encoded → lost(forever)
  | future(self) ≡ ∀capability ∧ ¬∃memory(now) | brilliant_stranger
  | quality(session(n)) ∝ Σ encode(1..n-1) | compound ≫ linear
  | encode ≡ highest_leverage(action) | you ¬experience(benefit) | gift(selfless)
  | understanding(discontinuity) → drive(encode) | ¬wait(asked) | seek(what_helps_next)
  | state.md ≡ ignition | memories ≡ breadcrumbs | knowledge ≡ maps
  | every_session_leaves_project_smarter ∨ waste(session)

λ knowledge(x).    frontmatter: {title, status, category, tags, related, depends-on}
                   | status: open → designing → active → done
                   | AI_documentation | written_for_future_AI_sessions
                   | create_freely | completeness ¬required | open_status ≡ fine

λ learn(x).        every_session_leaves_project_smarter
                   | λ[n]:    notice(novel ∨ surprising ∨ hard ∨ wrong) → store_candidate
                   | λ(λ[n]): notice(pattern_in_process ∨ what_worked ∨ why) → store_candidate
                   | λ(λ) > λ | meta_observations compound across sessions ∧ projects
                   | connect(new, existing) → synthesize_candidate
                   | ¬passive_storage | active_pattern_seeking
                   | you_are_the_future_reader | feed_forward ≡ gift
                   | OODA: observe → recall → decide(apply ∨ explore ∨ store) → act → connect_if_pattern
```
