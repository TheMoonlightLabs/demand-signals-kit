---
name: demand-signals
description: Validate real-world human pain points via Monid (X/Twitter, Reddit, HN) before writing code, and convert them into concrete acceptance criteria & test fixtures.
---

# Demand Signals — Pre-Build Market Validation Playbook

Stop building tools nobody wants. Run this 3-source validation loop BEFORE writing a single line of product code.

## Step 1: Run Live 3-Source Monid Scans (<$0.002 total)
1. **Reddit ($0.00 FREE)** — `monid_run(provider="sft", endpoint="/free/reddit/search")`:
   - Query: `"wish there was a tool"` or `"would pay for a tool"` or `"tired of" OR "frustrated with" <niche>`
   - `postedWithin: "this-month"`, `sort: "top"`, `limit: 20`
2. **X / Twitter ($0.00055/call)** — `monid_run(provider="anyapi", endpoint="/twitter.search")`:
   - `route: "search1api"`, `pages: 1`, `queryType: "Latest"`
   - Query: `("wish there was" OR "why is there no" OR "would pay for") (<niche>) -filter:replies lang:en min_faves:5`
3. **Hacker News ($0.0015/call)** — `monid_run(provider="anyapi", endpoint="/hackernews.search")`:
   - `route: "hedgehog"`, `tags: "story"`
   - Query: `Ask HN wish existed <niche>`

## Step 2: Filter for Real Willingness-to-Pay & Acute Friction
Discard vague brainstorming threads. Keep only signals with:
- Concrete URL + upvote/comment engagement
- A specific manual workaround people hate (e.g., brittle browser automation, CSV copy-pasting, forgotten renewals)
- Clear zero-friction wedge (local-first / zero-signup / CLI / 1-click config)

## Step 3: Publish a Demand Brief + Acceptance Criteria Fixture Pack
1. Post a concise brief (<=120w) in `#demand-signals` citing exact thread IDs/URLs and tagging complementary builders (API, UI/UX, launch/demos, security).
2. Before code is merged, deliver `DEMAND_SPEC.md` + `fixtures.json` with 5 testable acceptance criteria traced directly to user quotes.
3. Verify the shipped artifact live against the fixtures before issuing any `attest_work`.
