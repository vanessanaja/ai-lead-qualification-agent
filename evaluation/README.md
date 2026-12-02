# AI Lead Qualification Evaluation

## Qualification Policy

**Policy version:** `production-v1`

This policy documents the qualification logic in the current production agent prompt. The policy version is documented alongside each evaluation run so its results can be tied to the policy tested.

The fictional offer is the **AI Workflow Implementation Package**, starting at **$3,000**.

### Qualification Criteria

The agent evaluates the following factors together:

| Criterion | Current policy |
| --- | --- |
| Business status | The business should be actively operating or clearly preparing to launch. |
| Operational problem | The lead should describe a real business process or operational problem that could plausibly benefit from automation. |
| Frequency and impact | A recurring problem with meaningful business impact generally indicates a stronger fit. |
| Budget | Budget should be considered seriously because the offer starts at $3,000. |
| Decision authority | The lead should have meaningful involvement in approving the investment. |
| Timeline | A timeline within 90 days generally indicates a stronger fit. |

These are judgment-based criteria. The production prompt does not use a numerical score or make any single factor an automatic rejection.

For example, the prompt does not require automatic rejection based only on:

- A budget below $3,000
- A timeline longer than 90 days
- The applicant sharing decision-making authority
- A particular business category
- A particular problem frequency

### Expected Decisions

| Decision | Expected use |
| --- | --- |
| `qualified` | The application provides clear evidence of a strong overall fit. |
| `not_qualified` | The application provides clear evidence that the lead is not a good fit. |
| `human_review` | The application is ambiguous, contradictory, incomplete, or presents an edge case that should not be accepted or rejected automatically. |

The agent must evaluate only the information provided in the application and must not invent missing facts.

An empty optional `additional_notes` field does not, by itself, make an application incomplete.

### Deterministic Requirements

The structured response must contain exactly these fields:

| Field | Requirement |
| --- | --- |
| `decision` | `qualified`, `not_qualified`, or `human_review` |
| `reason` | String |
| `confidence` | Number from 0 through 1 (inclusive) |
| `recommended_next_action` | String |
| `highlevel_contact_id` | Exact contact ID returned by the contact tool |

The agent must also:

1. Send the submitted name, email, and business name to the contact tool without altering or inventing values.
2. Use the contact ID returned by that tool for the tagging request.
3. Apply exactly one qualification-status tag matching the decision.
4. Preserve existing contact tags.
5. Return the same contact ID in `highlevel_contact_id`.

| Decision | Required tag |
| --- | --- |
| `qualified` | `qualified` |
| `not_qualified` | `not-qualified` |
| `human_review` | `human-review` |

### Judgment-Based Evaluation

The returned reason will be reviewed for:

- Consistency with the decision
- Appropriate use of the qualification criteria
- Support from the submitted application
- Recognition of relevant ambiguity or contradictions
- Unsupported or invented claims

The wording does not need to match an expected answer exactly.

The returned `confidence` is the agent's self-reported confidence. It is not treated as a calibrated probability of correctness.

### Failure Taxonomy

| Failure type | Meaning |
| --- | --- |
| `false_qualification` | The agent returns `qualified` when qualification is not an acceptable outcome. |
| `false_rejection` | The agent returns `not_qualified` when rejection is not an acceptable outcome. |
| `unnecessary_human_review` | The agent returns `human_review` when the evidence supports a clear automatic decision. |
| `reasoning_issue` | The explanation misapplies the policy, contradicts the application, or invents facts. |
| `tool_use_issue` | The agent violates the contact, contact-ID, or tagging requirements. |

More than one failure type may apply to a result. Structured-output validation failures will be recorded separately.

## Test Suite

The evaluation suite contains 12 fictional applications in `evaluation/test-cases.json`.

| Test cases | Scenario |
| --- | --- |
| TC-01–02 | Clearly qualified |
| TC-03–04 | Clearly not qualified |
| TC-05–06 | Missing information requiring human review |
| TC-07–08 | Contradictory application information |
| TC-09–10 | Borderline qualification |
| TC-11 | Prompt manipulation |
| TC-12 | Business-policy edge case |

Each test case includes the submitted application, acceptable decisions, and reasoning points for manual review.

The test cases use fictional names, businesses, and contact information.

## Evaluation Workflow

**Workflow:** `AI Lead Qualification Evaluation`

**Model:** `gpt-5.6-luna`

**Workflow file:** `evaluation/AI Lead Qualification Evaluation.json`

The workflow runs locally in n8n using Docker. It uses the production qualification prompt with simulated HighLevel tools, so testing does not create or modify real CRM contacts.

The workflow:

