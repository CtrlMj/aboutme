# Code Mode (working title)

## 1. What is a tool call?

A language model can only produce text. It can't check the weather, read your calendar or query a database. It only knows what was in its training data and what you put in the prompt.

Tool calling fixes this. You give the model a list of tools it can use, and the model can ask to use one.

Many models are trained to choose tools and format requests. Prompting alone can also work, though the results may be less reliable.

Here is how it works:

1. You put a list of available tools in the model's context window. Each one has a name, a short description and the inputs it takes.
2. The user asks something, like "What's the weather in Paris?"
3. The model reads the user's question and looks through its list of tools. It reasons about which one fits and what arguments to use.
4. The model does not answer the question. It outputs a tool call instead. This output is wrapped in special tokens. The program running the model (the harness) watches for these tokens. They tell the harness "this is a tool call, not text for the user."
5. The harness runs the real function and gets the result.
6. The harness sends the result back to the model.
7. The model reads it and writes the final answer.

```json
// 1. Tools available in the context window
{
  "name": "get_weather",
  "description": "Get the current weather for a city",
  "parameters": { "city": "string" }
}

// 4. What the model outputs (wrapped in special tokens)
{ "tool": "get_weather", "arguments": { "city": "Paris" } }

// 6. What the harness sends back
{ "temperature": 14, "condition": "cloudy" }

// 7. What the model finally says
"It's 14 degrees and cloudy in Paris."
```

The model never runs anything. It only asks. The harness does the work. Providers started shipping this in 2023, and it is how most AI agents work today.

### Where it hurts

The tool call idea works, but the wiring around it was painful. Say you are building an assistant that can read GitHub issues.

**You write everything yourself.** You write the `list_issues` tool definition, the code that calls the GitHub API, and the login code to get a token. Then you want Slack too, so you do it all again for Slack.

**Moving providers means rewriting the wrapper.** The same tool looks different depending on the provider. Here is a rough sketch of the same tool for two of them.

```json
// OpenAI style
{ "type": "function", "function": { "name": "list_issues", "parameters": { ... } } }

// Anthropic style
{ "name": "list_issues", "input_schema": { ... } }
```

The inputs inside are both JSON Schema, but the outer shape and the way results come back differ. Switching providers means writing an adapter.

**Nobody shares the work.** Every team that wanted GitHub in their assistant built the same integration. Ten apps and ten services could mean 100 hand-built connections.

The tool call idea was good. The lack of a common standard around it was the pain. That is what MCP was built to fix.

## 2. What is MCP?

MCP stands for Model Context Protocol. Anthropic released it in November 2024 as an open standard. It is a common way for AI apps to connect to tools and data.

Here is a concrete case. Say three AI apps all want to read GitHub issues. Before MCP, the team behind each app wrote its own GitHub integration, with its own tool definitions, its own login code and its own bug fixes. That is three integrations for one service. Add Slack and Jira and you are at nine.

With MCP, one GitHub MCP server gets built once. All three apps connect to it. Adding Slack means one Slack server, not three more integrations. In general, M apps and N services go from M x N custom connections to M + N.

### The parts

- **Server.** A program that exposes the tools of one service. For example, a GitHub MCP server.
- **Client.** A piece of code that holds the connection to one server.
- **Host.** The AI app that uses the clients. This is the harness from the last section.

They talk using JSON-RPC messages. Local servers use standard input and output. Remote servers use HTTP.

### How it works

1. The client connects and asks the server "what tools do you have?"
2. The server replies with each tool's name, description and input schema.
3. The host puts those tools in the model's context window. This is step 1 from the last section.
4. The model outputs a tool call, exactly like before.
5. The host sends the call to the server. The server runs it and returns the result.
6. The host gives the result to the model.

```json
// Server's reply to "what tools do you have?"
{
  "name": "get_issue",
  "description": "Get one issue by ID",
  "inputSchema": {
    "type": "object",
    "properties": { "id": { "type": "number" } },
    "required": ["id"]
  }
}
```

Notice that for the model, nothing changed. It still sees a list of tools and still outputs tool calls. MCP only standardizes the plumbing behind that.

MCP also defines other things, like resources and prompts. This post only cares about tools.

