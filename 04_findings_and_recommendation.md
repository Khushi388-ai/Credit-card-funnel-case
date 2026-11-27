# Findings and Recommendation

All funnel rates are assumptions for learning (see 03_funnel_model.xlsx; blue cells are editable). Per 1,000 applications started:

| Stage | Conversion | Remaining | Lost | Type |
|---|---|---|---|---|
| Completes form | 65% | 650 | 350 | Friction |
| Identity verified | 70% | 455 | 195 | Friction |
| Approved by underwriting | 60% | 273 | 182 | Risk decision |
| Accepts offer, consents | 90% | 245.7 | 27.3 | Friction |
| Card delivered | 95% | 233.4 | 12.3 | Operations |
| Activated within 30 days | 80% | 186.7 | 46.7 | Engagement |

Overall yield: 18.7%. Friction losses: 572 (avoidable). Risk-decision losses: 182 (by design).

## Bottleneck
- Largest absolute loss: form completion (350).
- Lowest conversion: credit approval (60%), but this is a risk decision, not a design problem.

## Sensitivity: improve one stage by 10 points
| Stage | Gain in activated cards |
|---|---|
| Credit approval | +16.7% (risk decision; needs risk sign-off) |
| Form completion | +15.4% |
| Identity verification | +14.3% |
| Activation | +12.5% |
| Offer acceptance | +11.1% (capped at 100%) |
| Card delivery | +5.3% (capped at 100%) |

Cost per activated card, assuming Rs 800 per started application: Rs 4,284 now; Rs 3,713 if form completion rises 10 points.

## Recommendation
Test friction fixes first: shorten the form with save-and-resume, add clear KYC guidance with an easy retry, and send activation reminders. Do not loosen credit rules to raise conversion.
**We give up:** design effort and some richer data capture.
**Mitigation:** A/B test each change and track completion by step.
**To confirm:** real funnel data by step, KYC failure reasons, and a compliance review of any change.
