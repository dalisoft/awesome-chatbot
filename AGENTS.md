# AGENTS

Contributor & AI-agent guide for `dalisoft/awesome-chatbot`.

## Automated CI Pre-Flight & Audit Checklist (MUST PASS)

Every external PR is audited automatically by `dalisoft/awesome-ci-action`. Verify **all** items below before opening or updating a PR so CI passes on the first try:

1. **Allowed files:** Edit only `README.md` (1 entry per PR).
2. **Markdown formatting (`rumdl`):** Run `rumdl fmt --config .rumdl.toml README.md` and verify `rumdl check --config .rumdl.toml README.md` exits 0.
3. **Signed commits:** Every commit MUST be GPG/SSH-signed (`git commit -S`).
4. **PR title:** Use Conventional Commits format, e.g. `docs(providers): add ExampleChat`.
5. **Branch freshness (preferred):** Keep your branch up to date with `master`.
6. **Author eligibility:** GitHub account must be ≥ 60 days old and must have starred `dalisoft/awesome-chatbot`.
7. **Project / domain age (STRICT):** Domain (RDAP) or GitHub repo must be **≥ 45 days old** (and ≥ 15 GitHub stars for GitHub repos). Projects **≤ 15 days old** are strictly rejected and auto-closed.
8. **URL hygiene:** Direct canonical HTTPS URL only — no redirects, no UTM/ref/affiliate params, no URL shorteners, and no trailing `/`.
9. **No duplicates:** Case-insensitive `grep` against `README.md` before adding.

## Content & Section Rules

- **In scope:** Local or self-hosted AI chatbots/models, hosted AI chatbot providers, LLM inference APIs, and AI chatbot leaderboards/resources.
- **Out of scope:** Generic VPS/web hosts, UI libraries, CMS platforms, spam wrappers, non-AI chat apps, or dead sites.
- **Table format:** Fill all columns accurately (`Name`, `Provider`, `Price` / `Minimal plan`, `Features`) and place under the matching section (`Local / Self-hosted`, `Providers`, `LLM/Inference API`, or `Resources`).
- **Language:** Website / docs must have an English version.
