# NemoVCS Session Notes

Purpose: keep short durable context for moving work between PCs and Codex
sessions. Update this file before pushing changes.

## Current Focus

- Source-tree testing, performance hardening, and metadata cleanup for NemoVCS
  0.3.0 after milestone 3.
- Nemo Action installer removal: current context menus are provided by the
  nemo-python extension; legacy action cleanup remains in install/uninstall.
- Current performance focus: keep Nemo extension callbacks from triggering
  repeated synchronous status work during directory enumeration and keep DBus
  failures visible instead of silently masking unexpected problems.
- Current statusd lifecycle focus: refresh cached worktree identity after
  external branch changes and remove vanished worktrees together with their
  filesystem monitors.
- Current diff focus: make Meld launches independent of stale source-tree
  wrappers and show all tracked Git changes since `HEAD`.
- Current responsiveness focus: keep `StatusChanged` handling on Nemo's main
  thread cheap regardless of how long Nemo has been open or how many
  repositories it has visited.

## Last Known State

- `main` was updated to `origin/main` at milestone 3.
- Per-user Nemo extension install was refreshed with
  `./scripts/install-nemo-extension.sh`.
- Nemo and `nemovcs statusd` were restarted after the update.
- Tests passed with:
  `PYTHONPATH=src python3 -m unittest discover -s tests`
  (488 tests) and `python3 -m compileall -q src tests scripts`.
- The default worktree cache limit is now `32`, including the settings-dialog
  fallback. Existing persisted settings are not migrated automatically; the
  live user setting was changed from `16` to `32` during installation.
- Async status scans now use a bounded four-worker pool instead of starting one
  thread per worktree. Completion still returns to the GLib main loop before
  daemon state changes or DBus signals are emitted.
- Fixed a Nemo/statusd feedback loop exposed by opening a directory containing
  more Git worktrees than the daemon cache limit. `StatusChanged` handling now
  fetches completed records into the plugin cache before invalidating Nemo
  items, so the repaint does not issue another round of `QueryStatus` calls.
- Live verification used the 15-worktree `chibios-git` directory. With the
  recorded `max_worktrees=32` setting, every worktree reached a final status,
  a five-second DBus sample stayed idle, and Nemo/statusd CPU returned to normal
  startup-idle levels.
- Opening large directories is more responsive after changing statusd `Seen()`
  handling so fresh, already-scanned worktrees are not rescanned for every
  visible file.
- Statusd now has a persisted `scan_ttl_seconds` setting, defaulting to 15
  seconds, so missed filesystem monitor invalidations become bounded staleness
  instead of permanent staleness.
- Live DBus validation with `scan_ttl_seconds=1` confirmed a nested tracked file
  edit remains cached immediately after save and reports `modified` after TTL
  expiry. The user's previous live settings were restored afterward:
  `max_worktrees=16`, `debounce_seconds=0.75`, `scan_ttl_seconds=15`.
- Status scans now run off the DBus/GLib main loop in the live daemon. Initial
  DBus status for an unscanned worktree can return `loading`; completion is
  applied back on the GLib main loop and emits `StatusChanged`.
- Live DBus validation confirmed initial async scan behavior (`loading` then
  `ok`) and TTL-triggered async behavior (`ok` cached immediately after TTL
  request, then `modified` after the worker completed). Live settings were
  restored to `max_worktrees=16`, `debounce_seconds=0.75`,
  `scan_ttl_seconds=15`.
- Metadata/docs were refreshed after the status daemon hardening: `pyproject`
  now describes Git and SVN integration and alpha status, README documents
  cache TTL/async scan behavior, and `AGENTS.md` no longer describes SVN or the
  daemon as future work.
- After moving around SVN repositories, Nemo became unresponsive while a live
  `svn status --xml` process was visible. The likely cause was not the async
  scan worker itself, but repeated synchronous SVN worktree identification:
  `Seen()` and `GetStatus()` still called `identify_worktree()` for every child
  path, which runs `svn info --show-item wc-root` for SVN paths.
- Statusd now reuses cached worktree identities for child paths already under a
  known cached root, while still forcing a fresh probe when a nested `.git` or
  `.svn` marker is present. `SvnBackend.run()` also converts command timeouts
  into failed results instead of raising `TimeoutExpired`.
