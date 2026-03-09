---
name: nonebot-plugin-to-skill
metadata:
  openclaw:
    emoji: 🀄
    requires: { bins: ["git", "python3"] }
description: Convert NoneBot2 plugins into OpenClaw skills. Transforms NoneBot2 command handlers into standalone CLI tools while preserving core logic. Use when: (1) Converting NoneBot2 plugins to OpenClaw, (2) Extracting NoneBot2 commands for agent workflows, (3) Migrating nonebot-plugin-majsoul or other NoneBot2-based bots.
---

# NoneBot2-to-Skill Converter

Convert NoneBot2 plugins into OpenClaw-compatible skills.

## NoneBot2 Detection

A project is identified as NoneBot2 if it contains:
- `requirements.txt` or `pyproject.toml` with `nonebot2` or `nonebot-adapter-*`
- Python files with `from nonebot import` or `import nonebot`
- `on_command`, `on_message`, `on_regex` decorators
- `Matcher` type hints

## Conversion Workflow

### Phase 1: Clone Project

```bash
cd ~/.openclaw/workspace/output
git clone --depth 1 <repo-url> <project-name>
cd <project-name>

```

### Phase 2: Identify Project Structure

A NoneBot2 project is typically a **single plugin**. Identify the project type:

**Project root indicators**:

* `pyproject.toml` - Modern Python project
* `setup.py` / `setup.cfg` - Traditional Python package
* `requirements.txt` - Dependency list

**Find plugin entry point**:

```bash
# Look for package metadata
cat pyproject.toml 2>/dev/null || cat setup.py 2>/dev/null || cat setup.cfg 2>/dev/null

# Find Python files with command handlers
grep -r "on_command\|on_message\|on_regex" --include="*.py" -l

# List main source files
find . -name "*.py" -type f | grep -E "(plugin|command|bot)" | head -10

```

**Typical structure**:

```
project-root/
├── pyproject.toml          # Project metadata
├── requirements.txt        # Dependencies
└── src/
    └── plugin_name/
        ├── __init__.py     # Plugin entry point
        └── commands.py     # Command handlers

```

Or simpler:

```
project-root/
├── pyproject.toml
└── plugin.py               # Single file plugin

```

### Phase 3: Extract Commands

**NoneBot2 Command Patterns**:

Refer to the Event Matcher section in the official NoneBot2 documentation for command extraction: https://nonebot.dev/docs/advanced/matcher

#### Pattern 1: on_command - Command Matcher

```python
from nonebot import on_command
from nonebot.adapters import Message
from nonebot.params import CommandArg

cmd = on_command("cmd_name", aliases={"alias1", "alias2"}, rule=some_rule)

@cmd.handle()
async def handle_cmd(args: Message = CommandArg()):
    text = args.extract_plain_text()
    await cmd.finish(f"Result: {text}")

```

**Conversion**:

```python
import argparse
import asyncio

async def cmd_name(args=None):
    print(f"Result: {args}")

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("args", nargs="?")
    args = parser.parse_args()
    asyncio.run(cmd_name(args.args))

```

**Key points**:

* `aliases` → Document in SKILL.md, use primary command as script name
* `rule` → Remove (CLI has no context for rules like `to_me`)
* `CommandArg()` → `parser.add_argument()`
* `await cmd.finish()` → `print()`

#### Pattern 2: on_regex - Regex Matcher

```python
from nonebot import on_regex

matcher = on_regex(r"pattern (?P<name>\\w+)")

@matcher.handle()
async def handle_match():
    await matcher.finish("Matched!")

```

**Conversion**:

```python
import argparse
import asyncio
import re

async def regex_handler(text: str):
    match = re.search(r"pattern (?P<name>\\w+)", text)
    if match:
        print("Matched!")
    else:
        print("No match")

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("text", help="Text to match against pattern")
    args = parser.parse_args()
    asyncio.run(regex_handler(args.text))

```

**Key points**:

* Regex pattern becomes explicit argument validation
* Named groups → Parsed arguments or kwargs
* No implicit matching - user provides text explicitly

#### Pattern 3: on_message - Message Matcher

```python
from nonebot import on_message
from nonebot.rule import keyword

matcher = on_message(rule=keyword("keyword"))

@matcher.handle()
async def handle_msg():
    await matcher.finish("Reply")

```

**Conversion**:

```python
import argparse
import asyncio

async def message_handler(text: str):
    if "keyword" in text:
        print("Reply")
    else:
        print("Keyword not found")

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("text", help="Input text")
    args = parser.parse_args()
    asyncio.run(message_handler(args.text))

```

**Key points**:

