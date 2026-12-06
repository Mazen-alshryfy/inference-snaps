(models-cli)=

# Command line interface (CLI)

This document provides a complete reference for the command line interface (CLI).
It describes all available commands, options, arguments, and expected behavior.
The CLI interface is the same across all inference snaps.

## Overview

The CLI is the main entry point to interact with the inference snap, manage engines, configure settings, and run interactive sessions.
The syntax used is:

```shell
<inference-snap> [COMMAND] [OPTIONS] [ARGS]
```

## Global options

To show usage information about any of the commands, set the `--help` or `-h` flag.
Set `--verbose` or `-v` to enable verbose logging.

For example:

```{terminal}
qwen3-5 --help

qwen3-5 runs an engine that is optimized for your host machine,
providing a local service endpoint.

Use this command to configure the active engine, or switch to an alternative engine.

Usage:
  qwen3-5 [command]

Basic Commands:
  status       Show the status
  chat         Start the chat CLI
  webui        Launch web UI

Configuration Commands:
  get          Print configurations
  set          Set configurations
  unset        Unset configurations

Management Commands:
  engines      List available engines
  engine       Print information about an engine
  use-engine   Select an engine
  models       List available models
  model        Print information about a model
  use-model    Select a model

Additional Commands:
  machine      Print information about the host machine
  prune-cache  Remove cached data
  version      Show version information
  help         Help about any command

Flags:
  -h, --help      help for qwen3-5
  -v, --verbose   Enable verbose logging

Use "qwen3-5 [command] --help" for more information about a command.

Use "snap logs|start|stop|restart qwen3-5" for service management.
```

`chat` and `webui` appear only in inference snaps that enable those features.

## Basic commands

These provide the core functionality for everyday use such as checking tool status, chatting from the terminal, or opening the web interface.

### `status`

Displays information about the server and runtime environment.

```shell
<inference-snap> status [flags]
```

Details shown:

* Service status and active endpoints
* Currently selected engine

Supported flags:

* `--format`: output format (`yaml` default, or `json`)
* `--wait-for-components`: wait for engine components to be installed before reporting status

<!-- * Availability of better engines, e.g., after attaching new hardware or installing drivers.
* Missing drivers for available hardware
* Resource usage by engines, including cached data -->

### `chat`

Launch the command-line chat application.
This command is available when chat is enabled for the snap.

```shell
<inference-snap> chat
```

### `webui`

Open the snap's built-in web user interface in the default browser.
This command is available when the web UI is enabled for the snap.

```shell
<inference-snap> webui
```

## Configuration commands

Change configuration options, including reading, setting, and resetting persistent parameters.

### `get`

Retrieve configuration values.

```shell
<inference-snap> get [<key>]
```

If no key is given, all configurations are listed in tabular form.

### `set`

Set one or more configuration values.

```shell
<inference-snap> set <key=value>... [flags]
```

The `set` command overrides configuration values.
Unknown keys are rejected.

Supported flags:

* `--assume-yes`: assume yes for all prompts
* `--no-restart`: do not restart the snap after setting the configuration

### `unset`

Reset a user configuration key to its package or engine default, or remove it when no default exists.

```shell
<inference-snap> unset <key> [flags]
```

Supported flags:

* `--assume-yes`: assume yes for all prompts
* `--no-restart`: do not restart the snap after unsetting the configuration

## Management commands

Manage available engines and models by listing, inspecting, and selecting them for use.

### `engines`

List available engines with details including name, description, vendor, and compatibility.

```shell
<inference-snap> engines [flags]
```

The currently active engine is signified with an asterisk (*).

The default output format is `table`.
For JSON serialization, set `--format=json`.

### `engine`

Print information about the active engine, or a specified engine.

```shell
<inference-snap> engine [<engine>] [flags]
```

The default output format is `yaml`.
For JSON serialization, set `--format=json`.

The command's output includes information such as:

* Supported devices
* Default configurations
* Host compatibility

### `use-engine`

To switch to a specific engine:

```shell
<inference-snap> use-engine <engine> [flags]
```

To automatically select the best match, considering the hardware and compute capabilities of the host machine:

```shell
<inference-snap> use-engine --auto [flags]
```

Switching engines will trigger the download of engine resources (as snap components).
A confirmation prompt will appear before downloading unless `--assume-yes` is passed.

Supported flags:

* `--auto`: automatically select a compatible engine
* `--fix`: fix issues with the currently active engine
* `--fallback`: fallback engine to use when hardware information is unavailable (requires `--auto` or `--fix`)
* `--components`: consider pre-installed components (requires `--auto`)
* `--assume-yes`: assume yes for all prompts
* `--no-restart`: do not restart the snap after changing the engine

```{tip}
The `use-engine --auto` command is usually called during the inference snap installation.
This command can also be used to revert to the original engine after manual changes,
or to select the best engine match after driver updates, or new hardware installation.
```

### `models`

List models supported by the active engine.

```shell
<inference-snap> models [flags]
```

Supported flags:

* `--all`: list all models, including those not supported by the active engine
* `--format`: output format (`table` default, or `json`)

### `model`

Print information about the active model, or a specified model.

```shell
<inference-snap> model [<model>] [flags]
```

The default output format is `yaml`.
For JSON serialization, set `--format=json`.

### `use-model`

Select a model supported by the active engine.

```shell
<inference-snap> use-model [<model>] [flags]
```

Supported flags:

* `--assume-yes`: assume yes for all prompts
* `--no-restart`: do not restart the snap after changing the model

## Additional commands

### `machine`

Print information about the host machine, including hardware and compute resources.

```shell
<inference-snap> machine [flags]
```

The default output format is `yaml`.
For JSON serialization, set `--format=json`.

### `prune-cache`

Remove cached resources of the snap or an engine.

To remove all cached data of the snap, including data of all inactive engines:

```shell
<inference-snap> prune-cache
```

To remove cached data of a specific engine:

```shell
<inference-snap> prune-cache --engine=<engine>
```

A confirmation prompt will appear before removing components.
To skip it, for example in scripts, add `--assume-yes`.

The cache pruning typically involves removal of unused components, configurations, and temporary files.
Keep in mind that removal of components does not immediately free up disk space.
The components are marked for deletion and will be removed by the snap system at a later time.

### `version`

Show snap and CLI version information.

```shell
<inference-snap> version [flags]
```

The default output format is `yaml`.
For JSON serialization, set `--format=json`.
