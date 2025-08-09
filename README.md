# Uniliner ️

A cli tool that translates natural language into a executable Bash one-liner using the power of LLM.

## Features

  - **Natural Language to Command**: Simply describe what you want to do, and get a ready-to-run command.
  - **Interactive REPL**: An interactive loop to refine your command before execution.
  - **Auto-Fix**: If a command fails, Uniliner can automatically attempt to generate a fix based on the error output.
  - **Customizable**: Configure the model, provider, keybindings, and more via a simple `config.toml` file.

## Prerequisites
  - `requests` library
  - If you are using Python < 3.11, `tomli`

## Installation
1.  Clone this repository
2.  Copy or place a symbolic link to `uniliner` at any location included in PATH.
3.  (Optional) Set an alias for `uniliner="rlwrap uniliner"`

## Configuration
First, copy `default-config.toml` in this repository to `~/.config/uniliner/config.toml`.

You **must** edit this file to add your API key:
1.  Get a free API key from [OpenRouter.ai](https://openrouter.ai/keys).
2.  Open the `config.toml` file and paste your key into the `key` field.

<!-- end list -->
* For detailed settings, please refer to default-config.toml.


## Usage

### Interactive Mode

Run the script without any arguments to start the interactive session.

**Tip**: For a better experience with command history (using arrow keys) and line editing, it's highly recommended to use `rlwrap`. Most package managers have it.

```bash
# Example of running with rlwrap
rlwrap uniliner
```

### Direct Execution from Command Line

You can also pass your prompt directly as an argument. Uniliner will generate the command and print it.

```bash
uniliner find all markdown files in my home directory and count them
```

### Default Keybindings (in Interactive Mode)

  - **`[Your Prompt] + Enter`**: Generates a new one-liner.
  - **`[Empty Line] + Enter`**: Executes the last generated command. You will be prompted for confirmation before running.
  - **`e + Enter`**: Shows a detailed explanation of the last generated command.


## License

You can use this work under the terms of either:
  - **[CC0-1.0 Universal](https://www.google.com/search?q=LICENSE-CC0)**
  - **[The Unlicense](https://www.google.com/search?q=LICENSE-UNLICENSE)**
