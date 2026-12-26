# Graduate Radar backlog

Open work only. Done items move to `docs/done.md` with what shipped, owner decisions (dated) and deviations. The full spec is `docs/build-spec.md`. Free-plan costs come from `docs/infra-capacity.md`.

Order: GR-001, GR-002, GR-003, then GR-008 (deploy early, owner decision 15 Nov 2026), then GR-004 to GR-007, GR-009, GR-010, GR-011, GR-012, GR-013. Then GR-015, GR-016, GR-017, one after another (owner decision 17 Nov 2026). Then GR-018, then GR-019 (GR-019 depends on GR-018). Items stay in ID order below. Sizes: S under half a day, M about a day, L more than a day.

Owner decisions that apply to every item (15 Nov 2026): `*.pages.dev` address for launch (replaced by `graduateradar.versionphi.com` in GR-012, owner decision 15 Nov 2026); name Graduate Radar; 2 to 3 brand directions on `/design`, owner picks; Apply button on detail pages only; Cloudflare Web Analytics only, no Mixpanel; public repo `heisX3N0/graduate-radar-web` cloned into this folder; Cloudflare Pages, not Workers; spec fixes applied in place (spec section 14).

---

- [ ] **GR-019 Trim project rules that repeat global rules** (S)
  - **Why:** after GR-018, `CLAUDE.md` loads next to the global rules in every session, and some of its lines restate a global rule. Two copies of one rule cost context in every session and can drift apart; the global rules ask a project's CLAUDE.md to add project rules only. Lines found on 26 Dec 2026 (line numbers as of that day; GR-018 does not move them):
    1. Line 28 (Reviews): "Run `/code-review` on the diff before opening each PR and put its findings ... in the PR's Review section" and "Merge with a merge commit" repeat the global working loop. Project-specific: "No automatic PR review on this repo", "and how each was answered" (stricter than the global rule), and the owner decision of 15 Nov 2026.
    2. Line 43 (Website rules): "no em or en dashes anywhere" repeats the global writing style. Project-specific: "Plain, warm British/Nigerian English in UI copy", "(the dash check enforces this)", and the schedule sentence with its check.
    3. Line 44 (Website rules): "run the gates" repeats the global working loop. Project-specific: "check the page at 360 px width".
    4. Line 48 (Infrastructure cost): "Every backlog item and PR has a Cost line ...: per user action, each free limit it uses, ending with the capacity effect" repeats "Cost means free-plan capacity". Project-specific: the pointer to `docs/infra-capacity.md` and "Pages builds are the scarcest limit (500 a month, shared with other projects on the account)".
  - **Do:** rewrite the four lines to keep only their project-specific parts. Change no other line, and leave the "Global rules" section as GR-018 left it.
  - **Tests:**
    1. No project-specific part is lost: each part named in Why is still in `CLAUDE.md`.
    2. The "Global rules" section is unchanged and still last (diff against the global rules prints nothing).
    3. A case-insensitive `git grep` for the private rules repository's name still finds nothing (run by hand, as in GR-018).
    4. All five gates pass.
    5. Happy path: none of the four lines restates a global rule; the owner reads the diff and agrees.
  - **Docs:** `CLAUDE.md` only.
  - **Cost:** per visitor: none. Pages builds: about 2 (1 preview, 1 at merge; estimated as in GR-018). Dev only: about 50 fewer tokens in every session's context (estimated at 4 characters a token from the text removed). Money: $0. Users supported: unchanged.
  - **Depends on:** GR-018 merged.
  - **Open questions for the owner:** none.
  - **Owner decisions (2026-12-26):** log this as its own item after GR-018, listing the lines and keeping their project-specific parts.