- First-visit hang investigation with Nemo launched under GDB showed Nemo's
  main thread blocked in a synchronous DBus call from nemo-python during
  `extension_info_start`, while `nemovcs statusd` was busy. The live GDB log
  also showed heavy child process churn during the freeze.
- Statusd now ignores duplicate `Seen()` scan requests while a worktree scan is
  already in flight or already scheduled. This prevents visible item
  enumeration from turning the initial async scan into a rescan/invalidate/query
  loop. Live testing after reinstall showed Nemo and `statusd` settling at 0%
  CPU, and the user confirmed the immediate hang was gone.
- Status lookup protocol was hardened after the hang fix. Nemo now uses one
  DBus `QueryStatus(paths)` call instead of separate `Seen()` and `GetStatus()`
  calls; the old methods remain for compatibility/debugging. DBus client calls
  use a hidden persisted `dbus_timeout_seconds` setting in
  `~/.config/nemovcs/settings.json` (currently `1` second, not exposed in the
  settings UI yet). A live `status-cache --dbus` probe against the restarted
  daemon returned the repo status successfully, and Nemo/statusd settled at 0%
  CPU afterward.
- Unexpected status/protocol failures now surface as a dedicated "problems"
  visual state. Internally this remains `status="error"`; visually it maps to
  the new `nemovcs-problems` emblem. Non-worktree "not versioned" errors remain
  quiet. The client validates daemon status records and synthesizes a problem
  record only when local marker detection indicates a real Git/SVN worktree.
- Completed scans now copy a refreshed worktree identity back into the cache,
  so an external Git branch switch updates the branch shown in the repository
  context bar after monitor or TTL invalidation.
- A stale scan that finds its worktree missing, or resolving to a different
  worktree identity, now evicts the old cache entry through the normal eviction
  hook. This also stops its filesystem monitors and prevents polling a removed
  worktree from becoming a CPU-intensive loop. Backend scan failures for a
  still-valid worktree remain cached as errors instead of being evicted.
- Internal `nemovcs` child commands now run through the current Python
  interpreter and module environment. This fixes SVN Meld actions when a stale
  external `nemovcs` launcher points at a moved source checkout, including
  diffs launched from the top-level menu and the Status, Commit, and Stage
  dialogs.
- Git `Diff...` now compares the working copy to `HEAD`, so staged-only,
  unstaged, and mixed changes are all shown as uncommitted changes. Verified
  against the staged-only `os/xhal/xhal.mk` in the `chibios-vfs-dev` worktree.
- Fixed a slow degradation of Nemo responsiveness (1-2 second click delays
  after a while in a directory with many repositories, e.g. the 17-worktree
  `chibios-git`). Cause: `StatusClientCache.invalidate` and
  `affected_visible_paths` compared every cached record against every changed
  path with `Path.resolve()` on both sides, inside the synchronous
  `StatusChanged` handler on Nemo's main thread, and the client record cache
  had no size bound so it grew with every path ever visited. Measured with
  real `chibios-git` paths: 3000 records x 50 changed paths took 14.4 s per
  signal (1000 x 50 took 4.8 s). Fix: `PathOverlapIndex` precomputes the
  changed paths and their ancestors as sets so each record is an O(depth)
  string lookup; the same case now takes 11 ms. The record cache is an LRU
  bounded by `DEFAULT_MAX_RECORDS` (4096). Semantics are unchanged: match by
  path overlap for pathful signals, by worktree id for pathless ones, with
  no false positives on name-prefix siblings (`dir` vs `dir2`). Unit-tested;
  needs a Nemo restart (`nemo --quit`) and a live recheck on `chibios-git`.

## Recent Changes To Keep In Mind

- `Delete...` is available for Git and SVN file/directory selections, supports
  multiple paths, confirms with a destructive-action dialog, and streams the
  VCS operation through the logger. It uses non-forced `git rm -r` or
  `svn delete`, and working-copy roots are rejected.
- `Rename...` is available for single Git/SVN selections.
- `Settings...` opens a GTK settings panel for status daemon status/cache
  inspection and settings.
