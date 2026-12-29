# Coderboi

Coderboi is an AI coding agent. You give it a task in plain language. It reads, writes and runs files in the `calculator/` folder to do the task.

## What it does

Coderboi sends your prompt to Gemini with four tools. Gemini chooses which tools to call:

- `get_files_info` lists the files and folders in a directory.
- `get_file_content` reads a file.
- `write_file` writes a file, or overwrites it.
- `run_python_file` runs a Python file, with optional arguments.

## How it works

1. Coderboi sends your prompt, the tool definitions and a system prompt to the `gemini-2.5-flash` model.
2. When Gemini asks for a tool, Coderboi runs it and sends the result back to Gemini.
3. The loop ends when Gemini answers without asking for a tool. After 20 rounds without an answer, Coderboi stops and exits with an error.

The tools work only inside `calculator/`, the sample project in this repository. A path outside that folder returns an error to Gemini. This includes an absolute path and a path that uses `..`.

`run_python_file` runs the file with the `python` command and stops it after 30 seconds.

## Setup

1. Install [uv](https://docs.astral.sh/uv/).
2. In the repository folder, run `uv sync`. This installs the dependencies in `pyproject.toml` for Python 3.13, the version in `.python-version`.
3. Create a file named `.env` in the repository folder. Add this line, and replace `your-key` with a Gemini API key from Google AI Studio:

	```
	GEMINI_API_KEY=your-key
	```

Git ignores `.env`. Do not commit it.

## Run Coderboi

Run this command in the repository folder. Put your prompt in double quotes:

```
uv run main.py "List the files in the project"
```

Add `--verbose` to print each tool call, its arguments and the token counts:

```
uv run main.py "Run the calculator tests" --verbose
```

Without `GEMINI_API_KEY`, Coderboi stops with `RuntimeError: add API key to project .env file from Google AI studio`.

The `test_*.py` files run each tool and print the results. They do not check the results. `test_write_file.py` overwrites `calculator/lorem.txt` and `calculator/pkg/morelorem.txt`.

## Disclaimer

Coderboi is for demonstration only. Do not use it in production or in critical systems. It may contain vulnerabilities. Do not use it with sensitive data. The prompts and the file contents the tools read go to the Gemini API. Use it at your own risk.