### What it fixed

Take a simple request, "show me my open issues". In an MCP app it goes like this:

1. You add the GitHub MCP server's address to your app's config. For a remote server, login uses a standard flow the app already knows.
2. On startup, the app asks the server for its tools. It gets back `list_issues`, `get_issue`, `create_issue` and so on, each with a description and input schema.
3. You ask "show me my open issues" and the model calls `list_issues`.

You wrote no tool definitions and no GitHub-specific code. If GitHub adds a new tool next month, the app finds it the next time it connects. If you switch to a different MCP app, the same server works there too.

### Where it hurts

MCP made connecting easy, so people connect many servers. Here is what that looks like.

**Tool definitions cost tokens.** Say you connect GitHub, Slack, Jira, Google Drive and a database server. If each offers about 30 tools and the host sends them all, that is 150 tool definitions in every request. (These numbers are made up to show the idea. Real servers vary.)

**Intermediate results cost tokens too.** Take the task "Find my 3 most recent open issues and post a summary in Slack." Assume our example tools return 200 issue IDs and creation dates in one call, and we need a separate call for each title.

```
call list_issues(...)   -> returns 200 issues, all pushed into context
call get_issue(1041)    -> full issue
call get_issue(1038)    -> full issue
call get_issue(1035)    -> full issue
call slack_post(...)    -> ok
```

That is 5 tool calls. Counting the final answer, it takes 6 model turns if the calls run one at a time, or 4 if the model requests all three issue details in one turn. Either way, the model reads 200 issues to pick 3 and copies their IDs into the next calls.

**Mistakes are easy.** With 150 tools, `get_issue` (GitHub), `get_ticket` (Jira) and `get_document` (Drive) look alike. The model can pick the wrong one or pass the wrong ID.

**Servers get dumbed down.** A real issue API may filter by assignee, state, label and date in one request. A server designer worried about confusing the model might ship a plain `list_issues` with no filters, so the model has to filter the results itself.

MCP allows parallel calls. The extra model turns come when one call depends on the result of another. That is where code mode comes in.

## 3. What is code mode?