- Status daemon settings are stored under `~/.config/nemovcs/settings.json`.
- Unversioned Git/SVN leaf files should show the unversioned emblem.
- SVN parent folders should not become dirty only because they contain
  unversioned descendants.
- `scripts/install-actions.sh`, `scripts/install-layout.py`, and
  `tests/test_install_layout.py` were removed as obsolete.
- `scripts/install-nemo-extension.py` now prunes legacy NemoVCS action files,
  the old `nemovcs-icons` action directory, and Nemo action layout entries.
- `SvnBackend.run()` now reports a failed result when the `svn` executable is
  missing instead of raising `FileNotFoundError`; this keeps Git-only menu
  detection working on systems without Subversion installed.
- `git.run_git()` now mirrors that behavior for missing `git`, so SVN-only
  menu detection is not broken by Git absence.
- Ignored Git files are now distinguished from clean tracked files internally.
  Example: `chibios_tools/tools/chibiscope/chibiscope` is ignored by
  `tools/chibiscope/.gitignore`, so it should not receive the clean/green
  emblem; the parent directory remains unversioned when it has no tracked
  descendants.
- Experimental `Nemo.LocationWidgetProvider` support adds a compact repository
  context bar above the current directory listing with backend, active
  branch/head, aggregate status, and repository root name.
- The repository context bar now supports a compact/expanded toggle and uses a
  thin bottom separator to keep it visually distinct from Nemo's file list
  headers.
- Repository context bar top line is unified for collapsed and expanded modes.
  Git shows icon, backend, remote/source, and branch/head in parentheses. SVN
  shows icon, backend, and remote/source without a head suffix because the
  branch path is usually encoded in the URL. `git.remote_url()` uses the current
  branch upstream remote URL when available, otherwise `origin`, otherwise None
  so the view falls back to the worktree path after scanning. SVN scans now
  populate `remote_url` from `svn info --show-item url`. While a first async
  scan is still `loading` and no remote is known yet, the top line shows
  `loading source...` instead of briefly showing the local worktree as if it
  were the final source.
- The context bar now updates the active GTK widget when statusd emits
  `StatusChanged`; it tracks location widget handles, recomputes the spec, and
  updates source text, tooltip, and detail rows. It also has a bounded loading
  retry that bypasses the client cache to cover the race where the initial scan
  signal arrives before the widget handle is registered. Expand/collapse no
  longer rewrites source text, preventing stale creation-time `loading` specs
  from overwriting a refreshed remote URL. Live testing showed the bar now
  refreshes without changing directories.
- Expanded context bar detail values are single-line, selectable, ellipsized at
  the end, and carry the full value in their tooltip so long URLs and paths do
  not stretch the Nemo window.
- Future context bar action refinement: allow selected/pinnable context-menu
  actions to appear as icon-only buttons on the right side of the compact bar,
  before the expand button. Keep the first-line repository summary short and
  left-aligned. Selection-dependent actions should remain in the context menu
  until Nemo selection tracking is available.
- Status daemon `Seen()` now scans only when a worktree is unscanned, stale, or
  in error. This removes repeated full `git status --porcelain=v2 -z -uall` and
  `git ls-files -z` scans while Nemo enumerates many files in the same
  worktree. The known tradeoff is that freshness now depends more directly on
  filesystem monitor invalidation, explicit refresh, daemon restart, or cache
  eviction.
- TTL-based revalidation extends that rule: `Seen()` also rescans when the
  cached worktree scan age reaches `scan_ttl_seconds`. Setting the value to `0`
  disables age-based rescans.
- The DBus daemon uses a thread-backed scan scheduler. Core tests still use the
  synchronous default unless a scheduler is injected. Async scan results are
  copied back to the cached worktree entry only if that entry is still present
  in the cache.
- The daemon self-terminates when the Nemo file manager exits. `run_foreground`
  watches `NameOwnerChanged` for `org.Nemo`; when that name loses its owner
  (`nemo_name_lost`), it quits. DBus re-activates a fresh daemon (from source)
  on the next status request, so a Nemo restart transparently picks up code
  changes with no manual daemon kill. `nemo-desktop` owns `org.NemoDesktop`,
  not `org.Nemo`, so it does not keep a stale daemon alive. Verified live: a
  `nemo --quit` shuts the daemon down on its own.
