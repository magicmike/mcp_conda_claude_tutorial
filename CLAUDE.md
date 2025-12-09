# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an MCP (Model Context Protocol) server that connects Claude Desktop to the NYTimes Books API. The server enables Claude to query NYTimes Best Sellers lists in real-time. This project demonstrates building MCP servers with Python and conda for environment management.

## Development Environment Setup

### Create and Activate Conda Environment
```bash
conda create -n mcp_tutorial python=3.13 -y
conda activate mcp_tutorial
conda install mcp httpx python-dotenv -y
```

### Configure API Key
Create a `.env` file in the project root:
```bash
cp .env.example .env
```

Edit `.env` and add your NYTimes API key:
```
NYTIMES_API_KEY=your_actual_api_key_here
```

**Important:** The `.env` file is gitignored and must never be committed.

## Running and Testing

### Test API Connectivity
Before connecting to Claude Desktop, verify the API wrapper works:
```bash
python test_manual.py
```

This runs diagnostic tests that check:
1. API key is loaded correctly
2. Best sellers list endpoint works
3. Overview endpoint works

### Run the MCP Server Manually
Test the server standalone:
```bash
python -m nytimes_mcp_server
```

The server should start and display:
```
INFO:root:Starting NYTimes Books MCP Server
INFO:root:API key found, starting server...
```

Press Ctrl+C to stop. The server communicates via stdio, so you won't see further output unless it's connected to Claude Desktop.

## Architecture

### Communication Flow
```
User question → Claude Desktop → MCP Server (stdio) → NYTimes API → Results back to Claude
```

The MCP server acts as a bridge between Claude Desktop and the NYTimes Books API. Claude Desktop communicates with the server over stdio (standard input/output).

### Core Components

**`nytimes_mcp_server/server.py`** - MCP protocol handler
- Implements the MCP server using the `mcp` SDK from Anthropic
- Defines tools (`@server.list_tools()`) that Claude can discover and use
- Handles tool execution requests (`@server.call_tool()`)
- Manages stdio communication with Claude Desktop via `stdio_server()`
- Uses lazy initialization for the API client to handle errors gracefully

**`nytimes_mcp_server/nyt_api.py`** - NYTimes API wrapper
- Encapsulates all HTTP interactions with the NYTimes Books API
- `NYTimesBookAPI` class handles authentication via API key
- Two main methods: `get_best_sellers()` for specific lists, `get_best_sellers_overview()` for all lists
- Formats API responses into clean dictionaries with book metadata (rank, author, title, etc.)
- Uses `httpx.Client` for synchronous HTTP requests with 30s timeout

**`nytimes_mcp_server/__main__.py`** - Module entry point
- Allows running the server with `python -m nytimes_mcp_server`
- Simple wrapper that imports and runs the async `main()` function from `server.py`

**`test_manual.py`** - Standalone API tests
- Diagnostic script to verify API connectivity before connecting to Claude Desktop
- Tests API key loading, best sellers endpoint, and overview endpoint
- Provides troubleshooting guidance on failure

### MCP Tool Definitions

The server exposes two tools to Claude:

1. **`get_best_sellers`** - Fetch a specific Best Sellers list
   - Optional parameters: `list_name` (defaults to combined fiction), `date` (defaults to current)
   - Returns: list metadata + array of books with rank, title, author, weeks on list, URLs

2. **`get_best_sellers_overview`** - Fetch all Best Sellers lists
   - No parameters
   - Returns: overview of all lists with top 5 books from each category

Tool descriptions in `server.py:list_tools()` are critical - Claude reads these to decide when to invoke each tool.

### Error Handling Strategy

- **API key validation**: Server checks for `NYTIMES_API_KEY` before starting and on first tool call
- **Lazy initialization**: `NYTimesBookAPI` instance created on first tool call, not server startup
- **Graceful degradation**: API errors are caught, logged, and returned to Claude as error messages
- **HTTP error details**: Full response status and body logged for debugging

## Connecting to Claude Desktop

### Get Required Paths
```bash
# Project absolute path
pwd

# Conda Python path (with environment activated)
which python  # macOS/Linux
where python  # Windows
```

### Configuration File Location
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

Or navigate to **Settings > Developer > Edit Config** in Claude Desktop.

### Example Configuration
```json
{
  "mcpServers": {
    "nytimes-books": {
      "command": "/path/to/anaconda3/envs/mcp_tutorial/bin/python",
      "args": ["-m", "nytimes_mcp_server"],
      "cwd": "/path/to/nytimes-mcp-server",
      "env": {
        "PYTHONPATH": "/path/to/nytimes-mcp-server"
      }
    }
  }
}
```

**Key configuration elements:**
- `command`: Absolute path to conda environment's Python interpreter
- `args`: `-m nytimes_mcp_server` runs the package as a module
- `cwd`: Absolute path to project root (where `.env` file lives)
- `env.PYTHONPATH`: Tells Python where to find the package

### Verify Connection
After restarting Claude Desktop:
1. Go to **Settings > Developer**
2. Check that the `nytimes-books` server shows as running
3. Create new chat, click Search and Tools icon, verify `nytimes-books` is available

### Logs Location
- **macOS**: `~/Library/Logs/Claude/mcp*.log`
- **Windows**: `%APPDATA%\Claude\logs\`
- **Linux**: `~/.config/Claude/logs/`

View logs:
```bash
# macOS
tail -f ~/Library/Logs/Claude/mcp*.log
```

## Common Issues

**"No module named nytimes_mcp_server"**
- Ensure `PYTHONPATH` is set in Claude Desktop config
- Verify `cwd` points to project root

**"API key not found"**
- Check `.env` exists in the `cwd` directory
- Verify `NYTIMES_API_KEY` is set correctly in `.env`

**API returns 404 errors**
- Verify API key is valid at https://developer.nytimes.com/
- Ensure Books API is enabled for your key

## Extending This Server

To add new tools:

1. Add a new `Tool` object in `server.py:list_tools()`
   - Define clear `description` (Claude reads this to decide when to use the tool)
   - Define `inputSchema` with parameter types and descriptions

2. Add a new handler in `server.py:call_tool()`
   - Extract arguments with defaults using `.get()`
   - Call the API method
   - Return results wrapped in `TextContent`
   - Handle exceptions and return error messages

3. (Optional) Add new API methods in `nyt_api.py`
   - Follow the pattern: build URL, make request, format response
   - Use error handling and logging

The NYTimes Books API has additional endpoints (reviews, history) that could be integrated following this pattern.
