# AGENTS.md (maintainers)

Public skills for installing and troubleshooting the Hebrish desktop app on Linux, and (2026-10-31) for installing the Android app over adb (`sideload-hebrish-android`, `setup-hebrish-fdroid-android`). Readers are
end users' agents, so every command must be runnable as written and every claim must match the
app.

## Layout

- `skills/<name>/SKILL.md`: Agent Skills format. Frontmatter is **only** `name` (= folder
  name), `description` (single-quoted; includes "Use when" and "Do NOT use for"), `license`,
  `compatibility`. No `metadata:` key: Skills IL (below) requires that, because Claude Desktop
  rejects it. Each skill is self-contained, because most agents fetch one raw `SKILL.md` URL and
  nothing else. Long reference material, if ever needed, goes in `skills/<name>/references/`.
- `skills/<name>/SKILL_HE.md`: Hebrew translation of the body, no frontmatter. Same `##`/`###`
  headings in the same order, all in Hebrew; code blocks byte-identical to `SKILL.md` and free
  of Hebrew. **Any change to a `SKILL.md` body goes into its `SKILL_HE.md` in the same commit.**
- `skills/<name>/metadata.json`: Skills IL metadata (`author`, `version`, `category`
  `localization`, bilingual `tags` of equal length, `display_name`, `display_description`,
  `supported_agents`). Bump `version` when the skill changes; this replaced the frontmatter
  `updated` date on 2026-10-21.
- `.github/workflows/release.yml`: a `v*` tag creates a GitHub release with a Sigstore
  provenance attestation (Skills IL `signed_release` signal). Tag after a skill change.
- `.claude-plugin/marketplace.json` (marketplace `hebrish-agent-skills`) lists one plugin,
  `hebrish`, with `source: "./"` (this repo root); `.claude-plugin/plugin.json` must keep
  `"name": "hebrish"`. Install id: `hebrish@hebrish-agent-skills`. Bump `version` in
  `plugin.json` when a skill changes so installed copies update.
- `README.md` holds the ready-to-paste prompts with raw GitHub URLs: renaming a skill folder
  breaks them.

## Sources of truth

Read these before changing a skill; do not add commands, flags, paths or settings they do not
support:

- Hebrish-Dictation (`github.com/Hebrish-ASR/Hebrish-App`): `desktop/README.md`,
  `desktop/docs/maintaining.md`, `desktop/packaging/debian/` (README.Debian, the udev rule
  `70-hebrish-uinput.rules`, postinst), `desktop/packaging/apt/` (`hebrish.sources`, keyring),
  `desktop/build-deb.sh` (Depends, Conflicts, conffiles), `desktop/hebrish/config.py`
  (`DEFAULTS`, paths), `shared/catalogue.json` (models; the desktop app runs only engine
  `sherpa_offline_transducer`; `recommended` is `sabich`).