- Structured revision log backend (first step toward a proper Log dialog to
  replace the text dump). `LogEntry`/`LogChange`/`BackendLog` live in
  `backends/base.py`; `backends.scan_log(path, limit)` detects the backend/root
  and returns entries. Git parses `git log --name-status` with a control-char
  pretty format (`parse_git_log`, `parse_git_name_status` in `backends/git.py`);
  SVN parses `svn log --xml --verbose` (`parse_svn_log` in `backends/svn.py`).
  Parsers are pure and unit-tested; the Git format was verified live against
  this repo.
- The Log dialog (`ui/log_dialog.py`) is now a revision browser: a revision
  `TreeView` (revision/author/date/summary) over a vertical split, with the
  selected revision's message on the left and its changed paths on the right.
  `cmd_log_dialog` uses it instead of the text `logger`. Double-click a revision
  for a whole-commit Meld diff, or a changed path for a per-file diff (Git only
  for now). "Show more" grows the limit and reloads; real backend paging is a
  follow-up. Row/label/date/diff logic is factored into pure module functions
  and unit-tested; the window itself was smoke-tested live against this repo.
  `update`/`push` still use the text `logger`.
- `SvnBackend.root()` now short-circuits via a filesystem `.svn` ancestor check
  (`has_svn_metadata_ancestor`) before running `svn info`. Backend detection
  runs on Nemo's UI thread during context-menu construction, so this avoids one
  `svn` subprocess per selected path for the common case of Git trees and plain
  folders. Genuine SVN working copies always have a `.svn` root, so detection is
  unchanged for them.
- Removed the dead `git.commit_paths()` helper and its test. Commits route
  through the backend commit path (`GitBackend.commit`/`commit_phases`); the
  helper had no production callers.
- Statusd monitor callbacks suppress scan-induced Git `index*` and SVN
  `wc.db*` metadata events during a scan and briefly after it completes. Those
  events are expected side effects of status probes and should not immediately
  mark the same worktree stale again.
- The Log dialog can filter revision history by the selected paths, so opening
  it on a file or subdirectory shows relevant history instead of always showing
  whole-repository history.
- Git/SVN Log dialog path-filtered history now filters both the listed
  revisions and each revision's changed-file list. Selecting a file shows only
  that file in the changed-files pane; selecting a directory shows affected
  descendants. Rename/copy source paths are considered when matching. Verified
  with unit tests and a live Git sanity check on `src/nemovcs/backends/git.py`;
  user tested from Nemo and approved the behavior.
- The Log dialog changed-files context menu has `Diff with previous...`,
  `Diff with current...`, a separator, and `Save as...`. Git file-level
  `Diff with current...` handles added files with `/dev/null` on the left and
  deleted/missing files by materializing revision content to a temporary file
  and comparing it to `/dev/null`; deletion commits read content from
  `revision~1:path`. `Save as...` exports the selected revision content and
  also uses `revision~1:path` for deleted entries.
- Log dialog context menus now show icons: both diff actions use the NemoVCS
  diff icon, `Save as...` uses the themed `document-save-as-symbolic` icon, and
  the changed-files list shows system file icons in the Path column with a
  generic fallback for missing/deleted paths.
- New icon resources: `emblem-nemovcs-problems.svg` and
  `emblem-nemovcs-problems-small.svg`. Installer/uninstaller and the statusd
  settings cache view know about the new problem emblem.
- Forge detection seam (`src/nemovcs/forge/`): a `Forge` abstraction layered on
  top of the VCS backends for hosting services (GitHub via `gh`, later GitLab
  via `glab`, Gitea/Forgejo via `tea`). Detection is delegated to each adapter
  like `detect_backend`: `detect_forge(remote_url)` asks every forge for a
  `ForgeMatch` (NONE/WEAK/STRONG) and picks the strongest, so self-hosted hosts
  resolve without a central table. `parse_remote_host` (shared) handles https,
  ssh://, and scp-like remotes; `GitHubForge.match_remote` classifies via the
  public host, `gh`'s locally-configured hosts (`hosts.yml`, network-free), or a
  `github.*` heuristic. Verified live: this repo's SSH remote resolves to the
  GitHub forge.