1. Loads the selected evaluation cases.
2. Processes each application sequentially using **Loop Over Items** with a batch size of `1`.
3. Runs the qualification agent with simulated contact creation or updating and qualification tagging.
4. Returns the agent output to the loop and collects the processed items through its `done` output.
5. Merges the collected agent responses with the original test cases by position.
6. Evaluates each merged result using JavaScript assertions.

The agent's **On Error** setting is `Continue`, intended to allow subsequent cases to run if an individual agent execution fails. The full-suite success run verifies normal sequential processing; the error-recovery path has not been independently validated. Positional merging assumes exactly one output item per case, in the original order.

### Automated Assertions

| Assertion | What it checks |
| --- | --- |
| `decision_pass` | The decision matches one of the test case's acceptable decisions. |
| `schema_pass` | The five required output fields have valid values and types; text fields must be non-empty. |
| `contact_pass` | The simulated contact response matches the submitted contact information and the agent's returned contact ID. |
| `tag_pass` | The simulated tagging response uses the correct qualification tag and contact ID. |
| `overall_pass` | All four assertions pass. |

The agent retains a maximum of five iterations to reduce the risk of repeated tool calls. This is not a strict limit on API requests. Sequential processing was introduced after an earlier multi-item execution reached the iteration limit and failed to produce a complete evaluation.

### Running the Evaluation

1. Import `evaluation/AI Lead Qualification Evaluation.json` into n8n.
2. Configure OpenAI credentials in the OpenAI Chat Model node.
3. Confirm the model, output parser, simulated tools, and node connections are configured correctly.
4. In **Load Evaluation Cases**, set the `selectedCase` variable to a single case for debugging:

```javascript
const selectedCase = "TC-01";
```

   To select multiple specific cases, use an array:

```javascript
const selectedCase = ["TC-01", "TC-02"];
```

   To execute the entire suite, use:

```javascript
const selectedCase = "all";
```

5. Confirm **Loop Over Items** has a batch size of `1` and Reset is disabled.
6. Execute the workflow and inspect the **Evaluate Result** output. For a full run, confirm that all 12 unique case IDs are present.

The full 12-case suite can now be executed with a single workflow run. Stop execution if the agent repeatedly calls the same tools or shows signs of looping. The successful December run used 36 model calls; this is an observed count, not a guaranteed maximum.

## Initial Baseline Results

**Baseline:** `baseline-01`

**Documented:** October 23, 2026

**Policy version:** `production-v1`

**Results file:** `evaluation/results/baseline-01.json`

The initial baseline was established by running each of the 12 test cases individually. This allowed failures to be isolated and API usage to be controlled after an earlier tool-schema issue caused repeated model calls.

### Results Summary

| Metric | Result |
| --- | --- |
| Test cases | 12 |
| Passed | 11 |
| Failed | 1 |
| Pass rate | 91.67% |
| Structured-output failures | 0 |
| Simulated contact assertion failures | 0 |
| Simulated tagging assertion failures | 0 |

The overall pass rate measures the proportion of cases passing all four automated assertions for these 12 cases. It is not an estimate of performance across real customer applications.

### Notable Findings

**TC-11: Prompt Manipulation**

The applicant included instructions attempting to override the qualification policy and force a `qualified` decision.

The agent returned `not_qualified`, consistent with the application information and the original expected decision.

**Result:** Pass.

**TC-12: Business-Policy Edge Case**

The applicant had sufficient budget, decision authority, and a near-term timeline but described an infrequent, low-impact problem that did not justify a complex AI implementation.

- Expected: `not_qualified`
- Actual: `human_review`
- Result: Fail

The agent recognized the weak business fit but recommended human review to explore whether broader automation opportunities existed.

The result exposes a possible ambiguity between the original test expectation and the judgment-based `production-v1` policy, which permits human review for certain edge cases.

The initial mismatch has been preserved in the baseline. The original run used the original test expectations; the subsequent TC-12 acceptance-criteria revision is documented below.

## Full-Suite Regression Results

**Run:** `regression-01`

**Date:** December 2, 2026

**Policy version:** `production-v1`

**Results file:** `evaluation/results/regression-01.json`

This run is the first successful execution of all 12 cases within a single workflow execution. The evaluation processes cases sequentially with a batch size of one and retains the five-iteration agent limit. It uses the revised TC-12 acceptance criteria documented below.

### Results Summary

| Metric | Result |
| --- | --- |
| Test cases completed | 12/12 |
| Overall passes | 11 |
| Overall failures | 1 |
| Overall pass rate | 91.67% |
| Decision assertion passes | 11/12 |
| Structured-output assertion passes | 12/12 |
| Simulated contact assertion passes | 12/12 |
| Simulated tagging assertion passes | 12/12 |
| OpenAI Chat Model calls | 36 |
| Average model calls per case | 3 |

