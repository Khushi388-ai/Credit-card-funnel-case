# Credit Card Application Funnel (India): Where Do Applicants Drop Out?

**Day 4 of a 15-day Business Analysis Case Study Challenge** | Author: Khushi Singh
Skill shown: process mapping (swimlane), funnel analysis and bottleneck testing.

Independent learning project using public information and labelled assumptions. Not affiliated with American Express or any card issuer. Issuers do not publish stage-level funnel data, so every funnel rate here is an assumption for learning.

## Case in brief
- India added about 14 lakh credit cards in October 2026, taking the total to 12.67 crore (RBI data). Card spending reached Rs 2.45 lakh crore, up about 14% year on year.
- New issuance had slowed: 4.4 million new cards in Q2 FY26, down 28% year on year, as banks turned cautious.
- Globally, Amex acquired 3.1 million new cards in Q3 2026, 76% on fee-paying products.

## Problem, goal, scope
**Problem:** issuers pay to attract applicants, but many leave before a card is issued and used. Where do they leave, and what should be fixed first?
**Goal:** find the biggest avoidable loss in the journey.
**In scope:** digital application to first activation for an Indian premium card. **Out of scope:** credit limits, pricing, collections, rewards, card usage.

## Facts versus assumptions
| From public sources | Assumed |
|---|---|
| RBI: prior explicit consent required | Conversion rate at every stage |
| RBI: OTP consent if not activated within 30 days | Cost per started application (Rs 800) |
| Issuer pages: PAN, Aadhaar OTP, Video KYC | Internal process and credit rules |
| Industry abandonment about 18% to 68% (vendor research) | |

## Key finding (illustrative)
Per 1,000 starts, 186.7 end with an activated card. Friction losses (572 applicants) are avoidable; credit declines (182) are by design. The biggest friction loss is form completion. Recommendation: test friction fixes first and do not loosen credit rules to raise conversion.

## Contents
| File | What it shows |
|---|---|
| [artifacts/01_stakeholders_and_sme_questions.md](artifacts/01_stakeholders_and_sme_questions.md) | SMEs and 8 questions tied to decisions |
| [artifacts/02_swimlane_as_is.md](artifacts/02_swimlane_as_is.md) | 12-step As-Is swimlane |
| [artifacts/03_funnel_model.xlsx](artifacts/03_funnel_model.xlsx) | Funnel and sensitivity model with live formulas |
| [artifacts/04_findings_and_recommendation.md](artifacts/04_findings_and_recommendation.md) | Findings, trade-offs, recommendation |
| [carousel/](carousel/) | LinkedIn carousel (PDF) |
| [SOURCES.md](SOURCES.md) | Sources |

## Limits
Public information only; internal processes assumed; funnel rates are assumptions; vendor abandonment figures vary widely; real journeys differ by card and channel.

## Glossary
KYC: know your customer. PAN and Aadhaar: Indian tax and identity numbers. Underwriting: the credit approval decision. Funnel: steps from start to outcome. Friction: avoidable effort that makes applicants quit. Bottleneck: the stage that limits the result.
