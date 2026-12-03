# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Every entry links the GitHub issue that tracked it — see the Workflow
section in [AGENTS.md](AGENTS.md) for how work flows from issue to
`develop` to a tagged release.

## [Unreleased]

Changes land here as they're merged to `develop`, then move under a
version heading when that state gets tagged and merged to `main`.

## [0.15.1] - 2026-12-03

### Changed
- Pinned to Salt **3006.31** / **3008.6**. No state module changed since
  3006.28 / 3008.3, so completion, hover and checks stay as they were; the
  preview's `path_join` filter now drops leading `..` from every part after
  the first, as Salt's does since these releases (CVE-2026-47799):
  `'a/./b' | path_join('../c')` gives `a/b/c`, not `a/c`.
  [#80](https://github.com/naqoyqatsi83/salt-syntax/issues/80)

## [0.15.0] - 2026-10-03

### Added
- Preview **profiles**: the Salt Preview panel's answers belong to a
  named profile -- e.g. one per kind of minion -- shared by every file
  you preview, instead of being kept per file. Switch, add (empty or a
  copy), rename and delete profiles, or clear all answers, from a bar at
  the top of the panel or the command palette. Profiles are kept per
  workspace folder across restarts (windows with no folder open share
  one set, kept in step); existing answers move into the active one.
  [#73](https://github.com/naqoyqatsi83/salt-syntax/issues/73)
- The preview honours Salt's per-file `#jinja2: {"trim_blocks": true, ...}`
  header (new in 3006.28 / 3008.3) on a template's first line or below a
  `#!jinja|yaml` shebang: its Jinja options apply, the line leaves the
  output, a malformed one is a warning.
  [#78](https://github.com/naqoyqatsi83/salt-syntax/issues/78)
- The Salt release that added a state function or argument, from Salt's
  docs (`versionadded`), in its hover. One that not every release of your
  Salt line has also gets the release next to its completion item
  (`file.append · Salt 3006.28+`) and a faint hint where it's used, since
  older minions fail the state on it (setting `saltSyntax.versionHints`).
  Where the docs don't say, or give the other line's number for a
  backport, the release comes from Salt's release history.
  [#79](https://github.com/naqoyqatsi83/salt-syntax/issues/79)

### Changed
- Checked against Salt's newest releases, 3006.28 and 3008.3 (both
  2026-09-30), and pinned to them: in 3006, `file.append`, `file.prepend`
  and `file.comment` take the new `encoding` / `encoding_errors`
  arguments (completion offers them; the argument check no longer flags
  them). Nothing else in the state modules changed.
  [#76](https://github.com/naqoyqatsi83/salt-syntax/issues/76)

### Fixed
- The preview reads YAML the way Salt does -- panel answers, `import_yaml`
  / `load_yaml` data: an integer with leading zeros isn't octal
  (`mode: 0755` is 755, which file states make `'0755'`, not 493), dates
  stay strings, merge keys and duplicate keys behave as in Salt.
  [#74](https://github.com/naqoyqatsi83/salt-syntax/issues/74)
- The preview knows the Jinja extras Salt adds: the `list` test
  (`{% if data is list %}` failed with "No test named 'list'"), and the
  `odict` and `show_full_context` globals.
  [#75](https://github.com/naqoyqatsi83/salt-syntax/issues/75)
- In 3006 mode the preview's `grains.filter_by` / `pillar.filter_by`
  match a key exactly before as a glob, as Salt 3006.28 does: a key like
  `GP104GL [Quadro P4000]` now matches itself instead of falling through
  to `default`. 3008.3 doesn't do this, so 3008 mode is unchanged.
  [#77](https://github.com/naqoyqatsi83/salt-syntax/issues/77)

## [0.14.0] - 2026-09-30

### Added
- The preview shows the file's variables after the rendered output (a
  second YAML document): what `{% from %}` would import -- for a
  `map.jinja`, the resulting map for the grains you answer. Setting
  `saltSyntax.preview.showVariables`.
  [#65](https://github.com/naqoyqatsi83/salt-syntax/issues/65)

### Fixed
- The preview now computes `pillar.filter_by` the way it already did
  `grains.filter_by`: the panel asks for the pillar key it branches on
  (e.g. `region`) and picks the matching entry, instead of asking for the
  whole call's result under "Salt function calls".
  [#66](https://github.com/naqoyqatsi83/salt-syntax/issues/66)
- The preview's merge helpers now behave like Salt's: `defaults.merge`
  and `slsutil.update` change their target in place (so
  `{% do salt['defaults.merge'](defaults, osfamily) %}` works),
  `filter_by` matches keys as patterns and updates the matched entry
  with `merge=`, and merging a non-dict fails as it does in Salt.
  [#67](https://github.com/naqoyqatsi83/salt-syntax/issues/67)
- The preview's lookups now behave like Salt's: `config.get` finds a key
  in grains or pillar too (as a formula's `salt['config.get'](tplroot)`
  relies on), `pillar.get(..., merge=True)` merges over its default, and
  `pillar.get('a:b')` on the `pillar` dict returns the default -- as in
  Salt, where it's a plain dict -- with a warning to use
  `salt['pillar.get']`. `env` is no longer provided (Salt doesn't), and
  `tpldir` is `.` at the root of the file roots.
  [#68](https://github.com/naqoyqatsi83/salt-syntax/issues/68)
- The preview no longer garbles non-ASCII characters (`é`, emoji, ...)
  on Windows, where Python read the extension's UTF-8 request as cp1252.
  [#69](https://github.com/naqoyqatsi83/salt-syntax/issues/69)
- The preview's line map works for files with CRLF line endings (common
  on Windows); before, scroll sync, problems on the formula line and
  click-to-source silently stopped working for them.
  [#70](https://github.com/naqoyqatsi83/salt-syntax/issues/70)
- The preview looks up keys inside lists the way Salt does
  (`pillar.get('users:0:name')`, `grains.get('roles:0')`); they returned
  the default before. The Salt functions the preview computes or answers
  are now tested against Salt's own code, for 3006 and 3008.
  [#72](https://github.com/naqoyqatsi83/salt-syntax/issues/72)

### Changed
- The test suite passes on Windows: the runner finds a Python with
  jinja2 + pyyaml (`$PYTHON`, else `python3` / `python` / `py`), and path,
  CRLF and `npm.cmd` differences no longer fail or skip tests.
  [#71](https://github.com/naqoyqatsi83/salt-syntax/issues/71)

## [0.13.0] - 2026-09-27

### Added
- The preview traces lines into the templates they came from: **Go to
  Source Line** (F12, formerly *Go to Formula Line*) opens the macro
  library or `{% include %}`d file a rendered line really came from, and
  a mouse click in the preview highlights and reveals that source line
  (`saltSyntax.preview.clickToSource`). Text a filter transforms (e.g.
  `tojson`) now leaves only its own lines unmapped, not the whole file.
  [#59](https://github.com/naqoyqatsi83/salt-syntax/issues/59)
- Hover info: a state function's signature for the selected Salt version
  (defaults, required arguments, `**kwargs`) with a link to its section
  of Salt's docs; an argument key's default, or what a requisite / global
  argument is and where it's documented.
  [#61](https://github.com/naqoyqatsi83/salt-syntax/issues/61)
- Argument check: a state argument the function doesn't take is a
  warning where Salt fails the state (`'shel' is an invalid keyword
  argument for 'user.present'`), with a quick fix to the closest real
  one, and a hint for a near-miss on functions that take `**kwargs`
  (`pakgs` → `pkgs`). The preview checks rendered states the same way.
  New setting `saltSyntax.argumentCheck`.
  [#62](https://github.com/naqoyqatsi83/salt-syntax/issues/62)
- Go to Source Line (F12) in the preview lands on the exact character
  that produced the one under the cursor -- a stray space on its space
  in the template -- or selects the whole `{{ }}` that printed it; traced
  on demand, only when it's used.
  [#60](https://github.com/naqoyqatsi83/salt-syntax/issues/60)

- Unknown state functions in the editor (`pkg.instaled:`), with a quick
  fix to the closest real one; your own are known -- the workspace's
  `_states/*.py` automatically, and a dictionary
  (`saltSyntax.knownStateFunctions`) the quick fixes add to, workspace or
  user, and *Manage Known State Functions* removes from. Known custom
  functions are completed, and the preview no longer calls them
  suspicious. New setting `saltSyntax.functionCheck`.
  [#64](https://github.com/naqoyqatsi83/salt-syntax/issues/64)

### Changed
- The README covers everything shipped (preview, hover, checks), and
  `npm run package` runs `vsce` under Node 20, which it needs.
  [#63](https://github.com/naqoyqatsi83/salt-syntax/issues/63)

## [0.12.0] - 2026-09-27

### Added
- Argument completion after `- ` knows the state function it's under:
  its own arguments first (required ones marked, defaults as tab stops),
  then the arguments every state accepts (requisites, `onlyif`, `unless`,
  `names`, ... from Salt's own `state.py`), without the ones the block
  already has.
  [#58](https://github.com/naqoyqatsi83/salt-syntax/issues/58)

### Fixed
- State completion no longer inserts argument defaults that break or
  change the YAML: `- minute: *` (`cron.present`), `- contents_delimiter: :`
  (`file.managed (full)`), `- char: #` (read as null), `{stage}_...`
  (a mapping, and a broken snippet), ... are now quoted, in both Salt
  versions. `task.absent`/`task.present`'s `location` default is now one
  backslash, as in Salt.
  [#55](https://github.com/naqoyqatsi83/salt-syntax/issues/55)
- Enter at the end of a line no longer outdents: after `- name: x` the
  next line continues the argument list, and after `pkg.installed:` it
  goes under it.
  [#56](https://github.com/naqoyqatsi83/salt-syntax/issues/56)
- Argument completion right after `-` inserts the space a list item
  needs (`- user: `, not `-user: `).
  [#57](https://github.com/naqoyqatsi83/salt-syntax/issues/57)

### Changed
- Docs brought up to date: the preview's design notes describe what
  shipped (including the line map), the README's Development section
  covers the preview, tests and CI, and the settings table lists
  `saltSyntax.enforceIndentSize`.
  [#53](https://github.com/naqoyqatsi83/salt-syntax/issues/53)
- Tests for state completion, the Salt version switch and the
  editor-settings toggles, which had none; the README no longer claims
  `archive.extracted` has no `(full)` variant.
  [#54](https://github.com/naqoyqatsi83/salt-syntax/issues/54)

## [0.11.0] - 2026-09-27

### Added
- The "inside the tag" Jinja indentation style (`{%-   if %}`, tags at
  column 0, as in template-formula's TOFS macros) alongside today's
  "outside" one: `saltSyntax.jinjaIndentStyle` picks how Enter, completion,
  block snippets and fixes write it; `saltSyntax.jinjaIndentCheckStyle`
  which one the indentation check accepts (`either` one per file, the
  default; `outside`; `inside`; or `mixed`). `{# #}` comment lines now follow the nesting
  too.
  [#52](https://github.com/naqoyqatsi83/salt-syntax/issues/52)

## [0.10.0] - 2026-09-26

### Added
- **Rendered preview**: `Ctrl+K V` (or the editor-title button) shows the
  YAML a formula renders to, beside it and live, rendered with real Jinja2
  (via `python3` + `jinja2` + `pyyaml`) and Salt's Jinja environment
  emulated -- `map.jinja`, `import_yaml`, `salt://` imports processed for
  real. A **Salt Preview** panel lists every external input the render
  needs (grains, pillar, `salt[...]` results, undefined variables),
  prefilled with the code's defaults; answers are remembered per file.
  Nothing Salt-side is executed. New settings `saltSyntax.preview.pythonPath`
  and `saltSyntax.preview.fileRoots`.
  [#39](https://github.com/naqoyqatsi83/salt-syntax/issues/39)
- The preview reports problems as warnings on the formula line and the
  rendered line -- squiggles, Problems panel, Error Lens -- staying on the
  right line as edits change the line count.
  [#40](https://github.com/naqoyqatsi83/salt-syntax/issues/40)
- Rendered YAML is checked the way Salt's loader does: every syntax error
  on the line at fault, every duplicate ID, arguments that rendered empty.
  [#41](https://github.com/naqoyqatsi83/salt-syntax/issues/41)
- Jinja renders exactly as in Salt: `StrictUndefined` (an undefined value
  fails the render), the sandbox, `raise()`, `match`/`equalto`, and Salt's
  error wording.
  [#42](https://github.com/naqoyqatsi83/salt-syntax/issues/42)
- Salt's state-compiler checks run on the rendered output with the
  selected `saltSyntax.saltVersion`'s rules and messages (3006 / 3008),
  verified against Salt's own code.
  [#43](https://github.com/naqoyqatsi83/salt-syntax/issues/43)
- Unknown `module.function`, missing required arguments and `include:`
  targets that don't exist are flagged.
  [#44](https://github.com/naqoyqatsi83/salt-syntax/issues/44)
- All of Salt's Jinja filters are supported (92 in 3008, 90 in 3006),
  verified against Salt's own implementations; environment-dependent ones
  (`dns_check`, `http_query`, `random_*`, ...) become panel inputs.
  [#45](https://github.com/naqoyqatsi83/salt-syntax/issues/45)
- Requisite and `extend:` targets that no state in the file or its
  includes defines are flagged as suspicious.
  [#46](https://github.com/naqoyqatsi83/salt-syntax/issues/46)
- The formula and its preview scroll together, each following the other
  to the matching line -- loops, conditionals and includes stay lined up.
  The lock button on the preview's title bar (or the new
  `saltSyntax.preview.scrollSync` setting) turns it off and on.
  [#48](https://github.com/naqoyqatsi83/salt-syntax/issues/48)
- Problems found in the rendered output (duplicate IDs, invalid YAML,
  compiler checks, ...) also show on the formula line that produced them,
  linked to the preview line.
  [#49](https://github.com/naqoyqatsi83/salt-syntax/issues/49)
- **Go to Formula Line** (F12 or right-click in the preview) jumps from a
  rendered line to the formula line that produced it.
  [#50](https://github.com/naqoyqatsi83/salt-syntax/issues/50)
- `examples/salt_filters_3008.sls` / `salt_filters_3006.sls`: every Salt
  Jinja filter with an example and its expected output, for testing the
  preview by hand (not packaged).
  [#51](https://github.com/naqoyqatsi83/salt-syntax/issues/51)

### Changed
- The TextMate grammar now has regression tests (`test/grammar.test.js`,
  run in CI), tokenizing with VS Code's own engine.
  [#47](https://github.com/naqoyqatsi83/salt-syntax/issues/47)

## [0.9.2] - 2026-09-26

### Added
- Typing `{{` now auto-closes to `{{ | }}` -- a space before the cursor as
  well as after -- for the usual `{{ variable }}` style, in the same undo
  step as the typing. Only `{{`: `{%` is so often typed as `{%-`
  (whitespace control) that a pre-inserted space would break it.
  `saltSyntax.padJinjaExpressions` turns it off.
  [#37](https://github.com/naqoyqatsi83/salt-syntax/issues/37)

### Changed
- The extension's test harnesses now live in the repo (`test/`, run with
  `node test/run.js`) instead of a temp directory outside git, and CI runs
  them before packaging a release.
  [#38](https://github.com/naqoyqatsi83/salt-syntax/issues/38)

### Fixed
- Enter in front of a line's text gave the pushed-down line VS Code's
  generic auto-indent -- the last non-blank line's indentation -- e.g. 2
  spaces for a `{% endfor %}` or a `{{ sls }}.id:` state ID right after a
  state's body. A Jinja tag now lands at its nesting depth (level with its
  block for `elif`/`else`/`end...`, two spaces deeper than the innermost
  open block otherwise, honouring `saltSyntax.jinjaEnterIndent`); any
  other line keeps the indentation it had.
  [#36](https://github.com/naqoyqatsi83/salt-syntax/issues/36)

## [0.9.1] - 2026-09-26

### Added
- Completion for Salt's own Jinja serializer tags -- `import_yaml`,
  `import_json`, `import_text`, `load_yaml`, `load_json`, `load_text` --
  which previously offered nothing while every vanilla Jinja tag did.
  ([#29](https://github.com/naqoyqatsi83/salt-syntax/issues/29))
- `saltSyntax.enforceIndentSize` setting, actively enforcing 2-space YAML
  indentation in `.sls`/`.jinja` files the same robust way this extension
  already enforced line endings and trailing newlines.
- `test.*` completions (`nop`, `succeed_with_changes`, `fail_without_changes`,
  ...): "basic" now inserts the true bare form real-world SLS always uses
  for these deliberately side-effect-free states -- no `- name:`, no colon
  at all -- and "full" is now offered for every `test.*` function and
  explicitly includes `name`.
  ([#31](https://github.com/naqoyqatsi83/salt-syntax/issues/31))
- Completion for `do`/`break`/`continue` -- optional Jinja2 extensions
  (`jinja2.ext.do`, `jinja2.ext.loopcontrols`) that Salt's own Jinja
  environment always enables, so they're valid in real `.sls`/`.jinja`
  files despite not being core Jinja2 syntax.
  ([#32](https://github.com/naqoyqatsi83/salt-syntax/issues/32))

### Fixed
- A YAML comment containing a colon (e.g. `  # Detect something bla:`) got
  misread as a key line instead of a comment -- `yaml-comment` couldn't
  start matching as early (column 0) as `plain-key-line`/`dash-key-line`
  could for an indented comment, so they won that position race whenever
  the comment's text happened to contain a colon.
  ([#34](https://github.com/naqoyqatsi83/salt-syntax/issues/34))
- `plain-key-line` (a bare top-level `key: value` line, as opposed to a
  `- key: value` state-arg line) never scoped its value at all -- an
  off-by-one in which capture group was the value meant no quote/boolean/
  numeric/Jinja highlighting on that line, found while investigating #34.
  ([#35](https://github.com/naqoyqatsi83/salt-syntax/issues/35))
- A colon inside a YAML block scalar (`|`/`>`, e.g. a multi-line `cmd.run`
  shell command containing a quoted string) got misread as a new YAML key,
  since the grammar re-parsed every line independently with no concept of
  block scalars at all. Added `block-scalar-dash`/`block-scalar-plain`
  grammar rules that keep a block scalar's content as inert text (Jinja
  tags inside it still highlight).
  ([#33](https://github.com/naqoyqatsi83/salt-syntax/issues/33))
- `.sls`/`.jinja` files could open with 4-space indentation instead of 2:
  the `configurationDefaults` declaration alone wasn't reliably winning
  over other editor.tabSize settings, so it's now actively re-asserted
  the same way this extension already handles line endings and trailing
  newlines (see `saltSyntax.enforceIndentSize` above).
  ([#30](https://github.com/naqoyqatsi83/salt-syntax/issues/30))

## [0.9.0] - 2026-09-24

### Added
- **Salt Jinja** language for Salt's other Jinja files, with `.jinja`
  (`map.jinja`, macro libraries, ...) associated by default: same
  grammar, highlighting, `Ctrl+/` toggle, block highlight, Jinja
  indentation check, Enter indentation, non-ASCII check and Jinja
  completion as `.sls`, without the state-only completions
  (`module.function`, requisites). Editor defaults and `saltSyntax.*`
  toggles apply to it too.
  [#26](https://github.com/naqoyqatsi83/salt-syntax/issues/26)
- `.yaml`/`.yml` files with a line starting with a Jinja `{% %}`/`{# #}`
  tag (e.g. a formula's `defaults.yaml` / `osfamilymap.yaml`) switch to
  Salt Jinja when opened. YAML quoting `{{ }}` inside values (Ansible,
  Helm, GitHub Actions) and files another extension claimed are left
  alone; switching a file back to YAML sticks for the session.
  `saltSyntax.detectJinjaInYaml` turns it off.
  [#27](https://github.com/naqoyqatsi83/salt-syntax/issues/27)

### Fixed
- A `: ` inside a Jinja tag no longer makes the line highlight as a YAML
  `key: value` — e.g. `{% set state = {'all_ok': true} %}` had
  `{% set state = {'all_ok'` colored as a key and `true} %}` as a value.
  Keys can still contain whole Jinja tags (`{{ sls }}.{{ item }}:`), but
  the colon ending one must be outside every tag.
  [#28](https://github.com/naqoyqatsi83/salt-syntax/issues/28)

## [0.8.0] - 2026-09-24

### Added
- Jinja indentation check, on by default (`saltSyntax.jinjaIndentCheck`
  to turn it off): warns when a line-leading `{% %}` tag's indentation
  contradicts its nesting — every tag inside a block two spaces deeper
  than the block's opening tag, and a block's `elif`/`else`/`end...` tags
  level with it — with quick fixes to re-indent one tag or every flagged
  tag in the file. Jinja completion follows the same rule: a block,
  statement or keyword it inserts at the start of a line also moves that
  line to the right nesting depth.
  [#24](https://github.com/naqoyqatsi83/salt-syntax/issues/24)
- Enter at the end of a line starting with a Jinja `{% %}` tag puts the
  cursor where the next tag belongs — two spaces deeper than the innermost
  open block — instead of VS Code's generic auto-indent (which for `.sls`
  even dedented a level). `saltSyntax.jinjaEnterIndent` = `column0` always
  goes to column 0 instead; Enter after YAML lines is unaffected. Turns on
  `editor.formatOnType` for `.sls` files.
  [#25](https://github.com/naqoyqatsi83/salt-syntax/issues/25)

## [0.7.1] - 2026-09-23

### Added
- Extension icon (`images/icon.png`, SVG source in `images/icon.svg`) and
  a matching `galleryBanner` for the Marketplace / Open VSX listing.
  [#21](https://github.com/naqoyqatsi83/salt-syntax/issues/21)

### Fixed
- The packaged `.vsix` no longer includes `AGENTS.md` or `examples/`
  (contributor notes and a grammar development sample, not anything the
  extension uses at runtime), nor the icon's SVG source.
  [#22](https://github.com/naqoyqatsi83/salt-syntax/issues/22)

## [0.7.0] - 2026-09-23

### Added
- Cursor on a Jinja block tag highlights every tag of that same block —
  `if`/`elif`/`else`/`endif`, `for`/`else`/`endfor`, `macro`, `call`,
  `set` blocks, `raw`, and the rest — pairing nested blocks correctly and
  skipping tags Jinja itself ignores (inside `{# #}`, toggled-off
  `{#% %#}`, or `{% raw %}`). Same-word highlighting still works
  everywhere else.
  [#20](https://github.com/naqoyqatsi83/salt-syntax/issues/20)

### Fixed
- `Ctrl+/` on a multi-line selection now also neutralizes every Jinja
  `{% ... %}` tag in it (`{#% ... %#}`), not just prefixes each line with
  `# ` — Jinja renders before YAML parses, so a line-commented
  `{% if %}`/`{% else %}`/`{% endif %}` was still live and changed what
  the "commented-out" block rendered. Uncommenting restores both.
  [#19](https://github.com/naqoyqatsi83/salt-syntax/issues/19)

## [0.6.0] - 2026-09-22

### Added
- Non-ASCII check, on by default (`saltSyntax.nonAsciiCheck` to turn it
  off): warns about every non-ASCII character in `.sls` files — smart
  quotes, dashes, non-breaking/zero-width spaces, accented letters — since
  older minions (Python 2 / non-UTF-8 locale) can fail to render a file
  containing one. Quick fixes replace each with an ASCII equivalent, or
  convert the whole file at once (also the new **Salt Syntax: Convert
  Non-ASCII Characters to ASCII** command, and a `source.fixAll` action
  for `editor.codeActionsOnSave`).
  [#16](https://github.com/naqoyqatsi83/salt-syntax/issues/16)

### Fixed
- RC tags (`vX.Y.Z-rc.N`) now publish as a GitHub pre-release instead of
  a full release that GitHub marks as **Latest** over the actual latest
  stable version.
  [#17](https://github.com/naqoyqatsi83/salt-syntax/issues/17)

## [0.5.0] - 2026-09-20

### Added
- `saltSyntax.saltVersion` setting (`3008` default / `3006`) and a
  matching `Salt Syntax: Set Salt Version` command, letting state module
  completions target Salt's 3006.x LTS line instead of 3008.x. 3006.x
  still ships many state modules (mostly third-party cloud/provider
  integrations — `boto_*`, `libcloud_*`, `zabbix_*`, `pagerduty_*`, and
  others) that 3008.x dropped when their dependencies were split out into
  separate salt-extensions packages, so switching to `3006` unlocks
  completions for those states (353 modules vs. 128 under `3008`).
  [#14](https://github.com/naqoyqatsi83/salt-syntax/issues/14)

### Changed
- CI (`.github/workflows/build.yml`) now runs only on a `v*` tag push (or
  manual `workflow_dispatch`), not on every `develop`/`main` push. The
  release flow pushes the same already-tested commit to `develop`, then
  `main`, then the tag — three identical runs for one release.
  [#13](https://github.com/naqoyqatsi83/salt-syntax/issues/13)

### Fixed
- `.vscodeignore` now excludes `.claude/**`, which was being packaged
  into the `.vsix` by accident.
  [#18](https://github.com/naqoyqatsi83/salt-syntax/issues/18)

## [0.4.0] - 2026-09-20

### Added
- `Ctrl+/`/`Cmd+/` on a single line containing a Jinja tag comments out
  just that tag using Jinja's own comment syntax (`{% x %}` <->
  `{#% x %#}`, `{{ x }}` <-> `{#{ x }#}` — a single `#` inserted just
  inside each delimiter, trivially reversible), instead of the normal
  line-comment behavior. Multiple tags on one line toggle independently.
  Anything else (multi-line selection, no Jinja tag on the line, a
  genuine pre-existing `{#- ... #}` comment) falls through to VS Code's
  normal line-comment command unchanged.
  [#10](https://github.com/naqoyqatsi83/salt-syntax/issues/10)
- `saltSyntax.jinjaWhitespaceControl` setting (default `false`) to opt
  every `{% %}` block this extension generates into leading-trim form
  (`{%- if %}` ... `{%- endif %}`, matching this repo's own example file
  and common Salt-formula convention) instead of the plain `{% %}` it
  generates by default.
  [#11](https://github.com/naqoyqatsi83/salt-syntax/issues/11)

### Fixed
- Module completion with some leading indentation and nothing valid to
  nest under (accidental/leftover indentation, common after editing)
  produced a nested function stub with no `{{ sls }}` id line instead of
  a full block — the only check was `indent.length === 0`. Now checks
  whether the line directly above is actually a valid unindented state
  declaration; if not, it's still treated as a fresh top-level block and
  the stray indentation is reset to column 0.
  `saltSyntax.smartTopLevelDetection` (default `true`) can turn this back
  off for strict indentation-only detection.
  [#12](https://github.com/naqoyqatsi83/salt-syntax/issues/12)

## [0.3.3] - 2026-09-19

### Added
- `.sls`-specific editor defaults: render whitespace (spaces as `·`, tabs
  as `→`), insert/trim a single final newline on save, and enforce LF line
  endings. [#1](https://github.com/naqoyqatsi83/salt-syntax/issues/1)
- `saltSyntax.prependSlsToStateId` setting (default `true`) to control
  whether the full-block completion prepends `{{ sls }}.` to the generated
  state ID, for people who don't use that convention. Read live, no reload
  needed. [#7](https://github.com/naqoyqatsi83/salt-syntax/issues/7)
- `saltSyntax.showWhitespace` / `saltSyntax.enforceLfLineEndings` /
  `saltSyntax.enforceFinalNewline` settings (all default `true`) as a
  dedicated, discoverable wrapper around the existing
  `editor.renderWhitespace`/`files.eol`/`files.insertFinalNewline`+
  `trimFinalNewlines` `.sls` defaults. Disabling one actively writes an
  explicit `"[sls]"` override restoring VS Code's own built-in default
  (since a `configurationDefault` can only be overridden by an explicit
  value, not cleared); re-enabling removes that override again, falling
  back to this extension's defaults as normal. Synced on activation and
  immediately on change — no reload needed.
  [#9](https://github.com/naqoyqatsi83/salt-syntax/issues/9)
- Every `module.function` completion with real arguments beyond `name` now
  also offers a `(full)` variant alongside the existing basic one, with
  every parameter the function actually accepts (real names and real
  default values, parsed straight from its Salt v3008.2 source signature —
  e.g. `file.managed (full)` has all 49). Functions with nothing beyond
  `name` don't get a redundant `(full)` entry.
  [#4](https://github.com/naqoyqatsi83/salt-syntax/issues/4)

### Changed
- `module.function` completion now covers all 128 state modules that exist
  in Salt v3008.2 (the latest stable release), with function names
  extracted directly from `salt/states/*.py` at that release tag (a
  function only counts if it's a top-level `def` taking `name` as its
  first parameter — Salt's real convention for state functions — which
  also filters out internal hook functions like `mod_watch`/`mod_beacon`
  that are never written by hand in an SLS file) instead of a ~23-module
  hand-guessed list. [#2](https://github.com/naqoyqatsi83/salt-syntax/issues/2)

### Fixed
- `pip`/`virtualenv` module completion used the wrong public names (the
  underlying files are `pip_state.py`/`virtualenv_mod.py` — Salt exposes
  them as `pip`/`virtualenv` via `__virtualname__`, which the old
  hand-written list got right by luck but couldn't verify).
  `supervisord`, which isn't part of current core Salt, is no longer
  suggested. [#2](https://github.com/naqoyqatsi83/salt-syntax/issues/2)
- The #2 extraction was pulled from `master` (unreleased) rather than a
  stable release, which meant suggesting 3 modules (`dnfmodule`,
  `postgres_default_privileges`, `python`) and 2 `pkg` functions
  (`trusted`, `untrusted`) that don't exist in any released Salt yet.
  Re-pinned to `v3008.2`.
  [#3](https://github.com/naqoyqatsi83/salt-syntax/issues/3)
- The `(full)` completion variant ended with the same trailing blank
  `- ` arg line the basic variant uses to invite adding more args — except
  `(full)` already lists every real argument, so there's nothing left to
  add. [#5](https://github.com/naqoyqatsi83/salt-syntax/issues/5)
- Basic completion could omit arguments Salt genuinely requires — it only
  ever showed a small curated set, or just `name` for anything not
  curated, with no guarantee of covering what's actually mandatory (e.g.
  `acl.absent` needs `acl_type` too, but had no curated entry). Every
  parameter with no default at all in the real v3008.2 signature is now
  merged into basic automatically, even with no curated entry. Also
  dropped basic's own trailing blank `- ` line (see #5 above) now that
  it's no longer needed to invite adding a still-missing required arg.
  [#6](https://github.com/naqoyqatsi83/salt-syntax/issues/6)
- README's basic-completion example still showed the trailing blank `- `
  line removed in #6, and its wording hadn't caught up with the mandatory-
  args guarantee added in the same change. The project file tree in both
  README and AGENTS.md was missing `AGENTS.md`, `CHANGELOG.md`, `LICENSE`,
  and `.github/workflows/build.yml`. `package.json`'s `package` script also
  used a bare `vsce package`, which fails without a global install —
  inconsistent with what CI and the docs actually run.
  [#8](https://github.com/naqoyqatsi83/salt-syntax/issues/8)

## [0.3.2] - 2026-09-19

Initial release.

### Added
- Self-contained TextMate grammar for `.sls` files (YAML + embedded
  Jinja2). Doesn't extend VS Code's built-in YAML grammar — a Jinja tag
  leading a YAML key (`{{ sls }}.state_id:`, the common Salt pattern)
  breaks that grammar's indentation-tracking `begin`/`while` state machine,
  producing stray `invalid.illegal` tokens. Matches each line's whole
  shape (state id / module key / argument key / list item) explicitly
  instead.
- Jinja scope names shared with the Jinja/Django/Twig TextMate lineage, so
  themes with existing templating support (a common convention) render
  Salt Syntax's output with their intended palette.
- Completion: module name + `.` at the start of a line inserts a full
  `{{ sls }}.<state_id>: / module.function: / - args...` block with tab
  stops on the id and every argument that needs a real value; the same
  under an existing state id inserts just the function stub. Several
  module/function combos have their typical arguments prefilled.
- Completion: bare Jinja keywords outside a tag (`if`, `for`, `set`, ...)
  offer the shapes that keyword can take (e.g. `if`/`if-else`/
  `if-elif-else`) as a full `{% %}` block; inside an open tag, suggests
  keywords/filters/Salt globals reactively rather than on every keystroke.
- Snippets for common boilerplate (file header, `tplroot`/`map.jinja`
  import, full state blocks for common module/function pairs).
- `editor.quickSuggestions` tuned for `.sls` files so completion works
  inside plain scalar values too, without changing how they're colored.
