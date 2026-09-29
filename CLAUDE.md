# CLAUDE.md — NoamLoewenstern/NoamLoewenstern (GitHub profile repo)

`README.md` renders at github.com/NoamLoewenstern. Every push to `main` is instantly public — no build, CI, or tests exist here.

**Layout:** `README.md` (live profile: header, badge rows, summary cards, project table) · `assets/` (header image + Talon logo, referenced via relative paths) · `.profile-redesign/` (local-only redesign drafts, git-excluded — never commit).

## Rules
- After editing README.md, verify every external image URL — shields.io, github-profile-summary-cards.vercel.app and flagpedia.net fail silently (a broken card/badge just shows as a broken image):
  `grep -oE 'https?://[^" )]+' README.md | sort -u | while read -r u; do echo "$(curl -sL --max-time 30 -o /dev/null -w '%{http_code}' "$u") $u"; done`
  (`999` from linkedin.com is LinkedIn blocking curl — expected, not link rot.)
- 200 is not enough for badges: bad params (e.g. a `style=` typo like `flat-squareww`) and logo slugs removed from simple-icons (currently: linkedin, powershell, playwright, visual-studio-code, amazon-aws) degrade silently — spot-check the rendered badge.
