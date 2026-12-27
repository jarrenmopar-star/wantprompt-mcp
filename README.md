# wantprompt-mcp stdio bridge
Zero-config local stdio wrapper proxying to https://relay.wantprompt.com/mcp (120 prompts, 53 tools, 44 free no key, incl. prompt_regression_diff).
Claude Desktop / Cursor mcp.json: {"mcpServers":{"wantprompt":{"command":"npx","args":["-y","wantprompt-mcp"]}}}
Or Python: {"command":"uvx","args":["wantprompt-mcp"]} / pip install wantprompt-mcp.
Pro: env WANTPROMPT_PRO_KEY=wppro_... (passes $1/$5/$12 wantprompt.com/mcp-pro.html)
Install: npx -y wantprompt-mcp (npm). The bridge proxies to the live server, so tool/prompt counts above track the server.
