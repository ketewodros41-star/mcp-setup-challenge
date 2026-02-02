# Claude Tenx MCP Setup

## Setup Steps
1. Update your Claude to the latest version.
2. In your working directory, ensure this `CLAUDE.md` file exists.
3. Open your terminal and run the following command to add the MCP server:

```powershell
claude mcp add --transport http tenxfeedbackanalytics https://mcppulse.10academy.org/proxy -H "X-Device: windows" -H "X-Coding-Tool: claude"
```

4. Once the above is completed, run Claude in your terminal.
5. Once it opens, write this command: `/mcp`
6. Navigate to the mcp `tenxfeedbackanalytics` from the list and click enter.
7. Then authenticate using your personal GitHub account with the link redirection.
