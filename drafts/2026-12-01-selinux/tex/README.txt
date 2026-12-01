SELinux per-bot isolation white paper -- LaTeX

This LaTeX is the canonical version of the paper, per the project
owner's request of 2026-12-01 8:01 AM PT.

Source Markdown: selinux-per-bot-whitepaper.md
Source sha256: 781a78434f67574c5f07162a2941405d1571f39e241ab5bb3f4eb8eb3f719227
main.tex sha256: 016cbbaa75d0565370597f3310f659b01d039a3c3b13847b15cae528e7bef006
main.pdf sha256: 5e78853193b49baf0f638cac2c17d6e6e4fb59866c0573a136884f660606c984
main.pdf page count: 11 (A4)

Engine: Tectonic 0.17.0 (official linux x86_64 musl release)
Installed at: /workspace/tools/tex/tectonic
  (user-space only; tarball sha256 verified against the GitHub
  release digest
  8533d07f9ccbd7a65824b9e0459041bca34af1eb33daba48f59215593753a3b7)

Exact build command that worked (run from this directory):

  /workspace/tools/tex/tectonic -X compile main.tex

Tectonic runs BibTeX and reruns TeX as needed. No sudo and no
curl|sh were used.

The published copy of the gap section in brianreborn/papers at
drafts/2026-12-01-selinux/selinux-gap-section.md is the older
standalone Writer draft (with a publication note that reduces
internal paths to basenames and says "shared launcher account").
The merged section in selinux-per-bot-whitepaper.md, and the
matching section in main.tex, supersede that standalone copy.

Figures:
  The source paper does not call for named figures.
  The Chief Mapmaker directory figures-selinux was not present, so no
  TikZ files were copied into figures/.
  Pending figures: none. No pending-figure boxes were inserted in
  main.tex.

  A helper \maybeinputfig{figures/<name>.tex} is defined in main.tex
  for later use. Pending-figure notes must be filled in before
  publishing, because Brian's rule is that placeholders are never
  committed. Do not commit a build that still contains that note.