- Non-versioned directories can now create a plain local Git repository via
  "Create Repository..." in the Git NemoVCS clone-target menu (alongside "Git
  Clone..."). It runs `git -C <dir> init -b <branch>` (default `main`) through
  the logger via the new `nemovcs init-dialog` command (`init_phases` builds the
  phase). This is the local-repo precursor to the forthcoming forge "publish"
  action. Not bare -- it creates a normal working repository.
- Emblem refresh across worktree-membership changes: when a directory becomes a
  repository (or otherwise changes worktree), its cached status must refresh
  even though the stale record still names the old/empty worktree id. Two fixes:
  (1) `StatusClientCache.invalidate` and `affected_visible_paths` now match by
  path overlap for pathful signals (worktree id is only the fallback for
  pathless whole-worktree signals); (2) `init-dialog`, on success, nudges the
  daemon via `notify_daemon_seen` (`call_seen`) so it scans the new repo and
  emits `StatusChanged`, which the plugin then maps to the visible item by path.
- Forge menu wiring (`forge_menu_specs`): a Git repo shows either the
  detected-forge submenu (has a remote a forge recognizes) OR, when it has no
  remote, a "Publish to <forge>..." action per available forge -- publish is
  how a local repo adopts a forge, so it can't live behind remote-based forge
  detection. Both are inserted after "Log..." with a separator (only when
  present). git_menu_specs now takes an `extra_specs` list.
- Publish: `nemovcs publish-dialog --forge <id>` opens `ui/publish_dialog.py`
  (repository name defaulting to the directory name + a Private checkbox),
  running `Forge.publish_command(root, name, private)` through the logger. For
  GitHub that is `gh repo create <name> --source <root> --push --private/--public`.
  On success the daemon is nudged (`notify_daemon_seen`) so the remote/context
  bar refreshes and the menu flips from "Publish" to the detected-forge submenu.
- Publish account selection: `gh` can have several accounts logged in (this box
  has `gdisirio` and, per AGENTS.md, potentially `chibios-sheriff`), and
  `gh repo create` uses the globally-active one -- so the publish dialog shows an
  Account combo. `Forge.accounts()` parses `hosts.yml` (`parse_gh_accounts`:
  `users:` children + the host-level `user:` as active); the combo defaults to
  the active account. Picking a different one prepends a
  `Forge.switch_account_command` phase (`gh auth switch`) before the create --
  which changes the active account *globally* (intended and explicit), not a
  per-command trick.
- Forge menu wiring: when a repository has an associated, available forge, a
  submenu labelled and iconed by the forge appears inside the "Git NemoVCS"
  group; with no forge (or no advertised actions) the submenu is absent.
- Forge actions are data-driven. Each adapter advertises its actions via
  `Forge.actions(ForgeContext) -> [ForgeAction]`, where `ForgeContext` carries
  cheap, network-free signals (root, remote, branch, worktree_dirty, selection)
  the plugin gathers once per menu build. A `ForgeAction` is
  `(id, label, kind, icon, enabled, disabled_reason)`; the adapter decides
  visibility (omit) and enabled-state (with a reason) from the context, and the
  plugin renders each to a `MenuActionSpec` (icon, `sensitive`, tooltip).
  `kind` is launch/output/dialog for how the plugin surfaces it (only launch so
  far). Icons are themed name strings owned by the adapter (`Forge.icon`,
  `ForgeAction.icon`); dedicated forge SVGs are a follow-up (GitHub currently
  reuses `nemovcs-git` and the system `web-browser` icon). Actions execute
  through a generic `nemovcs forge <action-id>` command that calls
  `Forge.run(action_id, root)`. GitHub advertises one action so far, `open`
  (`gh browse`). Verified live: detection + actions + run resolve for this repo.

## Known Issues

- Statusd CPU storms with linked Git worktrees (review of 2026-11-30, not yet
  fixed). Seen live: after about 5 hours `nemovcs statusd` sat at 100% of a
  core with 1.1 GB RSS while Nemo was open on `chibios-git` (21 cached
  repositories, 17 of them linked worktrees of `chibios-master`). Measured on
  a fresh daemon:
  - Every worktree monitors the shared `common_gitdir`, its `refs`,
    `refs/heads`, `refs/tags` and `packed-refs` on its own
    (`statusd_monitor.monitor_paths()`), so 17 worktrees put 85 watches on
    the same 5 paths, and `is_vcs_metadata_path()` marks every one of them
    stale on any write there. One `touch` of `chibios-master/.git/FETCH_HEAD`
    gave 17 rescans and 17 `StatusChanged` signals. A storm costs about
    4.6 s of CPU, 4.2 s of it in the `git` child processes, plus Nemo work
    (20 storms cost Nemo 1.3 s). Triggers are any fetch, commit or ref
    update in the repository and any index refresh of the main worktree
    (`git status` in `chibios-master`, IDE Git plugins, shell prompts), since
    the main worktree's `index`, `HEAD`, `FETCH_HEAD` and `ORIG_HEAD` live in
    the common directory.
  - Scans run with `GIT_OPTIONAL_LOCKS=0` and never write refreshed stat
    data back, so a worktree whose index has stale stat information pays the
    full content check on every scan: 5 of the 17 ChibiOS worktrees took
    about 0.7 s per scan, the others about 0.03 s. One normal
    `git status`/`git update-index --refresh` in the worktree fixes it until
    the next mass checkout or build.
  - `finish_scan_entry()` notifies `StatusChanged` even when the rescan result
    is identical, so Nemo invalidates and re-queries every visible item of the
    worktree for nothing.
  - No per-worktree minimum interval between rescans besides the 0.75 s
    debounce, storms can follow each other back to back.
  - `is_unversioned_directory()` runs `startswith()` over every tracked path
    (about 9500 per ChibiOS worktree) for each directory Nemo shows, and over
    all of them for any untracked directory.
  - `StatusDaemonCore.changed_worktrees` gets an entry on every scan
    completion and is never read or cleared (small unbounded growth).
  - The 1.1 GB RSS is not explained: 60 forced storms on a fresh daemon moved
    RSS from 59 MB to 65 MB and then it stayed flat. Something else
    accumulated in the long-running process; reproduce with `tracemalloc` or
    a per-entry size dump before guessing.

- The external branch-switch refresh and vanished-worktree eviction paths have
  unit coverage but still need live validation through the installed daemon,
  especially removal of SVN working copies and linked Git worktrees while Nemo
  is open.
- The status daemon still relies on monitor invalidation plus the scan TTL for
  freshness; the TTL bounds missed filesystem events but does not make updates
  immediate when a monitor event is lost.
- This machine's standalone `~/.local/bin/nemovcs` launcher still references a
  moved source checkout. Nemo actions no longer depend on it, but the
  development CLI install should be refreshed before direct shell use.

## Next Likely Tasks

- Fix the linked-worktree rescan storms described under Known Issues, in this
  order:
  1. One monitor set per `common_gitdir`, dispatching to the cached worktrees
     sharing it, instead of duplicate monitors per worktree.
  2. Filter common-directory events per worktree: a linked worktree ignores
     the main worktree's `index`, `HEAD`, `ORIG_HEAD`, `FETCH_HEAD`,
     `COMMIT_EDITMSG` and `*.lock`, and reacts only to its own branch ref
     (`refs/heads/<branch>`) and `packed-refs`; the main worktree keeps
     reacting to its own files there.
  3. Notify `StatusChanged` only when statuses, tracked paths, head label,
     remote or error actually changed.
  4. A per-worktree minimum rescan interval (a few seconds) on top of the
     debounce.
  5. Precompute the set of tracked directories at scan time so
     `is_unversioned_directory()` is a set lookup.
  6. Drop or bound `StatusDaemonCore.changed_worktrees`.
  7. Decide whether statusd may refresh the index (`git update-index -q
     --refresh`) when a scan is slow; its index write must then be treated as
     a scan echo, also for the main worktree whose index is in the common
     directory.
  Validate live on `chibios-git`: a `touch` of
  `chibios-master/.git/FETCH_HEAD` should rescan only `chibios-master`, and
  `dbus-monitor --session "type='signal',member='StatusChanged'"` plus the
  daemon's `/proc/<pid>/stat` utime+stime+cutime+cstime give the cost.
- Restart Nemo and leave it open on `chibios-git` for a while, then confirm
  clicks stay responsive. If stalls remain, the next suspects in the same
  `on_daemon_status_changed` path are the synchronous `GetStatus` DBus round
  trip for affected items and the location widget refresh, which re-queries
  the daemon with the cache bypassed and re-runs forge detection per signal.
  `NEMOVCS_PLUGIN_LOG=<file>` in Nemo's environment records per-event timing.
- Reinstall/restart Nemo and exercise external branch switches plus removal of
  cached Git and SVN worktrees. Confirm the context bar branch changes, removed
  roots disappear from the settings cache view, and `nemovcs-statusd` settles
  without CPU churn.
- Refresh the standalone development CLI install and manually recheck Meld for
  staged-only, unstaged, mixed Git changes, and SVN files.
- Forge integration next steps: add the remaining common capability verbs
  beyond open-in-browser and publish (list/create/checkout change request, show
  active account) with per-adapter capability advertisement so the submenu only
  shows supported actions, and per-forge labels (PR vs MR). The list/create
  change-request actions want a dialog (reuse the Log dialog TreeView pattern).
  Add the `glab` (GitLab) adapter second to validate the verbs are truly
  forge-neutral. Keep destructive ops (merge/close/delete) out — do those in the
  browser. Consider moving forge detection onto the status record (compute-once
  in the daemon scan) if the per-right-click detection cost becomes noticeable.

- Log dialog follow-ups: implement real backend paging for "Show more"
  (`--skip` for Git, revision-range for SVN) instead of re-fetching a larger
  limit; add per-revision diff/save support for SVN (currently Git-only, others
  show an info message); optionally add status icons to the changed-paths
  column and author/date sorting niceties.

- Continue manual testing from Nemo on real Git and SVN working trees after
  reinstalling the extension and restarting Nemo.
- Decide whether the repository context bar is useful enough to keep, and tune
  its visual density/placement if it feels intrusive.
- Validate the expanded context bar remote URL against live Git worktrees:
  upstream-configured branch, origin-only, and no-remote repositories, plus SVN
  (which should still show the worktree path).
- Future branch switch dialog refinement: differentiate local and remote
  branches. Keep the fast context submenu local-only; make `Others...` show
  local and remote sections/tabs, with remote branches creating or selecting a
  local tracking branch explicitly. The full dialog is also the right place for
  branch management actions such as create-and-switch, rename, and delete.
- Watch for stale status daemon cache behavior after file changes, VCS
  operations, daemon restarts, and missed filesystem monitor events. TTL now
  bounds missed invalidations, and scans run off the GLib main loop so they no
  longer block DBus handlers, monitor callbacks, or the settings UI.
- Watch Nemo behavior around first-time `loading` status. Async scans now emit
  `StatusChanged` after `Seen()`-triggered scans so visible items should be
  invalidated and re-read after completion.
- Continue stress testing repeated enter/leave navigation in versioned
  directories. The first-visit hang fix passed one live check, but more manual
  testing on real Git and SVN trees is still useful.
- Continue watching the context bar live refresh path. Current implementation
  tracks location widget handles and removes them on widget destroy; if Nemo
  creates many transient widgets, consider switching the handle list to weak
  references or adding additional pruning.
- Keep an eye on DBus timeout behavior. The current policy intentionally shows
  the problem emblem for unexpected DBus/protocol failures instead of falling
  back to cached status, because cached fallback could hide real integration
  problems.
- Consider adding a lightweight visible diagnostic for scan reason and duration
  before more performance tuning.
- Review CLI command help text for remaining Git-specific wording where commands
  now route through backend abstractions.
- CLI help text was refreshed so backend-routed commands describe VCS status,
  diff, log, update, and push instead of Git-only behavior. The branch switch
  command remains Git-specific.
- Continue stress testing SVN navigation in Nemo. The `.svn` ancestor
  pre-check removes the `svn info` subprocess from context-menu construction in
  non-SVN trees; watch for remaining synchronous paths, including Git's
  `git rev-parse`-based detection, if menus still feel slow.
- Validate `Rename...` behavior for both Git and SVN files/directories.
- Validate the settings panel against a live DBus-activated status daemon.