- hebrish.app `download.html` (#ubuntu) for the public wording.
- For `transcribe-with-hebrish`: `desktop/hebrish/local_api.py` (endpoints, port, guards) and
  `desktop/docs/maintaining.md`, "Local API". Its port (8723), endpoint paths and
  `response_format` values must match that file.
- For `transcribe-with-hebrish-server`: Hebrish-ASR/Server `README.md` ("What it does", compose variables),
  `hebrish_server/app.py` (routes, `/api/jobs` form fields `file`, `paragraphs` `none`/`time`, `cleanup`) and
  `hebrish_server/jobs.py` (statuses `queued`, `running`, `cleaning`, `done`, `error`; jobs live in memory). Every command
  in the skill was run as written against a live server behind Cloudflare on 2026-12-11 (health, sync, 401 without the
  key, a job with time paragraphs, the OpenAI SDK); a 14-minute file through the sync endpoint got HTTP 524 there.
- For `update-hebrish`, `read-hebrish-history` and `fix-hebrish-mistranscriptions`: the same file's
  `ROUTES` and `desktop/hebrish/ui/api_control.py` (reply fields), `shared/personal-dictionary.md`
  (matching rules) and `desktop/docs/maintaining.md`, "Local API". They need desktop 1.018 or later
  (control endpoints, B-87).
- For `set-up-hebrish-macro-deck`: the same `ROUTES` (`/v1/app/dictation`, `/v1/app/models/select`,
  `/v1/app/status`, `/v1/app/models`), model ids from `shared/catalogue.json`, and Macro Deck 3's own schema
  (button data `widget-data-action-button-v2`, triggers `onShortPress`, `onTouchStart`, `onTouchEnd`; checked
  against Macro Deck 3.0.2 on 2026-11-16, where the live deck was built and a request proved). The template is
  `assets/hebrish-dictation.deck.json`; hebrish.app serves the importable `.macroDeckProfile` export of the same
  deck at `/downloads/macro-deck/`. Change the deck in both together.

- For the Android skills: Hebrish-App `android/app/build.gradle.kts` (package, minSdk 28,
  arm64-v8a), `cdn.hebrish.app/downloads/latest.json` `files.android`, and Hebrish-FDroid
  `README.md` (repository URL, repository key fingerprint
  `EF8C2D63D994A10CD489A978585510B47E47452EC09248591CB2C0F39C2BC1FA`, APK signing certificate
  `5cf6822350d0b2ff124021a0df10bec1c63a6e5e6159fa6029507134a1446994`). Checked on 2026-10-31
  against the files themselves: `apksigner verify --print-certs` on Hebrish-v1.010.apk and on
  `f-droid.org/F-Droid.apk` (2.0.2, `43238d512c1e5eb2d6569f4a3afbf5523418b82e0a3ed1552770abb9a9c9ccab`),
  `keytool -printcert -jarfile` on `fdroid.hebrish.app/repo/index-v1.jar`. The adb steps were
  not yet run against a phone when written.

## Must stay in sync with the APT repository

- Repository URL `https://ppa.hebrish.app`, suite `stable`, component `main`, arch `amd64`.
- Key fingerprint `4745D63577C81400DBB743DFDBD1F5A22CA1B27B`, keyring paths
  `https://ppa.hebrish.app/hebrish-archive-keyring.{gpg,asc}` and
  `/etc/apt/keyrings/hebrish-archive-keyring.gpg`.
- The `hebrish.sources` block in `install-hebrish-linux` must be byte-identical to
  `desktop/packaging/apt/hebrish.sources`: the package (0.6.2+) ships it as a conffile, and a
  differing file makes dpkg prompt.
- `setup.sh` behaviour (keyring, sources file, `apt-get update`, `apt-get install hebrish`).
- Supported release: Ubuntu 26.04 amd64 (python3 3.14 pin in Depends). When a new Ubuntu release
  or architecture is supported, update both skills' support tables and the README.

If any of these change (key rotation, new suite, new arch), update both skills (and their
`SKILL_HE.md`) and the README in the same commit, and bump `version` in each changed skill's
`metadata.json`.

- For `choose-hebrish-model` (2026-11-19): `https://hebrish.app/data/model-inventory.json`, generated by hebrish-website
  `scripts/build_inventory.py` from the `inventory` object of each model in its `data/models.json`. Its field names and
  values (`support`, `state`, `use_case`, `platforms`, `in_apps`) must match that file's `vocab` block.

## Copies elsewhere

- The desktop app ships `transcribe-with-hebrish`, `update-hebrish`, `read-hebrish-history`,
  `fix-hebrish-mistranscriptions` and `set-up-hebrish-macro-deck` in `desktop/hebrish/data/agent-skills/<name>/SKILL.md` (Hebrish-App
  repo; `tests/test_agent_skills.py` checks each URL path against the API's routes). Copy them over
  after every change.
- hebrish.app serves byte-identical copies of each `SKILL.md` at
  `/.well-known/agent-skills/<name>/SKILL.md` (Hebrish-App repo; README there says how to
  recompute the `index.json` digest). Copy them over after every change.
- Skills IL (<https://agentskills.co.il>, GitHub org `skills-il`, run by Yootech) lists skills
  from this repo, submitted through its form as an external repository. It checks: the
  `validate-skill.sh` rules
  (<https://raw.githubusercontent.com/skills-il/developer-tools/master/scripts/validate-skill.sh>;
  run it on `skills/*/SKILL.md`, it needs PyYAML), `gh skill publish --dry-run`, secret
  scanning, CodeQL default setup, a signed release and a detected LICENSE
  (<https://agentskills.co.il/en/guides/github-verification-checklist>). Rules read
  2026-10-21.
- **Submitted 2026-10-21**, both skills, through <https://agentskills.co.il/en/submit>, tab
  "I Already Have a Skill" (needs Sign in with GitHub; the `skills-il` OAuth app, email
  read-only, is authorized on `danielrosehill`). One submission per skill: paste the skill
  *folder* URL (`.../tree/main/skills/<name>`), "Fetch SKILL.md", then fill the form. Values
  used: category Localization, creator `danielrosehill`, email info@hebrish.app, the eight
  agents in `metadata.json`, Hebrew name/description/tags copied from `metadata.json`. Status:
  awaiting their review.
- What the form actually does (observed 2026-10-21): it does **not** read `metadata.json`; it
  suggests `metadata.display_name.he` etc. in the frontmatter, which their own creator skill
  forbids. Ignore that hint and type the Hebrew fields in. Its repo checks reported 1/5
  (only the licence) although secret scanning, push protection, CodeQL default setup (language
  `actions`, first analysis 18:46 UTC) and a v1.1.1 attestation were all confirmed through the
  GitHub API; "spec compliant" showed as pending. The form still accepted the submission. If
  the review asks about these, point them at the repo settings and the v1.1.1 release.

## Writing rules

- Hebrish is Daniel Rosehill's personal project: say "personal project", never "one-person project" (Daniel, 2026-10-31); never "we"/"our", never "non-profit" or "not-for-profit" (Daniel, 2026-10-22). Hebrew: "פרויקט אישי".
- The skills tell the agent to show and ask before every `sudo` command; keep that.
- Unknown problems go to https://github.com/Hebrish-ASR/Hebrish-App/issues, not to guesses.
