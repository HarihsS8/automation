# automation

A simple automation engine for running tasks from a configuration file.

## Included files

- `automation.py`: main automation engine and CLI runner
- `automation_config.json`: sample task configuration

## Features

- config-driven task execution
- cleanup tasks for directories and files
- report generation tasks
- support for specific task execution and dry run

## Usage

Run all tasks:

```bash
python automation.py
```

Run one task by name:

```bash
python automation.py --task cleanup_temp
```

List configured tasks:

```bash
python automation.py --list
```

Dry run without executing tasks:

```bash
python automation.py --dry-run
```

Enable verbose logging:

```bash
python automation.py --verbose
```

## Configuration

The file `automation_config.json` defines tasks using this structure:

```json
{
  "tasks": [
    {
      "name": "cleanup_temp",
      "type": "cleanup",
      "target": "./tmp"
    },
    {
      "name": "generate_report",
      "type": "report",
      "output": "./reports/daily-report.txt"
    }
  ]
}
```

## Extending

Add more task handlers in `AutomationEngine.task_handlers` and extend `automation_config.json` with new task definitions.