* `rule=keyword()` → Explicit check in function body
* `on_message()` without rules → Remove (too broad for CLI)
* Consider if conversion makes sense (message handlers often don't fit CLI model)

#### Pattern 4: Other Matchers

| Matcher | CLI Conversion |
| --- | --- |
| `on_startswith("prefix")` | Argument validation: `if not args.text.startswith("prefix"): error` |
| `on_endswith("suffix")` | Argument validation: `if not args.text.endswith("suffix"): error` |
| `on_fullmatch("exact")` | `parser.add_argument("text", choices=["exact"])` |
| `on_notice()` / `on_request()` | ⚠️ **Usually skip** - Platform-specific events not applicable to CLI |

#### Pattern 5: Handler Decorators Chain

```python
from ssttkkl_nonebot_utils.interceptor.handle_error import handle_error
from ssttkkl_nonebot_utils.interceptor.with_handling_reaction import with_handling_reaction

@cmd.handle()
@with_handling_reaction()  # Adds "typing" animation
@handle_error(error_handlers)  # Error handling
async def handler():
    ...

```

**Conversion**:

```python
# Remove all decorators
# Error handling → try/except in main function
# "Typing" animation → Not applicable to CLI

async def handler():
    try:
        ...
    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)

```

#### Pattern 6: Got / Receive Multi-step Flow

```python
from nonebot.params import Arg

@cmd.handle()
async def first():
    await cmd.send("Step 1")

@cmd.got("key")
async def second(key: str = Arg()):
    await cmd.finish(f"Got: {key}")

```

**Conversion**:

```python
async def cmd(step1=None):
    if step1 is None:
        step1 = input("Step 1: ")
    print(f"Got: {step1}")

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("step1", nargs="?")
    args = parser.parse_args()
    asyncio.run(cmd(args.step1))

```

**Key points**:

* Multi-step flow → Optional argument + `input()` prompt
* `Arg()` → Function parameter
* Consider if interactive CLI makes sense for the use case

#### Matcher Operations

| Matcher Op | CLI Equivalent |
| --- | --- |
| `await matcher.finish(text)` | `print(text); return` |
| `await matcher.send(text)` | `print(text)` |
| `await matcher.reject(text)` | `print(text); return` (or retry logic) |
| `await matcher.pause(text)` | `print(text); input("Press Enter...")` |
| `await matcher.skip()` | `return` |
| `matcher.set_arg(key, value)` | Store in local variable |
| `matcher.get_arg(key)` | Read from local variable |
| `matcher.stop_propagation()` | N/A (CLI has no propagation) |

**Extract for each command**:

* Command name (from `on_command("name")`)
* Aliases (from `aliases={...}`)
* Handler function name
* Handler signature (arguments)
* Whether it uses `CommandArg`, `RawCommand`, etc.
* Whether it uses `Got` for multi-step

**Example**: ssttkkl/nonebot-plugin-majsoul (Majsoul Bot) command extraction and conversion:

**Project Structure**:

```
nonebot-plugin-majsoul/
├── pyproject.toml
└── src/nonebot_plugin_majsoul/
    ├── __init__.py
    └── paifuya/
        ├── __init__.py
        ├── query_majsoul_info.py      # Majsoul info, 3-player Majsoul info
        ├── query_majsoul_pt_plot.py   # Majsoul PT plot, 3-player Majsoul PT plot
        └── query_majsoul_records.py   # Majsoul recent records, 3-player Majsoul recent records

```

**Original** (`src/nonebot_plugin_majsoul/paifuya/query_majsoul_info.py`):

```python
from nonebot import on_command
from nonebot.internal.adapter import Event
from nonebot_plugin_saa import MessageFactory, Text

# 4-player Majsoul info query command
four_player_majsoul_info_matcher = on_command('majsoul_info', aliases={'majsoul_query'})

async def majsoul_info(event: Event):
    args = event.get_message().extract_plain_text().split()
    cmd, args = args[0], args[1:]
    
    # Parse parameters like room type, time range, match limit, nickname, etc.
    # ... Parameter parsing logic ...
    
    if "nickname" not in kwargs:
        raise BadRequestError("Please enter the Majsoul account")
    
    # Call the handler function and send the result
    await handle_majsoul_info(player_num=PlayerNum.four, **kwargs)

# Use decorators to add error handling and response animations
four_player_majsoul_info = handle_error(error_handlers)(
    with_handling_reaction()(majsoul_info)
)
four_player_majsoul_info_matcher.append_handler(four_player_majsoul_info)

# The 3-player version uses the same make_handler factory function
three_player_majsoul_info_matcher = on_command('majsoul_3p_info', aliases={'majsoul_3p_query'})
three_player_majsoul_info = make_handler(PlayerNum.three)

```

**Extracted**:

* Commands (4-player): `majsoul_info` (aliases: `majsoul_query`)
* Commands (3-player): `majsoul_3p_info` (aliases: `majsoul_3p_query`)
* Pattern: Factory function `make_handler()` creates handlers, supporting `PlayerNum.four` / `PlayerNum.three`
* Args: Manually parsed from event messages (not `CommandArg`), supporting:
* Room type (Gold/Jade/Throne)
* Time range (Last N days/weeks/months/years)
* Match limit (Last N matches)
* Nickname (Required)


* Output: `MessageFactory(Text(msg)).send(reply=True)`

**Converted** (`scripts/majsoul-info.py`):

```python
import argparse
import asyncio
import sys
from datetime import datetime, timedelta
from typing import Optional, AbstractSet

async def majsoul_info(
    nickname: str,
    player_num: str = "four",  # "four" or "three"
    room_rank: Optional[AbstractSet[str]] = None,
    start_time: Optional[datetime] = None,
    end_time: Optional[datetime] = None,
    limit: Optional[int] = None
):
    """Query Majsoul player info"""
    if not nickname:
        print("Please enter the Majsoul account", file=sys.stderr)
        sys.exit(1)
    
    # Call core API (extracted from original code)
    # ...
    
    # Output results (replacing MessageFactory)
    result = f"Nickname: {nickname}\n..."
    print(result)

def main():
    parser = argparse.ArgumentParser(description="Query Majsoul player info")
    parser.add_argument("nickname", help="Majsoul nickname")
    parser.add_argument("--three", action="store_true", help="Query 3-player data (default is 4-player)")
    parser.add_argument("--room", choices=["gold", "jade", "throne"], help="Room type")
    parser.add_argument("--days", type=int, help="Last N days")
    parser.add_argument("--games", type=int, help="Last N matches")
    args = parser.parse_args()
    
    asyncio.run(majsoul_info(
        nickname=args.nickname,
        player_num="three" if args.three else "four",
        room_rank={args.room} if args.room else None,
        days=args.days,
        limit=args.games
    ))

if __name__ == "__main__":
    main()

```

**Key Insights from Real Project**:

1. **Factory Function Pattern**: Uses `make_handler(PlayerNum)` to generate multiple similar command handlers
2. **Manual Parameter Parsing**: Parsed manually via `event.get_message().extract_plain_text().split()` rather than `CommandArg`
3. **Complex Parameters**: Supports optional parameters like room type, time range, match limit, etc.
4. **Message Sending**: Uses `nonebot_plugin_saa`'s `MessageFactory`, converted to CLI's `print()`
5. **Decorator Chain**: `with_handling_reaction` → `handle_error` → handler; can be simplified in CLI

### Phase 4: Determine Skill Type

Determine if the plugin requires continuous background execution:

#### 4.1 Check if a daemon service is needed

**Scan for the following patterns** (requires a daemon service):

```bash
# WebSocket connections
grep -r "websocket\|ws://\|wss://" --include="*.py"

# Scheduled tasks/scheduler
grep -r "scheduler\|cron\|interval\|every\|Timer" --include="*.py"

# Background polling
grep -r "while True\|asyncio.sleep\|polling" --include="*.py"

# Keepalive/long connections
grep -r "keepalive\|heartbeat\|reconnect" --include="*.py"

# Async queues/continuous listening
grep -r "asyncio.Queue\|listen\|subscribe" --include="*.py"

```

**Simple data storage ≠ Requires a daemon service**:

```bash
# These are just data persistence; CLI can read/write directly
grep -r "sqlite3\|json.dump\|yaml\|configparser" --include="*.py"

```

#### 4.2 Classification Decision

| Type | Criteria | Conversion Strategy | Examples |
| --- | --- | --- | --- |
| **Pure CLI** | Immediate request-response, no background activity | CLI-only | Weather query, translation, Majsoul info query |
| **CLI + Data File** | Requires storing config/binding data, but no background logic | CLI + Local storage | Majsoul account binding, user preference settings |
| **CLI + Daemon Service** | Requires WebSocket, scheduled tasks, continuous polling | CLI + Background service | Real-time monitoring, message push, auto check-in |

#### 4.3 Pure CLI + Data File

**Scenario**: Majsoul account binding (stores key-value mapping)

```
skill-name/
├── SKILL.md
├── scripts/
│   ├── bind.py             # Bind account
│   ├── query.py            # Query (using binding data)
│   └── config.py           # View/modify config
└── pyproject.toml

```

**Data Storage** (CLI direct read/write):

```python
# scripts/bind.py
import json
import os

CONFIG_DIR = os.path.expanduser("~/.config/skill-name")
CONFIG_FILE = os.path.join(CONFIG_DIR, "config.json")

def load_config():
    if not os.path.exists(CONFIG_FILE):
        return {}
    with open(CONFIG_FILE) as f:
        return json.load(f)

def save_config(config):
    os.makedirs(CONFIG_DIR, exist_ok=True)
    with open(CONFIG_FILE, "w") as f:
        json.dump(config, f)

def bind(user_id, majsoul_name):
    config = load_config()
    config["bindings"] = config.get("bindings", {})
    config["bindings"][user_id] = majsoul_name
    save_config(config)
    print(f"Bind successful: {user_id} → {majsoul_name}")

```

#### 4.4 CLI + Daemon Service (Rare cases)

**Scenario**: WebSocket connections, scheduled tasks, continuous polling

```
skill-name/
├── SKILL.md
├── scripts/
│   ├── command.py          # CLI entry point (calls service API)
│   └── service.py          # Service control (start/stop/status)
├── src/
│   ├── daemon.py           # Background service implementation
│   └── state.py            # Shared state management
└── pyproject.toml

```

**Daemon Service Design**:

```python
# src/daemon.py
from fastapi import FastAPI
import uvicorn
import asyncio

app = FastAPI()

# Shared state (in-memory)
connected_clients = {}

@app.on_event("startup")
async def startup():
    # Start background tasks
    asyncio.create_task(heartbeat_monitor())
    asyncio.create_task(scheduled_task())

async def heartbeat_monitor():
    while True:
        # Check connection status
        await asyncio.sleep(30)

async def scheduled_task():
    while True:
        # Execute on schedule
        await asyncio.sleep(3600)

@app.post("/command")
async def handle_command(data: dict):
    # Process command
    return {"result": "ok"}

if __name__ == "__main__":
    uvicorn.run(app, host="127.0.0.1", port=8000)

```

**Service Management Script**:

```python
# scripts/service.py
import argparse
import subprocess
import sys
import os
import signal

PID_FILE = os.path.expanduser("~/.config/skill-name/daemon.pid")

def start():
    if os.path.exists(PID_FILE):
        print("Service already running")
        return
    proc = subprocess.Popen(
        [sys.executable, "-m", "src.daemon"],
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL,
        start_new_session=True
    )
    with open(PID_FILE, "w") as f:
        f.write(str(proc.pid))
    print(f"Service started (PID: {proc.pid})")

def stop():
    if not os.path.exists(PID_FILE):
        print("Service not running")
        return
    with open(PID_FILE, "r") as f:
        pid = int(f.read().strip())
    os.kill(pid, signal.SIGTERM)
    os.remove(PID_FILE)
    print("Service stopped")

def status():
    if os.path.exists(PID_FILE):
        with open(PID_FILE, "r") as f:
            pid = f.read().strip()
        print(f"Service running (PID: {pid})")
    else:
        print("Service not running")

def main():
    parser = argparse.ArgumentParser()
    sub = parser.add_subparsers(dest="action")
    sub.add_parser("start")
    sub.add_parser("stop")
    sub.add_parser("status")
    args = parser.parse_args()
    
    if args.action == "start":
        start()
    elif args.action == "stop":
        stop()
    elif args.action == "status":
        status()

```

### Phase 5: Transform Code

#### 5.1 Remove NoneBot2 Boilerplate

**Remove imports**:

```python
# REMOVE these
from nonebot import on_command, on_message, on_regex
from nonebot.adapters import Message, Event
from nonebot.params import CommandArg, RawCommand
from nonebot.matcher import Matcher
from nonebot.rule import to_me, keyword

# KEEP these (if used)
import httpx
import json
import re

```

#### 5.2 Convert Handler Functions

```python
# BEFORE: NoneBot2 handler
from nonebot import on_command
from nonebot.adapters import Message
from nonebot.params import CommandArg

ping = on_command("ping")

@ping.handle()
async def handle_ping(args: Message = CommandArg()):
    msg = args.extract_plain_text()
    if msg:
        await ping.finish(f"Pong! You said: {msg}")
    else:
        await ping.finish("Pong!")

# AFTER: CLI script (keep async)
import argparse
import asyncio

async def ping(message=None):
    """Ping command - echoes back message."""
    if message:
        print(f"Pong! You said: {message}")
    else:
        print("Pong!")

def main():
    parser = argparse.ArgumentParser(description="Ping command")
    parser.add_argument("message", nargs="?", help="Message to echo")
    args = parser.parse_args()
    asyncio.run(ping(args.message))

if __name__ == "__main__":
    main()

```

#### 5.3 Handle Arguments

| NoneBot2 Param | CLI Equivalent |
| --- | --- |
| `CommandArg()` | `parser.add_argument("message", nargs="?")` |
| `RawCommand()` | `parser.add_argument("--raw", action="store_true")` |
| `Event.get_user_id()` | `parser.add_argument("--user")` |
| `Event.get_session_id()` | Remove (not applicable) |

#### 5.4 Replace Output Methods

| NoneBot2 | CLI |
| --- | --- |
| `await matcher.finish("text")` | `print("text")` |
| `await matcher.send("text")` | `print("text")` |
| `await matcher.reject("text")` | `print("text"); return` |
| `await matcher.pause("text")` | `print("text"); input("Press Enter...")` |

#### 5.5 Handle Multi-step Commands (Got)

```python
# BEFORE: Multi-step with Got
from nonebot import on_command
from nonebot.params import Arg

query = on_command("query")

@query.handle()
async def handle_first():
    await query.send("Enter query:")

@query.got("query_text")
async def handle_query(query_text: str = Arg()):
    result = await search(query_text)
    await query.finish(result)

# AFTER: Single async command with prompt
import argparse
import asyncio

async def query(text=None):
    if not text:
        text = input("Enter query: ")
    result = await search(text)  # keep async
    print(result)

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("text", nargs="?", help="Query text")
    args = parser.parse_args()
    asyncio.run(query(args.text))

```

#### 5.6 Keep Async Code

**Preserve async/await** - use `asyncio.run()` wrapper in main:

```python
import asyncio
import argparse

async def handle_command(arg):
    # Original async handler logic
    async with httpx.AsyncClient() as client:
        resp = await client.get(f"[https://api.example.com/](https://api.example.com/){arg}")
        return resp.json()

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("arg", help="Command argument")
    args = parser.parse_args()
    
    # Run async function
    result = asyncio.run(handle_command(args.arg))
    print(result)

if __name__ == "__main__":
    main()

```

**Why keep async?**

* Avoid rewriting httpx/aiohttp client code
* Preserve original async logic
* Standard Python pattern with `asyncio.run()`

### Phase 6: Generate Skill Structure

```
<skill-name>/
├── SKILL.md
├── scripts/
│   ├── __init__.py
│   ├── <cmd1>.py          # One file per command
│   ├── <cmd2>.py
│   └── ...
├── src/                    # Core logic (if complex)
│   ├── __init__.py
│   ├── api.py             # API clients
│   └── utils.py           # Utilities
├── references/
│   └── original-analysis.md
└── pyproject.toml

```

### Phase 7: Generate SKILL.md

```markdown
---
name: <plugin-name>
description: <description from original>. Use when: <use cases>
---

# <Plugin Name>

Converted from NoneBot2 plugin.

Original: <repo-url>

## Commands

### <command-name>

<description>

```bash
python scripts/<command>.py [args]

```

## Setup

```bash
cd ~/.openclaw/workspace/skills/<skill-name>
# Use uv (recommended)
uv sync
# Or the package manager used by the original project
pdm install
# Or
poetry install

```

## Usage

```bash
# Using uv
uv run python scripts/<command>.py [args]

# Or after activating the virtual environment
python scripts/<command>.py [args]

```

## Configuration

<if needed>

```

### Phase 8: Package Manager Setup

**MUST** use a package manager to manage dependencies; direct pip install is not allowed.

#### 8.1 Detect Original Project Package Manager

```bash
# Check the tools used by the original project
ls -la | grep -E "(pyproject.toml|pdm.lock|poetry.lock|uv.lock)"

# View build-system in pyproject.toml
[build-system]
requires = ["pdm-backend"]        # → Uses pdm
requires = ["poetry-core"]       # → Uses poetry
requires = ["hatchling"]         # → Uses uv or hatch
# No build-system or setuptools → Uses uv (preferred)

```

#### 8.2 Package Manager Selection Rules

| Original Project Used | Converted Project Uses | Lock File |
| --- | --- | --- |
| `pdm` | `pdm` | `pdm.lock` |
| `poetry` | `poetry` | `poetry.lock` |
| `uv` / None / `setuptools` | `uv` (Preferred) | `uv.lock` |

#### 8.3 uv Configuration (Preferred)

If the original project has no package manager or used pip/setuptools:

```toml
# pyproject.toml
[project]
name = "<skill-name>"
version = "1.0.0"
description = "Converted from NoneBot2"
requires-python = ">=3.9"
dependencies = [
    "httpx>=0.24.0",
    # Keep original project non-nonebot dependencies
]

[project.scripts]
<cmd1> = "scripts.<cmd1>:main"
<cmd2> = "scripts.<cmd2>:main"

[tool.uv]
dev-dependencies = [
    "pytest>=7.0",
]

```

Initialization:

```bash
cd ~/.openclaw/workspace/skills/<skill-name>
uv init  # If pyproject.toml doesn't exist yet
uv add httpx pydantic  # Add dependencies
uv sync  # Create virtual environment and install

```

#### 8.4 PDM Configuration (If used by original project)

```toml
[project]
name = "<skill-name>"
version = "1.0.0"
description = "Converted from NoneBot2"
requires-python = ">=3.9"
dependencies = [
    "httpx>=0.24.0",
]

[project.scripts]
<cmd1> = "scripts.<cmd1>:main"

[build-system]
requires = ["pdm-backend"]
build-backend = "pdm.backend"

```

Initialization:

```bash
pdm install

```

#### 8.5 Poetry Configuration (If used by original project)

```toml
[tool.poetry]
name = "<skill-name>"
version = "1.0.0"
description = "Converted from NoneBot2"
readme = "README.md"
requires-python = ">=3.9"

[tool.poetry.dependencies]
httpx = "^0.24.0"

[tool.poetry.scripts]
<cmd1> = "scripts.<cmd1>:main"

```

Initialization:

```bash
poetry install

```

### Phase 9: Testing

Test each converted command:

```bash
cd ~/.openclaw/workspace/skills/<skill-name>

# Using uv (recommended)
uv run python scripts/<cmd>.py --help
uv run python scripts/<cmd>.py test-args

# Using pdm
pdm run python scripts/<cmd>.py --help

# Using poetry
poetry run python scripts/<cmd>.py --help

```

Verify:

* No NoneBot2 imports remain
* Output matches expected behavior
* Error handling works

## Conversion Examples

### Example 1: Simple Echo Command

**Original** (`plugins/echo.py`):

```python
from nonebot import on_command
from nonebot.adapters import Message
from nonebot.params import CommandArg

echo = on_command("echo")

@echo.handle()
async def handle_echo(args: Message = CommandArg()):
    text = args.extract_plain_text()
    if text:
        await echo.finish(text)
    else:
        await echo.finish("Please provide text to echo")

```

**Converted** (`scripts/echo.py`):

```python
import argparse
import asyncio
import sys

async def echo(text=None):
    if not text:
        print("Please provide text to echo", file=sys.stderr)
        sys.exit(1)
    print(text)

def main():
    parser = argparse.ArgumentParser(description="Echo command")
    parser.add_argument("text", nargs="?", help="Text to echo")
    args = parser.parse_args()
    asyncio.run(echo(args.text))

if __name__ == "__main__":
    main()

```

### Example 2: API Query Command

**Original**:

```python
from nonebot import on_command
from nonebot.adapters import Message
from nonebot.params import CommandArg
import httpx

weather = on_command("weather", aliases={"weather_query"})

@weather.handle()
async def handle_weather(args: Message = CommandArg()):
    city = args.extract_plain_text()
    async with httpx.AsyncClient() as client:
        resp = await client.get(f"[https://api.weather.com/](https://api.weather.com/){city}")
        data = resp.json()
        await weather.finish(f"{city} weather: {data['temp']}°C")

```

**Converted**:

```python
import argparse
import asyncio
import httpx
import sys

async def weather(city=None):
    if not city:
        print("Please provide city name", file=sys.stderr)
        sys.exit(1)
    
    async with httpx.AsyncClient() as client:
        resp = await client.get(f"[https://api.weather.com/](https://api.weather.com/){city}")
        data = resp.json()
        print(f"{city} weather: {data['temp']}°C")

def main():
    parser = argparse.ArgumentParser(description="Weather query")
    parser.add_argument("city", nargs="?", help="City name")
    args = parser.parse_args()
    asyncio.run(weather(args.city))

if __name__ == "__main__":
    main()

```

### Example 3: Command with Aliases

**Original**:

```python
from nonebot import on_command

info = on_command("info", aliases={"status", "about"})

@info.handle()
async def handle_info():
    await info.finish("Bot is running!")

```

**Converted**:

```python
# scripts/info.py
import argparse
import asyncio

async def info():
    print("Bot is running!")

def main():
    parser = argparse.ArgumentParser(description="Show status info")
    parser.parse_args()
    asyncio.run(info())

if __name__ == "__main__":
    main()

```

Document aliases in SKILL.md instead of creating multiple files.

### Example 4: ssttkkl/nonebot-plugin-majsoul (Majsoul Bot) - Complete Conversion

**Original Project**:

```
nonebot-plugin-majsoul/
├── pyproject.toml
└── src/nonebot_plugin_majsoul/
    ├── __init__.py           # Plugin metadata, __usage__
    ├── paifuya/
    │   ├── query_majsoul_info.py      # Majsoul info, 3-player Majsoul info
    │   ├── query_majsoul_pt_plot.py   # Majsoul PT plot, 3-player Majsoul PT plot
    │   └── query_majsoul_records.py   # Majsoul recent records, 3-player Majsoul recent records
    └── data/
        └── api.py            # Paifuya API wrapper

```

**Original** (`src/nonebot_plugin_majsoul/paifuya/query_majsoul_info.py`):

```python
from nonebot import on_command
from nonebot.internal.adapter import Event
from nonebot_plugin_saa import MessageFactory, Text
from ssttkkl_nonebot_utils.interceptor.handle_error import handle_error
from ssttkkl_nonebot_utils.interceptor.with_handling_reaction import with_handling_reaction

def make_handler(player_num: PlayerNum):
    async def majsoul_info(event: Event):
        # Manually parse parameters
        args = event.get_message().extract_plain_text().split()
        cmd, args = args[0], args[1:]
        
        kwargs = {}
        for arg in args:
            # Parse room type, time range, match limit
            if "room_rank" not in kwargs:
                room_rank = try_parse_room_rank(arg)
                if room_rank is not None:
                    kwargs["room_rank"] = room_rank[0] if player_num == PlayerNum.four else room_rank[1]
                    continue
            # ... other parameter parsing
        
        if "nickname" not in kwargs:
            raise BadRequestError("Please enter the Majsoul account")
        
        await handle_majsoul_info(player_num=player_num, **kwargs)
    
    return majsoul_info

# 4-player command
four_player_majsoul_info_matcher = on_command('majsoul_info', aliases={'majsoul_query'})
four_player_majsoul_info = make_handler(PlayerNum.four)
four_player_majsoul_info_matcher.append_handler(
    handle_error(error_handlers)(with_handling_reaction()(four_player_majsoul_info))
)

# 3-player command
three_player_majsoul_info_matcher = on_command('majsoul_3p_info', aliases={'majsoul_3p_query'})
three_player_majsoul_info = make_handler(PlayerNum.three)
three_player_majsoul_info_matcher.append_handler(
    handle_error(error_handlers)(with_handling_reaction()(three_player_majsoul_info))
)

async def handle_majsoul_info(nickname: str, player_num: PlayerNum, *, room_rank=None, ...):
    # Core logic: Query Paifuya API, format output
    players = await api[player_num].search_player(nickname)
    # ... query statistics ...
    msg = "..."  # Formatted result
    await MessageFactory(Text(msg)).send(reply=True)

```

**Converted Skill** (`majsoul-cli/`):

```
majsoul-cli/
├── SKILL.md
├── scripts/
│   ├── majsoul-info.py      # Majsoul info, 3-player Majsoul info
│   ├── majsoul-pt.py        # Majsoul PT plot, 3-player Majsoul PT plot
│   └── majsoul-records.py   # Majsoul recent records, 3-player Majsoul recent records
├── src/
│   ├── __init__.py
│   ├── api.py              # Paifuya API extracted from data/api.py
│   └── utils.py            # Parameter parsing, formatting tools
└── pyproject.toml

```

**Converted** (`scripts/majsoul-info.py`):

```python
#!/usr/bin/env python3
import argparse
import asyncio
import sys
from datetime import datetime, timedelta, timezone
from typing import Optional, Set

# Core modules extracted from the original project
from src.api import paifuya_api
from src.utils import parse_room_rank, parse_time_span, format_player_stats

async def majsoul_info(
    nickname: str,
    three: bool = False,
    room_rank: Optional[Set[str]] = None,
    start_time: Optional[datetime] = None,
    end_time: Optional[datetime] = None,
    limit: Optional[int] = None
):
    """Query Majsoul player statistics (4-player/3-player)"""
    player_num = "three" if three else "four"
    
    # Search for player
    players = await paifuya_api[player_num].search_player(nickname)
    if len(players) == 0:
        print("No match data found for this character above Gold room~", file=sys.stderr)
        sys.exit(1)
    
    player = players[0]
    
    # Set default time range
    if end_time is None:
        end_time = datetime.now(timezone.utc)
    if start_time is None:
        start_time = datetime.fromisoformat("2010-01-01T00:00:00").astimezone(timezone.utc)
    
    # Query statistics
    player_stats = await paifuya_api[player_num].player_stats(
        player.id, start_time, end_time, room_rank
    )
    player_extended_stats = await paifuya_api[player_num].player_extended_stats(
        player.id, start_time, end_time, room_rank
    )
    
    # Format output (replacing MessageFactory)
    output = []
    if len(players) > 1:
        output.append("Multiple character nicknames found~ If the output is not the nickname you are looking for, please provide the complete nickname.")
    output.append(f"Nickname: {player.nickname}")
    output.append("")
    output.append(format_player_stats(player_stats, player_extended_stats, room_rank))
    output.append("")
    output.append("PS: This data does not include matches below the Gold room and matches before 2019.11.29")
    
    print("\n".join(output))

def main():
    parser = argparse.ArgumentParser(
        description="Query Majsoul player info",
        epilog="Example: majsoul-info PlayerNickname --three --room jade --games 50"
    )
    parser.add_argument("nickname", help="Majsoul nickname")
    parser.add_argument("--three", action="store_true", help="Query 3-player data (default is 4-player)")
    parser.add_argument("--room", choices=["gold", "jade", "throne"], help="Room type (Gold/Jade/Throne)")
    parser.add_argument("--days", type=int, help="Last N days")
    parser.add_argument("--weeks", type=int, help="Last N weeks")
    parser.add_argument("--months", type=int, help="Last N months")
    parser.add_argument("--games", type=int, help="Last N matches")
    args = parser.parse_args()
    
    # Parse time range
    start_time = None
    if args.days:
        start_time = datetime.now(timezone.utc) - timedelta(days=args.days)
    elif args.weeks:
        start_time = datetime.now(timezone.utc) - timedelta(weeks=args.weeks)
    elif args.months:
        start_time = datetime.now(timezone.utc) - timedelta(days=args.months * 30)
    
    room_rank = {args.room} if args.room else None
    
    asyncio.run(majsoul_info(
        nickname=args.nickname,
        three=args.three,
        room_rank=room_rank,
        start_time=start_time,
        limit=args.games
    ))

if __name__ == "__main__":
    main()

```

**Converted** (`scripts/majsoul-pt.py` - Generates images):

```python
#!/usr/bin/env python3
import argparse
import asyncio
import sys
from io import BytesIO

import matplotlib.pyplot as plt
from matplotlib import font_manager

from src.api import paifuya_api
from src.utils import draw_pt_plot  # Plotting logic extracted from original code

async def majsoul_pt_plot(nickname: str, three: bool = False, **kwargs):
    """Generate Majsoul PT progression plot"""
    player_num = "three" if three else "four"
    
    players = await paifuya_api[player_num].search_player(nickname)
    if len(players) == 0:
        print("No match data found for this character above Gold room~", file=sys.stderr)
        sys.exit(1)
    
    # Get match records
    records = []
    async for r in paifuya_api[player_num].player_records_stream(...):
        records.append(r)
    
    # Draw chart
    with BytesIO() as bio:
        draw_pt_plot(bio, player_num, players[0], records)
        
        # Save as a file under CLI instead of sending the image
        output_path = f"{nickname}_pt_plot.png"
        with open(output_path, "wb") as f:
            f.write(bio.getvalue())
        print(f"PT progression plot saved: {output_path}")

def main():
    parser = argparse.ArgumentParser(description="Generate Majsoul PT progression plot")
    parser.add_argument("nickname", help="Majsoul nickname")
    parser.add_argument("--three", action="store_true", help="3-player data")
    parser.add_argument("--games", type=int, help="Last N matches")
    parser.add_argument("-o", "--output", help="Output file path")
    args = parser.parse_args()
    
    asyncio.run(majsoul_pt_plot(
        nickname=args.nickname,
        three=args.three,
        games=args.games,
        output=args.output
    ))

if __name__ == "__main__":
    main()

```

**Skill documentation** (`SKILL.md`):

```markdown
---
name: majsoul-cli
description: Majsoul data query CLI tool. Use when: Need to query Majsoul player info, match records, and PT trends
---

# majsoul-cli

CLI tool converted from ssttkkl/nonebot-plugin-majsoul.

Original Project: [https://github.com/ssttkkl/nonebot-plugin-majsoul](https://github.com/ssttkkl/nonebot-plugin-majsoul)

## Commands

### majsoul-info

Query Majsoul player statistics.

```bash
# 4-player info
uv run python scripts/majsoul-info.py PlayerNickname

# 3-player info
uv run python scripts/majsoul-info.py PlayerNickname --three

# Jade room last 50 matches
uv run python scripts/majsoul-info.py PlayerNickname --room jade --games 50

# Last 7 days
uv run python scripts/majsoul-info.py PlayerNickname --days 7

```

### majsoul-pt

Generate Majsoul PT progression plot.

```bash
# 4-player PT plot
uv run python scripts/majsoul-pt.py PlayerNickname

# 3-player, last 100 matches
uv run python scripts/majsoul-pt.py PlayerNickname --three --games 100

# Specify output path
uv run python scripts/majsoul-pt.py PlayerNickname -o ./output.png

```

### majsoul-records

Query recent Majsoul matches.

```bash
uv run python scripts/majsoul-records.py PlayerNickname [--three] [--room {gold,jade,throne}]

```

## Setup

```bash
cd ~/.openclaw/workspace/skills/majsoul-cli
uv sync

```

Dependencies: httpx, matplotlib, pydantic

## Usage

```bash
# Run with uv
uv run python scripts/majsoul-info.py PlayerNickname

# Or enter virtual environment
source .venv/bin/activate
python scripts/majsoul-info.py PlayerNickname

```

## Note

This data does not include matches below the Gold room and matches before 2019.11.29

```

**Key Conversion Decisions**:
1. **Preserve async/await**: Keep all commands asynchronous, wrapped using `asyncio.run()`
2. **Merge 4-player/3-player**: Differentiate via `--three` parameter instead of separate commands
3. **Image Output**: Save PT plot as a file instead of sending a message (CLI has no message channel)
4. **Core Logic Extraction**: Move core functions like `handle_majsoul_info` to the `src/` module
5. **Remove Decorator Chains**: Delete NoneBot2 decorators such as `handle_error` and `with_handling_reaction`
6. **Manual Parameter Parsing → argparse**: Change the original project's manual string parsing to standard argparse

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| `Matcher` type hints | Remove entirely |
| `Event` parameter | Replace with `--user` CLI arg if needed |
| `Bot` parameter | Remove (not applicable in CLI) |
| `State` usage | Convert to function variables or file storage |
| `Depends()` injections | Inline the dependency or make it optional |
| Image/message segment sending | Save to file or print base64 |
| Session state | Remove or use local file |


## References

### NoneBot2 Official Documentation

**User Guide**:
- Create project: https://nonebot.dev/docs/tutorial/create-project
- Write plugin: https://nonebot.dev/docs/tutorial/write-plugin
- Event handling: https://nonebot.dev/docs/tutorial/event-data

**Advanced Topics**:
- Event Matcher: https://nonebot.dev/docs/advanced/matcher
- Dependency Injection: https://nonebot.dev/docs/advanced/dependency
- Permission Control: https://nonebot.dev/docs/advanced/permission
- Session Control: https://nonebot.dev/docs/advanced/session

**API Reference**:
- Built-in Matchers: https://nonebot.dev/docs/api/matcher
- Event Types: https://nonebot.dev/docs/api/adapters
- Message Types: https://nonebot.dev/docs/api/message

### Conversion Resources

- NoneBot2 Plugin Store: https://nonebot.dev/store
- Official Example Plugins: https://github.com/nonebot/nonebot2/tree/master/tests

## Usage

**Convert a NoneBot2 plugin**:
1. Get repo URL from user
2. Clone to `~/.openclaw/workspace/output/`
3. Identify all `on_command`/`on_message`/`on_regex` handlers
4. Transform each to standalone CLI script
5. Generate skill structure
6. Test each command
7. Package as .skill file

**Report to user**:
- Converted commands list
- Any manual fixes needed
- How to use the new skill