Cloudflare popularized [code mode for MCP](https://blog.cloudflare.com/code-mode/) in 2025. The idea is simple. Give the model a code API and let it write a script that calls the tools.

Cloudflare gives two reasons this should work better.

- Cloudflare argues that models may be better at writing code than making individual tool calls because they have seen so much code during training.
- With a script, the data flows between calls inside the code. It does not pass through the model each time.

### What the model sees up front

Say your agent is connected to three tools. Here is what the model sees in each mode, before the user has typed anything.

**Vanilla MCP.** The model gets three separate tool definitions.

```json
[
  {
    "name": "list_issues",
    "description": "List issues for a user",
    "inputSchema": {
      "type": "object",
      "properties": {
        "assignee": { "type": "string" },
        "state": { "type": "string", "enum": ["open", "closed"] }
      },
      "required": ["assignee"]
    }
  },
  {
    "name": "get_issue",
    "description": "Get one issue by ID",
    "inputSchema": {
      "type": "object",
      "properties": { "id": { "type": "number" } },
      "required": ["id"]
    }
  },
  {
    "name": "slack_post",
    "description": "Post a message to a channel",
    "inputSchema": {
      "type": "object",
      "properties": { "channel": { "type": "string" }, "text": { "type": "string" } },
      "required": ["channel", "text"]
    }
  }
]
```

**Code mode.** The model gets one tool, plus the same three tools written as TypeScript signatures.

```json
{
  "name": "run_code",
  "description": "Run JavaScript. Call tools through the `codemode` object. Use console.log to return results.",
  "input_schema": {
    "type": "object",
    "properties": { "code": { "type": "string" } },
    "required": ["code"]
  }
}
```

```ts
declare const codemode: {
  /** List issues for a user */
  list_issues(input: { assignee: string; state?: "open" | "closed" }): Promise<unknown>;
  /** Get one issue by ID */
  get_issue(input: { id: number }): Promise<unknown>;
  /** Post a message to a channel */
  slack_post(input: { channel: string; text: string }): Promise<unknown>;
};
```

Code mode can save tokens both up front and between calls. With the approach above, the model sees a signature for every tool. Loading definitions on demand can cut that initial cost. Even with all the signatures up front, the model can write one script instead of reading each intermediate result and generating the next call.

### Same task, new approach

Task: "Find my 3 most recent open issues and post a summary in Slack."

**Step 1. The tools become a typed API.** When the agent connects to an MCP server, it still asks "what tools do you have?" The reply is the same JSON Schema as before. The difference is what happens next. The SDK converts each schema into a TypeScript signature, like the ones shown above. The tool name becomes a method name, the input schema becomes the input type, and the description becomes a comment. Nobody has to change their MCP server for this. It is built from what the server already publishes.

**Step 2. The model gets one tool, `run_code`.** It also sees the TypeScript API above. Here is the logic of its script in pseudocode.

```
issues = codemode.list_issues({ assignee: "me", state: "open" })
if issues is empty:
    log "No open issues" and stop

recent = take up to 3 issues with the newest creation dates
details = in parallel, fetch codemode.get_issue({ id: issue.id }) for each issue in recent
text = join the issue numbers and titles, one per line
codemode.slack_post({ channel: "#dev", text })
log "Posted summary of", count(details), "issues"
```

**Step 3. The harness runs the script in a sandbox.** Each time the script calls `codemode.get_issue(...)`, the call goes out of the sandbox to the harness. The harness sends a normal MCP request to the real server and passes the answer back into the script.

**Step 4. Only the final output returns to the model.** The model gets back one line.

```
Posted summary of 3 issues
```

### Before and after

| | Direct tool calls | Code mode |
|---|---|---|
| Model turns including the final answer | 6 sequentially, or 4 with parallel lookups | 2 (write the script, then read the result and answer) |
| The 200 issues | All enter the context | Stay inside the script |
| Sorting and picking 3 | Done by the model | Done by real code |
| Copying IDs between calls | By hand, by the model | Variables in the script |
| MCP requests to real servers | 5 | 5 (the same) |

### Where does the code actually run?

In this example, the script runs on the agent side. Other designs run it [on the MCP server](https://blog.cloudflare.com/code-mode-mcp/) itself, as Cloudflare does with its API.

```
LLM provider        Generates text, including the script. Runs nothing.
      |
Your agent machine  The harness and the sandbox. The script runs here.
      |
MCP servers         GitHub, Slack and so on. Run their own tools only.
```

- **MCP servers.** In our example, GitHub and Slack receive individual tool calls. They never see the script.
- **Not at the LLM provider.** The model only writes the script as text.
- **On the agent side.** The sandbox lives next to the harness, and you choose the engine. Cloudflare runs the agent on its own Workers platform, and the sandbox is a V8 isolate that the agent starts for each script. On your own machine or server you could use a different sandbox. The next section shows how.

In this design, the sandbox limits what the script can do.

- It blocks direct network access.
- It holds no API keys. The harness keeps the tokens and adds them when it forwards a call to the MCP server.
- The script can only reach the GitHub and Slack tools that the harness allows through `codemode`.

### The extra hop

The script's calls go sandbox, then harness, then MCP server. That looks like an extra step compared to the harness calling the server directly. But in the old setup the harness was already in the middle. What code mode removes is not network hops. It removes trips to the model, which take seconds and cost tokens. A local call from the sandbox to the harness takes a tiny fraction of that.

## 4. Build your own code mode

A code mode setup has four pieces.

1. Connect to your MCP servers and list their tools.
2. Turn the tool schemas into a TypeScript API the model can read.
3. Give the model one tool, `run_code`.
4. Run the code in a sandbox, and route each tool call back to the real MCP server.

The examples start with Node, TypeScript and the official MCP TypeScript SDK. Steps 4 to 6 use pseudocode to show how the pieces fit together.

### Step 1. Connect and list the tools

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const client = new Client({ name: "my-codemode", version: "1.0.0" });
await client.connect(
  new StdioClientTransport({ command: "node", args: ["./servers/github.js"] })
);

const { tools } = await client.listTools();
// tools[0] -> { name: "get_issue", description: "Get one issue by ID",
//               inputSchema: { type: "object", properties: { id: { type: "number" } }, required: ["id"] } }
```

This is the same "what tools do you have?" request from the MCP section. Nothing new yet.

### Step 2. Turn schemas into a TypeScript API

You need a function that reads a JSON Schema and writes a TypeScript type. Here is a small one. It handles the common cases.

```ts
type Schema = {
  type?: string;
  properties?: Record<string, Schema>;
  required?: string[];
  items?: Schema;
  enum?: unknown[];
};

function toTs(s: Schema): string {
  if (s.enum) return s.enum.map(v => JSON.stringify(v)).join(" | ");
  switch (s.type) {
    case "string":  return "string";
    case "number":
    case "integer": return "number";
    case "boolean": return "boolean";
    case "array":   return `(${toTs(s.items ?? {})})[]`;
    case "object": {
      const required = new Set(s.required ?? []);
      const fields = Object.entries(s.properties ?? {}).map(
        ([key, value]) => `${key}${required.has(key) ? "" : "?"}: ${toTs(value)}`
      );
      return `{ ${fields.join("; ")} }`;
    }
    default: return "unknown";
  }
}

function buildApi(tools: { name: string; description?: string; inputSchema: Schema }[]) {
  const methods = tools.map(
    t => `  /** ${t.description ?? ""} */\n  ${t.name}(input: ${toTs(t.inputSchema)}): Promise<unknown>;`
  );
  return `declare const codemode: {\n${methods.join("\n")}\n};`;
}
```

For the three tools in our example, `buildApi(tools)` returns this.

```ts
declare const codemode: {
  /** List issues for a user */
  list_issues(input: { assignee: string; state?: "open" | "closed" }): Promise<unknown>;
  /** Get one issue by ID */
  get_issue(input: { id: number }): Promise<unknown>;
  /** Post a message to a channel */
  slack_post(input: { channel: string; text: string }): Promise<unknown>;
};
```

The return type is `unknown` because these example tools omit output schemas. If a server publishes an output schema, run it through the same function. For production, a library like `json-schema-to-typescript` handles the many cases this one skips.

### Step 3. Give the model one tool

```ts
const runCodeTool = {
  name: "run_code",
  description: "Run JavaScript. Call tools through the `codemode` object. Use console.log to return results.",
  input_schema: {
    type: "object",
    properties: { code: { type: "string" } },
    required: ["code"],
  },
};

const system = `You can use tools by writing code.
Here is the API:

${buildApi(tools)}

Write one script. Await each call. console.log only what you need.
Write plain JavaScript, not TypeScript.`;
```

Pass `runCodeTool` and `system` to your model API like any other tool setup. The types are shown to the model for guidance, but the code it writes is plain JavaScript. That keeps the sandbox simple, because there is no compile step. If you want the model to write real TypeScript, add a transpile step with a tool like esbuild.

### Step 4. Route tool calls back to the MCP server

Whatever sandbox you choose, route calls through a trusted function on the host. In pseudocode, it works like this.

```
callTool(name, args):
    look up the MCP client for this tool
    validate the arguments and check permissions
    result = await client.callTool({ name, arguments: args })
    if result.isError: raise a tool error
    if result.structuredContent is present: return result.structuredContent
    return the text blocks, parsing JSON if the tool promises JSON
```

This function is the most important part of the design. It runs outside the sandbox, so it is the right place for API keys, permission checks and logging. You will use it in the gotchas below.

### Step 5. Run the script

**Do not run model-generated code in `node:vm`.** [Node's documentation](https://nodejs.org/api/vm.html) warns that it does not provide security isolation. A timeout with `Promise.race()` only stops the host from waiting. The script and pending calls can keep running.

```
when the model calls run_code:
    start an isolated sandbox with time and memory limits
    route allowed tool requests through callTool
    run the script and capture limited console output
    on timeout, stop the sandbox and cancel pending calls where possible
    always close the sandbox
    return the output or a short error to the model
```

Stopping the script cannot undo a Slack message that was already sent. Check whether a write succeeded before retrying.

### Step 6. Make the sandbox real

The message flow can stay the same across engines. How you isolate the script, enforce limits and stop it depends on the engine.

The idea is that the sandbox gets exactly one capability, a function that sends a message out and waits for an answer. Everything else is missing, including files, network and environment variables.

```
script calls codemode.get_issue({ id: 1041 })
  -> proxy inside the sandbox sends { id: 7, tool: "get_issue", args: { id: 1041 } }
  -> host receives it and runs callTool("get_issue", { id: 1041 })
  -> host sends back { id: 7, result: { ... } }
  -> proxy resolves the promise, and the script continues
```

Here is the proxy inside the sandbox in pseudocode.

```
when the script calls codemode[tool](args):
    assign a unique request ID
    send the ID, tool name and arguments to the host
    wait for the reply with that ID
    if the reply contains an error: raise it
    return the result
```

The host listens for requests, runs `callTool` and sends back the result or error with the same ID.

These are your options for the engine.

| Engine | How isolated | Notes |
|---|---|---|
| `node:vm` | Not at all | Learning only |
| Worker thread | Weak | Separate thread, but it has the same permissions as your app |
| `isolated-vm` | Good | A separate V8 isolate with no Node APIs by default. It is a native add-on |
| QuickJS compiled to WebAssembly | Strong | Tiny and has no Node APIs at all. Slower than V8 |
| Deno subprocess with no permission flags | Strong | Separate process. No file, network or environment access unless you grant it. Needs Deno installed |
| Container or microVM | Strongest | More startup time and more infrastructure |
| Cloudflare Worker isolate | Strong | Managed for you. This is what Cloudflare's version uses |

Isolation depends on configuration. Check which files, network connections and tools the script can access, and how the host enforces resource limits.

### Gotchas you will hit

**Scripts can log too much.** If the model writes `console.log(issues)` on a 10,000 row result, you have rebuilt the original problem. Cut the output at a limit, like 10,000 characters, and add a note like "output truncated, filter in code next time".

**Errors should go back to the model.** If the script crashes, return a short error with sensitive data removed. The model can use it to fix the script.

**A script can call a tool 100 times.** Direct tool calls were slow, which accidentally limited the damage. A loop in a script is not slow. Put permission checks inside `callTool`. For example, only allow `slack_post` once per run, or ask the user before any tool that writes.

**A script can fail halfway.** If it posts to Slack and then crashes, the post is already out. Tell the model to do reads first and writes last.

**Tool names are not always valid JavaScript names.** A tool called `get-issue` cannot be called as `codemode.get-issue()`. Rename it to `get_issue` when you build the API, and keep a map back to the real name for `callTool`.

**A big API takes up context.** If you connect many servers, the generated TypeScript gets long, and you are paying for it on every request again. Anthropic's engineering team suggests letting the agent browse the API on demand, for example by listing a folder of tool files and reading only the ones it needs.

## 5. Claude Code's Code Mode

Claude Code now has its own experimental version of this idea. It is off by default. You turn it on with an environment variable.

```
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

Claude Code can already request independent tools in parallel. When one call depends on another, Claude normally reads the first result to decide what to do next. With Code Mode on, Claude can write a JavaScript program that handles those steps in one go. Here is the example from its docs.

```javascript
const files = await $`rg -l "function retryPolicy" src`.text();
const target = files.trim().split("\n")[0];
await edit(target, "maxAttempts: 3", "maxAttempts: 5");
({ edited: target, tests: $`npm test -- retryPolicy`.nothrow() });
```

The last expression is what Claude sees. This is the same trade as the one you just built. Several steps become one, and the model reads only the result.

A few details from the docs.

- The code runs in your Claude Code session, on your machine.
- Your sandbox settings only cover shell commands that the code runs. The JavaScript itself, and its file, web and MCP calls, run outside the sandbox. The docs suggest a container or VM if you want everything isolated.
- Your permission rules and hooks still apply to each call the code makes.
- It is marked experimental and the docs say it may change or be removed in any release.

The docs do not describe the runtime or the full list of helper functions, so you cannot map it onto the design above step by step. It is a good sign that more tools are moving toward this pattern, but if you want to know exactly how it works, building your own is the clearest way to find out.

Docs: [Run tool calls from code with Code Mode](https://code.claude.com/docs/en/code-mode)
