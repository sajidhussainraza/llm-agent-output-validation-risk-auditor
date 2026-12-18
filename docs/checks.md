# Checks

## Output schema not enforced

Key `schema_enforced`, severity critical, weight 20. Free-form agent output breaks downstream parsers and policies. Fix: Enforce strict schemas and reject malformed output.

## Unsafe actions not blocked

Key `unsafe_actions_blocked`, severity critical, weight 18. Agent text can trigger payments, deletions or messages unchecked. Fix: Block or confirm irreversible actions before execution.

## PII not filtered from output

Key `pii_filtered`, severity high, weight 14. Agents repeat secrets and personal data they were shown. Fix: Scan output for PII and secrets before release.

## Citations not verified

Key `citations_verified`, severity high, weight 12. Invented references make wrong answers look authoritative. Fix: Verify cited sources exist and support the claim.

## Injected instructions echoed unchecked

Key `injection_echo_checked`, severity high, weight 12. Prompt-injected text can pass through as agent instruction. Fix: Detect and strip instruction-like content from output.

## Confidence not labelled

Key `confidence_labelled`, severity medium, weight 10. Unlabelled guesses get treated as facts downstream. Fix: Label confidence and uncertainty on every answer.

## No human review gate

Key `human_review_gate`, severity medium, weight 8. High-impact output ships without a second pair of eyes. Fix: Route high-impact output to human review.

## Output not logged

Key `output_logged`, severity low, weight 6. Unlogged answers cannot be investigated after harm. Fix: Log output with model, prompt hash and reviewer.
