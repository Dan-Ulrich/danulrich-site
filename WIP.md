# WIP - danulrich-site

## What this repo is for
The public source of danulrich.com: a professional home page and a tag-filterable resume at /resume,
built on Astro (Nano theme) and deployed through Cloudflare Pages (source: CLAUDE.md, README.md).
Content source of truth is `src/data/resume.json`. Commits to `main` go live (CLAUDE.md, "Deploys").

## Where to resume
- Most recent design document in the repo: `docs/superpowers/specs/2026-08-06-blog-section-scaffold-design.md`
  (blog section scaffold).
- Most recent decisions: `DECISIONS.md` (blog build-out is scaffolding only; real blog topics are not yet decided).

## Open loops visible in the files and git history
- Blog topics: DECISIONS.md (2026-08-06) says real content topics are a separate decision not yet made.
  The `src/content/blog`, `projects` and `work` folders are empty in the current checkout.
- Branches on GitHub: `phase-2-resume` and `astro-7-upgrade` are already merged into `main`. Unmerged as of
  2026-10-22: 19 `dependabot/npm_and_yarn/*` update branches and one unmerged feature branch. Whether each is
  still wanted or abandoned: NOT CHECKED.
- Dependabot opens weekly update pull requests; per CLAUDE.md, run `npm run build` after any dependency change.

## Planned: tailor the site to lane and to the specific job, daily (added 2026-12-03, Dan's direction)
Status: PLAN ONLY. Nothing built. Not decided: items marked DECIDE. This was not a consideration when the site was built:
today `resume.json` is one static, lane-filterable copy. Dan wants the site to use ALL career content and be tailored to the
lane and, beyond that, to the specific job description, on a daily basis.

**Owner rule.** `dan-career-ops` owns every resume fact and the tailoring engine (triage, lane, JD intake, tailor-resume skill,
fact-verifier). This repo only RENDERS what career-ops hands over. No resume fact is written here from memory (see
`src/data/README.md` golden rule). Work on the career side is done in that repo's own session, never from here.

**Public-site risk (decide before step 5).** This repo and danulrich.com are public. A page tailored to a named job or employer
would reveal what Dan is applying for. So job-specific views must NOT be public pages (DECIDE: Access-locked preview or
unlisted token page, noindex, or a downloadable PDF only). Lane-level tailoring is fine on the public page.

### Steps
1. **Dependencies first (this repo).** Merge the 10 Dependabot PRs one at a time, build after each, check the Cloudflare preview.
   Reason: a stable base before the data model changes. (Status 2026-12-03: all 10 previews passed; #32 astro needs a rebase.)
2. **Audit `resume.json` against career-ops** (career-ops session): compare with `knowledge/01` master resume, `04` proof bank,
   `05` bullet library; list stale roles, missing current role, wording drift. Dan approves the list; fixes go in career-ops
   knowledge first, then are copied over.
3. **Define the handoff contract** (career-ops + this repo): career-ops produces a versioned JSON (same shape as `resume.json`
   plus `lane`, `jd_id`, `generated_at`, `fact_check: pass`) from its already fact-verified bullet library. This repo never edits
   it. DECIDE the transport: a file committed to a private location, or pulled at build time.
4. **Make the site data-driven by variant** (this repo): `/resume` renders the default lane-filterable file; a variant file selects
   lane, bullet order and the through-line. Build must fail if `fact_check` is not `pass` or the file is missing fields.
5. **Per-job view** (this repo, after the DECIDE above): one locked variant per active Pursue, created from the JD triage output,
   expired when the role is closed.
6. **Daily refresh** (career-ops side): the daily routine regenerates variants only for roles triaged Pursue/Stretch that day,
   runs fact-verifier, and publishes. Nothing outward goes live without Dan's go (autonomy charter: GREEN = build drafts and
   branches; ASK before anything public). Preview first, then merge.
7. **Self-interests content** (this repo): DECIDE which interests go public (projects, blog topics, about). The `blog`,
   `projects` and `work` folders are empty scaffolding today (DECISIONS.md 2026-08-06).
8. **Proof**: `npm run build` passes; render and look at `/resume` default and one variant; a checker confirms every bullet in a
   variant exists in the career-ops bullet library (target stated before, actual reported after).

### Where to use these steps
- Steps 2, 3 (producer half) and 6: open a session in **dan-career-ops**; use `skills/tailor-resume.md`, `skills/triage.md`,
  `skills/intake-jd.md` and `skills/update-knowledge.md`, and the fact-verifier.
- Steps 1, 4, 5, 7, 8: this repo (danulrich-site), on a branch with a preview.
- Cross-repo questions or a shared contract note: the personal-brain hub (it routes; it does not write into either repo).
