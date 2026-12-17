# Commander.js — help, parsing, and misc detail

Detail for `svg-design/node_modules/commander/Readme.md`. Open for help customisation, parsing modes, exit/output overrides, TypeScript, and executable-subcommand debugging.

## Automated help

Auto-generated from what Commander knows; default `-h, --help`. A `help` command is added by default when there are subcommands (`shell help` = `shell --help`; `shell help spawn` = `shell spawn --help`). Long descriptions wrap to available width; a description containing a line-break followed by whitespace is assumed pre-formatted and not wrapped.

Custom text: `program.addHelpText('after', '\nExample call:\n  $ custom-help --help')`. Positions in display order: `beforeAll` (global banner/header), `before`, `after`, `afterAll` (global footer/epilog); `beforeAll`/`afterAll` apply to the command and all subcommands. Second parameter is a string or a function returning a string, passed context `{ error: boolean (help shown due to usage error), command }`.

After errors: default is a short error only. `program.showHelpAfterError()` shows full help; `program.showHelpAfterError('(add --help for additional information)')` shows that message. Spelling suggestions are on by default (`error: unknown option '--hepl' (Did you mean --help?)`); disable with `program.showSuggestionAfterError(false)`.

From code: `.help()` displays help and exits (`{ error: true }` → stderr + error status); `.outputHelp()` displays without exiting (same option); `.helpInformation()` returns the built-in help as a string.

Name/usage/description: `.name('pizza')` or `new Command('pm')`; program falls back to script name from `.parse()` arguments, but that varies by launch method, so set explicitly. Name also locates stand-alone executables. Subcommands get names from `.command()`; for `.addCommand()` set via `.name()`/constructor. `.usage('[global options] command')` customises the first help line (`Usage: my-command [global options] command`). `.description(...)` is the help text; optional shorter `.summary(...)` is used in the parent's subcommand list.

`.helpOption('-e, --HELP', 'read more information')` changes help flags/description; pass `false` to disable. `.addHelpCommand()` / `.addHelpCommand(false)` toggles the implicit help command; `.addHelpCommand('assist [command]', 'show assistance')` customises it.

Help formatting: `.configureHelp({...})` data properties `helpWidth` (wrap width, useful in tests), `sortSubcommands`, `sortOptions`, `showGlobalOptions` (parent global options section). Any `Help` class method (`lib/help.js`) can be overridden — visible-list and term/description formatting methods; see `.formatHelp()`. Or subclass via `.createHelp()`. Example: `configureHelp({ sortSubcommands: true, subcommandTerm: (cmd) => cmd.name() })`.

Custom event listeners: `program.on('option:verbose', function () { process.env.VERBOSE = this.opts().verbose; })`.

## Parsing

`.parse()` / `.parseAsync()`: first argument is the string array; omit to use `process.argv`. Second parameter `from`: `'node'` (default; argv[0] app, argv[1] script, user params after), `'electron'` (argv[1] varies with packaging), `'user'` (all user arguments). E.g. `program.parse(['-f','filename'], { from: 'user' })`; bare `program.parse()` auto-detects electron.

Configuration:
- `.enablePositionalOptions()`: program options only before subcommands, so the same flag can mean something else in a subcommand (`program -b sub` vs `program sub -b`). Default: recognised before and after subcommands.
- `.passThroughOptions()`: options only before command-arguments; the rest passes through to another program without `--` (`program --port=80 arg` vs `program arg --port=80`). In a subcommand this requires positional options on the program.
- `.allowUnknownOption()`: unknown option treated as ordinary command-argument, keep looking for options (mix known/unknown). Default: error.
- `.allowExcessArguments(false)`: error on more command-arguments than expected. Default: no error.

Legacy: pre-Commander 7 stored option values as command properties (clash risk with `Command` properties). `.storeOptionsAsProperties()` reverts for unmodified legacy code; handler then receives command-and-options with e.g. `.debug` and `.name()`.

TypeScript: optional `@commander-js/extra-typings` (github.com/commander-js/extra-typings) infers strong typing for `.opts()` and `.action()` parameters (`import { Command } from '@commander-js/extra-typings'`). With ts-node and `.ts` stand-alone subcommands, call through node: `node -r ts-node/register pm.ts`.

`createCommand()`: exported factory instead of `new` (`const program = createCommand()`). Also a Command method creating a new command (not subcommand); used internally by `.command()`, overridable to customise subcommands (`examples/custom-command-class.js`).

Node options (`--harmony`): shebang `#! /usr/bin/env node --harmony` in subcommand scripts (not Windows), or `node --harmony examples/pm publish` — preserved when spawning the subcommand.

Debugging executable subcommands (separate child process): node inspector port increments by 1 for the spawned subcommand; VSCode needs `"autoAttachChildProcesses": true` in launch.json.

npm run-script: npm parses options itself; use `--` to pass through: `npm run-script <command> [-- <args>]`.

## Errors, exit, output

`program.error('Password must be longer than four characters')`; optional `{ exitCode: 2, code: 'my.custom.error' }` (exitCode for `process.exit`, code for `CommanderError`).

By default Commander calls `process.exit` on errors and after help/version. `program.exitOverride()` overrides (default override throws `CommanderError` with `exitCode`, `code`, `message`); optional callback receives the error. Display of errors/help/version happens before the override; async executable-subcommand completion carries on instead of throwing.

`program.configureOutput({ writeOut, writeErr, outputError })` customises stdout/stderr writing and error display, e.g. colouring errors: `outputError: (str, write) => write('\x1b[31m' + str + '\x1b[0m')`. Example: `examples/configure-output.js`.

## Support and further docs

Current Commander is fully supported on LTS Node.js and requires at least v16; use an older Commander for older Node. Community support: https://github.com/tj/commander.js/issues. Enterprise support via Tidelift: https://tidelift.com/subscription/pkg/npm-commander. Further upstream docs (not in this installed package): `docs/terminology.md`, `docs/deprecated.md`, `docs/options-in-depth.md` (options taking varying arguments), `docs/parsing-and-hooks.md`; Chinese readme `Readme_zh-CN.md`.
