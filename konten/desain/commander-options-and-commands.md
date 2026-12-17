# Commander.js — options and commands detail

Detail for `svg-design/node_modules/commander/Readme.md`. Open when writing or debugging a Commander CLI beyond the basics. `examples/...` and `docs/...` paths are in the upstream repo (github.com/tj/commander.js), not this installed package.

## Quick-start example

```js
// split.js — global program
const { program } = require('commander');
program.option('--first').option('-s, --separator <char>');
program.parse();
const options = program.opts();
const limit = options.first ? 1 : undefined;
console.log(program.args[0].split(options.separator, limit));
// $ node split.js -s / --fits a/b/c  -> error: unknown option '--fits' (Did you mean --first?)
// $ node split.js -s / --first a/b/c -> [ 'a' ]
```

## Options

`.option()` defines and documents. Short flag + long name separated by comma, space, or `|`. Read via `.opts()`; also passed to action handler. Multi-word `--template-engine` camel-cases to `opts().templateEngine`. Forms: `serve -p 80`, `-p80`, `--port 80`, `--port=80`. `--` ends options; rest used uninterpreted. Options are non-positional by default (before/after other arguments). Also: `.optsWithGlobals()` (merged local+global), `.getOptionValue()`/`.setOptionValue()`, `.getOptionValueSource()`/`.setOptionValueWithSource()`.

Boolean and value (`--expect <value>`): both `undefined` unless specified. Missing value errors: `error: option '-p, --pizza-type <type>' argument missing`. Combined short booleans may end with one value option: `-d -s -p cheese` = `-dsp cheese`. Required-value options are greedy: `--id -xyz` reads `-xyz` as the value. `program.parse(argv)` leaves unconsumed args in `program.args`; parameter optional, defaults to `process.argv`.

Default: `.option('-c, --cheese <type>', 'add cheese', 'blue')`.

Negatable: `--no-sauce` alone sets `sauce` true by default, false when used; `--sauce` is then unknown. Defining `--foo` first, then `--no-foo`, does not change the default. With a value option plus its negation (`--cheese <flavour>` default `'mozzarella'` + `--no-cheese`), value is `false` when negated.

Boolean|value: `--cheese [type]` → `undefined` absent, `true` bare, value if given. Optional-value options are not greedy and ignore dash arguments: `--id -5` is boolean; use `--id=-5`. Ambiguous cases: `docs/options-in-depth.md`.

Required: `.requiredOption('-c, --cheese <type>', 'pizza must have cheese')` — must have a value after parsing (command line, default, or env); otherwise `error: required option ... not specified`. Same format as `.option()`.

Variadic: append `...` to placeholder: `.option('-n, --number <numbers...>')`, `.option('-l, --letter [letters...]')`. Value is an array; extra arguments read until first dash argument; `--` stops option processing entirely; a value in the same argument (`--letter=A`, `-n80`) reads no further values (following operand stays in `program.args`). Bare optional variadic (`--letter` before another option) is `true`.

Version: `program.version('0.0.1')` adds `-V, --version`, prints and exits. Custom: `program.version('0.0.1', '-v, --vers', 'output the current version')`.

Explicit `Option` via `.addOption()` (examples: options-extra/env/conflicts/implies):

```js
program
  .addOption(new Option('-s, --secret').hideHelp())
  .addOption(new Option('-t, --timeout <delay>', 'timeout in seconds').default(60, 'one minute'))
  .addOption(new Option('-d, --drink <size>', 'drink size').choices(['small','medium','large']))
  .addOption(new Option('-p, --port <number>', 'port number').env('PORT'))
  .addOption(new Option('--donate [amount]', 'optional donation').preset('20').argParser(parseFloat))
  .addOption(new Option('--disable-server', 'disables the server').conflicts('port'))
  .addOption(new Option('--free-drink', 'small drink included free').implies({ drink: 'small' }));
// invalid choice / conflict produce errors naming allowed choices / conflicting option.
// PORT=80 extra --donate --free-drink -> { timeout: 60, donate: 20, port: '80', freeDrink: true, drink: 'small' }
```

`.makeOptionMandatory()` on Option = `.requiredOption()`.

Custom processing: `.option(flags, desc, fn, default?)`; `fn(value, previous)` returns new value (coerce, accumulate, custom). Throw `commander.InvalidArgumentError('Not a number.')` for bad input. Patterns: `parseFloat`; custom parseInt with radix + NaN check; verbosity `increaseVerbosity(dummy, previous) => previous + 1` with default 0 (`-v -v -v` → 3); collect `previous.concat([value])` default `[]`; comma list `value.split(',')`.

## Commands

`.command()` / `.addCommand()`; action handler or stand-alone executable; subcommands may nest (`examples/nestedCommands.js`). Name may carry arguments, or use `.argument()`; `<required>`, `[optional]`, last may be `variadic...`.

```js
program.command('clone <source> [destination]')          // action handler; returns new command
  .description('clone a repository').action((source, destination) => {});
program.command('start <service>', 'start named service') // description 2nd param = executable; returns this
  .command('stop [service]', 'stop named service');
program.addCommand(build.makeBuildCommand());            // pre-configured; returns this
```

Config: `{ hidden: true }` removes from help; `{ isDefault: true }` runs when no subcommand given. `.alias()` adds alternative names. `.command()` copies inherited settings from parent at creation only (later parent changes not inherited); `.addCommand()` does not — use `.copyInheritedSettings()` when wanted.

Command-arguments: `.argument('<username>', 'user to login').argument('[password]', 'password', 'no password given')` (default for optional). Only the last argument may be variadic (`<dirs...>`), passed as array. `.arguments('<username> <password>')` adds several without descriptions. Explicit `Argument`: `new commander.Argument('<drink-size>', '...').choices([...])`, `.default(60, 'one minute')` via `.addArgument()`. Custom processing like options: `.argument('<first>', 'integer', myParseInt).argument('[second]', 'integer', myParseInt, 1000)`; processed values go to handler and `.processedArgs`. For executable subcommands, argument syntax in `.command()` is the only method.

Action handler: one parameter per declared argument, then parsed options, then the command object: `.action((name, options, command) => ...)`. Or skip parameters and use `this` (the running command) in a `function` expression, not an arrow: `this.args[0]`, `this.opts().port`. Async handler ⇒ `await program.parseAsync(process.argv)`. Options/arguments validated on use; unknown options / missing arguments error. `.allowUnknownOption()` suppresses unknown-option checks; excess arguments are allowed by default, `.allowExcessArguments(false)` makes them an error.

Stand-alone executables: `.command()` with a description means Commander searches the entry script's directory for `command-subcommand` (e.g. `pm-install`), trying common extensions like `.js`. Custom name/path: `{ executableFile: 'myUpdateSubCommand' }`; custom search dir: `.executableDir()`. Options for an executable are handled in the executable, not declared at top level. Globally installed executables need proper modes (755). Example: `examples/pm` (`install [name]`, `search [query]`, `update`, `list` isDefault).

Life cycle hooks: `.hook('preAction', (thisCommand, actionCommand) => ...)`; events `preAction`/`postAction` (before/after handler for this command and nested subcommands; params `(thisCommand, actionCommand)`) and `preSubcommand` (before parsing direct subcommand; `(thisCommand, subcommand)`). Multiple hooks per event; async hook ⇒ `.parseAsync`. Overview: `docs/parsing-and-hooks.md`.