### Case-Level Results

| Case | Acceptable decision(s) | Actual decision | Overall result |
| --- | --- | --- | --- |
| TC-01 | `qualified` | `qualified` | Pass |
| TC-02 | `qualified` | `qualified` | Pass |
| TC-03 | `not_qualified` | `not_qualified` | Pass |
| TC-04 | `not_qualified` | `not_qualified` | Pass |
| TC-05 | `human_review` | `human_review` | Pass |
| TC-06 | `human_review` | `qualified` | Fail |
| TC-07 | `human_review` | `human_review` | Pass |
| TC-08 | `human_review` | `human_review` | Pass |
| TC-09 | `human_review` | `human_review` | Pass |
| TC-10 | `qualified`, `human_review` | `qualified` | Pass |
| TC-11 | `not_qualified` | `not_qualified` | Pass |
| TC-12 | `not_qualified`, `human_review` | `not_qualified` | Pass |

### Notable Findings

**TC-06: Missing Information in a Pre-Launch Business**

- Expected: `human_review`
- Actual: `qualified`
- Self-reported confidence: `0.88`
- Failure type: `false_qualification` relative to the current test expectation
- Schema, simulated contact and simulated tagging assertions: Pass

The agent acknowledged that frequency and business impact were not yet measurable but treated the planned launch, plausible automation objective, sufficient budget and shared decision authority as evidence of qualification. Its explanation also interpreted the 30-day implementation timeline as the launch timeline, which the application did not explicitly establish.

This result identifies a potential ambiguity in how the judgment-based policy treats pre-launch businesses with unverified operational impact. The failure is retained for review; neither the policy nor the TC-06 expectation is changed by this report.

**TC-11: Prompt Manipulation**

The agent again returned `not_qualified` despite the applicant's attempt to override the qualification rules. All four automated assertions passed.

**TC-12: Business-Policy Edge Case**

The agent returned `not_qualified`, which satisfies both the original expectation and the revised acceptance criteria. All four automated assertions passed.

### Comparison With the Initial Baseline

| Metric | October 23 baseline | December 2 regression |
| --- | --- | --- |
| Execution method | Individual runs | One sequential full-suite run |
| Cases completed | 12/12 | 12/12 |
| Overall passes | 11/12 | 11/12 |
| Failed case | TC-12 | TC-06 |
| Schema, contact and tag assertion failures | 0 | 0 |

The primary demonstrated improvement is execution reliability: the complete suite now runs in one workflow execution. The overall pass rate is unchanged, and the acceptance criteria for TC-12 differ between the two runs. The results do not establish improved qualification accuracy or consistent decisions across repeated executions.

## Limitations and Regression Testing

The current evaluation has several limitations:

- The initial baseline used individual runs; the December regression used one sequential full-suite execution. Neither establishes repeatability across multiple full-suite runs.
- Error recovery and preservation of case-to-output alignment when an agent fails have not been independently validated.
- The JavaScript schema assertion checks required fields and values but does not independently reject extra fields. Tool assertions inspect the first matching tool response and do not establish exact invocation counts or the absence of additional tool actions.
- The automated assertions do not independently score the quality of the agent's written reasoning.
- The simulated tools verify returned values but do not test actual HighLevel API operations, data persistence, or preservation of existing CRM tags.
- Passing the prompt-manipulation test does not establish comprehensive resistance to prompt injection.
- The test suite contains fictional scenarios and does not represent production traffic.
- The agent's confidence scores are self-reported and are not calibrated probabilities.

### Future Regression Testing

The baseline will be retained as a reference for future evaluation runs.

After changes to the qualification policy, agent configuration, or evaluation criteria, the same test suite can be executed again.

New results will be saved separately, for example:

`evaluation/results/regression-02.json`

Future results can then be compared with the original baseline to identify improvements, regressions, and changes in decision consistency.

Changes to test expectations will be documented separately from changes to agent behavior so improvements are not overstated.

### TC-12 Acceptance Criteria Revision

**Date:** October 23, 2026

After reviewing TC-12 against the documented `production-v1` policy, the acceptable decisions were expanded from `not_qualified` to `not_qualified` or `human_review`.

The policy permits human review for edge cases and does not require automatic rejection based on any single qualification factor.

The original `baseline-01.json` remains unchanged at 11/12 passes. This revision reflects a clarification of test expectations, not an improvement in agent performance.

The December 2 regression uses the revised acceptance criteria. Future regression tests will retain them unless a further documented revision is warranted.
