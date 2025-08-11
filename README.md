# A. SETUP

1. Setup Envrionment

``` bash
uv init
```

2. Create Virtual Environment
``` bash
uv venv
```

activate 
```bash
source ./.venv/bin/activate
```

3. Install Dependencies


``` bash
uv add mcp[cli]

```
The local machine that is using / install the mcp server is what makes the API call. Just because you made it doesn't mean youre calling.

# MCP Server Deep Dive - Deployment and Publishing

## Intro to MCP deployment
Two ways to deplow / distribute
- install locally
    - build on packages system, put into web, have script tht enables MCP Client to download/intall/run
- not run locally
    - run on website or VM somewhere and MCP Client connects using streamable HTTP

We can't use npx to intall mcp python servers
- **solution**: use uvx or pip. We'll use uvx. Has to be node.js for npx

**Summary**: the language server is in and if its remote / local will dictate how to install

## create and package an MCP server
1. create src/mcpserver/
2. create three files
    - __main__.py
    - __init__.py
    - deployment.py (simple mcp server tool)
3. update the pyproject.toml code

**note**: we'll be using github as package / project manager
4. in bash terminal
``` bash
uv run mcp-server
```