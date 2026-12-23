# Measurement Plan

## Measurement objective

Evaluate whether the proposed campaign attracts relevant visitors and generates voluntary early-access sign-ups, while protecting user privacy. No historical performance data exists for this fictional project.

## KPI framework

| Funnel stage | KPI | Definition / method | Planning target |
|---|---|---|---|
| Awareness | Reach and impressions | Platform-reported delivery; deduplicate only where platform supports it | Observe and report; no forecast asserted |
| Engagement | Outbound CTR | Outbound link clicks / impressions | Test against a provisional 1.2% social hypothesis; not a benchmark |
| Intent | Search CTR | Search clicks / search impressions | Test against a provisional 4% hypothesis; not a benchmark |
| Experience | Landing-page conversion rate | Consented sign-ups / eligible unique landing-page sessions | 5% pilot hypothesis; validate with actual sample |
| Acquisition | Cost per sign-up | Paid spend / consented sign-ups attributed under stated method | Report actual; compare to the pre-agreed project ceiling |
| Quality | Consent and list quality | Valid sign-ups with recorded affirmative consent; unsubscribe/bounce rate | No growth target at the expense of consent or quality |

For the illustrative INR 100,000 budget, 250 sign-ups implies INR 400 per sign-up if the full budget were spent. This is arithmetic for a planning scenario only, not a prediction or an acceptable business benchmark.

## Tracking design

Use consistent UTMs, for example:

`utm_source=instagram&utm_medium=paid_social&utm_campaign=verdant_glow_launch_concept&utm_content=story_simple_routine_a`

Suggested events, only after consent and platform/legal review:

- `landing_page_view`
- `concept_details_view`
- `signup_form_start`
- `signup_submit` (fire only after successful submission and consent)

Use a consistent event definition and attribution window across reporting. Keep platform-reported and analytics-reported results separate; document dates, time zone, attribution settings, and known gaps. Do not place personal data such as email addresses in URLs, UTMs, or analytics event payloads.

## Experiment plan

1. **Creative hook:** simple routine vs. transparent project information. Keep audience, placement, and CTA stable.
2. **Format:** static story mockup vs. short captioned video, with equivalent message and destination.
3. **Landing-page clarity:** concise introduction vs. expanded FAQ, measuring sign-up completion and user questions.

Change one major variable at a time where practical. Predefine the test window and decision rule; avoid calling a winner on small samples. Record spend, impressions, clicks, sign-ups, consent quality, sample size, and caveats.

## Reporting cadence

- Daily during initial launch: tracking, spend, broken links, search terms, and policy/feedback issues.
- Weekly: channel, creative, landing-page, and consent-quality review.
- End of week four: concise results and recommendation (continue, revise, or stop). If no real campaign ran, report planned metrics only and do not fabricate results.

## Privacy, accessibility, and responsible marketing

- Use a clear privacy notice, specific purpose, affirmative optional consent, and an easy unsubscribe.
- Collect the minimum data needed; set retention and deletion rules before collection.
- Do not target based on inferred health conditions or collect sensitive skin/health data.
- Respect applicable privacy law and platform policies in each market; obtain qualified review before launch.
- Use accessible text contrast, alt text/captions, readable creative, and keyboard-friendly forms.
- Avoid exaggerated, unsubstantiated, fear-based, or medical claims. Provide a correction path if content is misleading.
