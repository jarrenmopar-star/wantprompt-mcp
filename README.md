# wantprompt-mcp stdio bridge
[![npm](https://img.shields.io/npm/v/wantprompt-mcp)](https://www.npmjs.com/package/wantprompt-mcp) [![npm downloads](https://img.shields.io/npm/dm/wantprompt-mcp)](https://www.npmjs.com/package/wantprompt-mcp) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.wantprompt%2Fmcp-blue)](https://registry.modelcontextprotocol.io/) [![Glama](https://img.shields.io/badge/Glama-120%20prompts%20%7C%2053%20tools-green)](https://glama.ai/mcp/connectors/com.wantprompt/mcp) [![SealKeeper](https://sealkeeper.run/badge/5et4A7vk5XQEoTspJJy-JNSUF1N0CLYO3_EZz1jZ82g.svg)](https://sealkeeper.run/agents/wantprompt.com/wantprompt-agent) [![Linted by WantPrompt](https://wantprompt.com/badge/lint.svg)](https://wantprompt.com/system-prompt-linter.html)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jarrenmopar-star-wantprompt-mcp-269a9abd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jarrenmopar-star-wantprompt-mcp-269a9abd)


Remote (no install): `claude mcp add --transport http wantprompt https://relay.wantprompt.com/mcp` · Site: https://wantprompt.com · Dev hub: https://wantprompt.com/dev.html
Zero-config local stdio wrapper proxying to https://relay.wantprompt.com/mcp (120 prompts, 53 tools, 44 free no key, incl. prompt_regression_diff).
Claude Desktop / Cursor mcp.json: {"mcpServers":{"wantprompt":{"command":"npx","args":["-y","wantprompt-mcp"]}}}
Or Python: {"command":"uvx","args":["wantprompt-mcp"]} / pip install wantprompt-mcp.
Pro: env WANTPROMPT_PRO_KEY=wppro_... (passes $1/$5/$12 wantprompt.com/mcp-pro.html)
Install: npx -y wantprompt-mcp (npm). The bridge proxies to the live server, so tool/prompt counts above track the server.

## Try it on Glama
Browse all 53 tools, check the quality score, and test the server online with MCP Inspector: https://glama.ai/mcp/connectors/com.wantprompt/mcp
