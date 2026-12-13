# AdSense: production only

Read this before starting or handing off any work or QA from `ai-issues/`. This is a repository rule, not a request to add advertising or change the live site.

## Before opening the site

- Never load real AdSense in local development, locally served production builds, private/LAN or custom development hosts, deploy previews, staging, CI, or automated QA. This includes `localhost`, `127.0.0.1`, IPv6 loopback, and a production URL opened by a test runner. Do not use browser extensions, a visual hide, or consent being unset as the safety control.
- Before navigating in automated QA, install a context-wide network block for real ad endpoints and record attempted requests. Start from a fresh context, prevent service workers from bypassing interception where supported, and keep the block in place on all tabs. Use inert placeholders or mocked ad responses. If you cannot prove live ads are blocked, do not open the site in that environment; record the blocker and fix or mock the ad entry point first. Never click a real ad.
- This note is a guardrail. It does not certify that the existing code already passes it. On an unmonetized repo, do not add ad code.

## When touching ad loading or shared layouts

- Inventory every AdSense entry point: server or static HTML, root layouts, client loaders, tags, Auto ads, slots, refresh, and ad network hints. Use the existing architecture and keep the diff small.
- Fail closed before emitting any live ad script, request, slot push, refresh, preload, preconnect, or DNS prefetch. Require an explicit allowlist of the repo's approved public production hostname(s), plus trusted deployed production context where available. Neither a build flag alone nor a substring/suffix check is enough. Do not trust arbitrary forwarded headers. Handle static builds so HTML served locally or in previews does not eagerly contact an ad network; check emitted HTML before hydration and runtime behavior after navigation.
- Preserve publisher IDs, placement, Auto ads settings, existing production consent and eligibility, and production page behavior. Do not alter ads.txt, Cloudflare configuration, deploy settings, release schedules, or production ad code as a side effect of adding or reading this note.

## Evidence during development

- Cover local dev, a locally served production build, and a preview/unknown host. Block outbound ad calls before navigation and assert zero attempts to reach live ad endpoints, including during hydration and client-side navigation. Audit generated HTML and response hints so early requests aren't missed.
- With network interception and mocks, verify the approved production route can still load exactly the intended ad paths when consent permits and does not load them when consent forbids. Do not hit live ad services in a test. Report verified hosts and any unsupported checks.
- Do this while developing, not as a new last-minute release gate. Do not push, deploy, or change a release schedule without separate authorization.

## Verify ads after an authorized production release, once

- On a monetized site, fold one ad check into the existing post-deploy smoke check and normal release report. Do not run a separate recurring check or send a separate success notification. Verify the actual deployment/commit and canonical hostname. On a representative ad-eligible live route, confirm expected ad integration and placement/consent are intact using a read-only check or intercepted browser smoke test. Do not generate real ad traffic with an automated browser, click ads, or repeatedly reload pages.
- Confirm live serving with available passive evidence from real traffic, such as AdSense impressions for the production hostname after deployment. Eligibility, tags, and mocked fill are not proof that real ads served. If data is delayed or unavailable, say that live fill is not yet verified in the normal release report; reuse any existing reviewed reporting checkpoint rather than repeatedly polling. Escalate confirmed regressions, not a single empty slot or unfilled request. If verification finds a regression, preserve the release rollback protocol and report the smallest justified fix.

**Weekly cap: at most five live AdSense verifications per site**, Monday to Sunday in Toronto time, across all agents working on that site. Keep one per authorized release, not five by default. Record the date and deploy in the site's existing release tracker before checking so agents share the same count. If capped or the count is unavailable, defer the ad check and note it in the normal report; do not create a new release blocker, recurring check, or catch-up run. Checks must be read-only or use network interception; confirm serving from real visitors' passive AdSense data, never test-generated impressions. Non-live mocked or offline QA does not count.
