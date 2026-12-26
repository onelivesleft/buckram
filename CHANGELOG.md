# buckram's changes

What's new in each version, newest first. The version is `VERSION`
(semantic versioning), built into buckram: MCP's `serverInfo` gives it.

Note each change under Unreleased as it's made, one line each. Installing
(`tools/install.rain`) makes them the next version's (a patch, or with
`--minor` or `--major` that part), bumping `VERSION` before the release
builds are made, and they're its Perforce changelist's description:
`buckram` and the version, then this list. Installing again before that
changelist is submitted keeps its version, and adds any new notes to it.

## Unreleased

- Built with rain 0.1.0, which each program now names. A path Windows gives with half of a surrogate pair in it stays whole, so such a file can be listed, copied and given to a program. The stub and the core keep no usage record (`record_usage: false`): the core runs afresh for each message, and each run would leave a file in rain's cache. bin/'s programs are rebuilt.
- What saves the working tree before a git command gives GIT_INDEX_FILE to its own two commands alone, rather than setting it in buckram for as long as they run. bin/'s programs aren't rebuilt.
- A parameter named as agents name it, where the name can mean only one of the tool's, is taken as that one rather than refused: `args` as `arguments`, `id` as `ids` (a list of one), `action` as `operation` (files' and processes'), a test's `names` and module_tests' `module` into its `arguments`, an edit's `path` as its `file`; a value of such a name given as text holding a JSON list or number (as a client sends a name its schema hasn't) is taken as that. Ambiguous ones (`folder` on files, `command` on run) are still refused. `git` takes a `timeout` (a rebase waiting on an editor ends there). bin/'s programs are rebuilt.
- Its source (the stub, the core, build.rain and the tools) is written to the style rules rain's compiler now holds code to: STYLE.md's layout, failure tested first, switches, named arguments. No change in what it does; bin/'s programs aren't rebuilt.
- A task's `queue`, a name, makes its runs take turns with the other runs of that queue's tasks, every session's on the machine (a lock file in `output_folder`, let go as the run ends however it ends): for a build that uses the whole machine, where four at once took 12-14 minutes against about 8 in turn. A run that waited says how long.
- The stub answers each message as soon as it can, so a busy machine no longer loses the connection: `ping` and `initialize` itself, `tools/list` from its last answer (kept in the temporary folder with the core's and `buckram.json`'s sizes and times), and the rest on 8 worker threads (on Linux too, now that 'rain's System.run works from any thread there), so a long call (a ten-minute build) holds up no other message. Clients had been dropping buckram when a reconnection's `tools/list` waited on a core starting on a starved machine.
- `run` takes `environment`: an object of names and values set for the program alone, over buckram's own (null removes one), through 'rain's new `System.Run_Options.environment`; the call's log line has them, as it has every argument.
- `tools/calls.rain` reads its command line through 'rain's Arguments module: the same `[paths] [-since:<time>]`, with `-help`, and the nearest option for a misspelt one.

## v0.4.1

- A task's arguments can be `"joined"`: the first joined to its run's last piece (`-test:` given `String` runs `-test:String`).
- git: a commit whose arguments give its message (`--amend --no-edit`, `-C <commit>`, `--fixup=<commit>`, `-F <file>`) needs no `message`.
- A timeout of one second says "1 second", in the result, the log and the task descriptions.

## v0.4.0

- Versions are recorded here from this one on: what came before is in git's log.
- Tasks take a `folder` to run in (a worktree's, say), where the programs they give as paths are that folder's.
- The call log says why a call failed (`"why"`), and `tools/calls.rain` sums it up.
- `files` copy or move onto a running program moves it aside into `old_exes` first.
