# Tool Gateway

Group: Agent control
Status: published
Anchor: spring-mcp-gateway

## The story

A team wires an agent to five internal tools over MCP. The demo is great. Then security asks a simple question: which users can call the delete tool, and where is the log of who called it last week. Nobody can answer, because every tool server was connected directly to the agent, each with its own auth story or none at all.

The fix is boring in the best way. Put one gateway between agents and tools. Every tool call passes through it, so identity, permission, and audit live in one place instead of five. The agent still sees one merged tool list, and each upstream server stays simple.

## Diagram

```mermaid
flowchart LR
  Agent[Agent or MCP client] --> GW[Tool Gateway<br/>auth, per-tool RBAC, audit]
  GW --> S1[MCP server: tickets]
  GW --> S2[MCP server: database]
  GW --> S3[MCP server: deploy]
  GW --> Log[(Audit log<br/>argument hashes only)]
```

## When to use it

- More than one MCP server, or more than one team consuming the same tools.
- Tools that can change state: writes, deletes, deploys, payments.
- You need one answer to who called what, when, and whether it was allowed.
- Different users or agents should see different subsets of the same tool catalog.

## When not to use it

- A single local tool on a developer laptop, where the user already owns the machine.
- A throwaway prototype with read-only public data and no audit need.
- When latency budget is so tight that one extra hop matters more than control. Measure first, this is rare for tool calls.

## How it works

1. The gateway federates upstream MCP servers. It fans out tools/list, merges the results, and routes tools/call by tool name to the right upstream.
2. Identity is checked at the gateway, for example an OAuth 2.1 JWT, before any tool runs.
3. Per-tool RBAC decides allow or deny, deny by default, with exact names and trailing wildcard patterns.
4. Every call writes a structured audit record: caller, tool, decision, timing, and a hash of the arguments. Argument values are never stored, so secrets stay out of the log.
5. If one upstream is down, its tools return a labelled gateway error entry instead of breaking the whole merged list.

## Example

The pattern is language neutral. The flow first, then the same shape in Python, C#, and Spring.

Generic flow:

```text
on tool_call(caller, tool, arguments):
    if not policy.allows(caller, tool):        # deny by default
        audit.denied(caller, tool)
        return error 403 "tool not allowed"
    result = router.route(tool, arguments)     # route by tool name
    audit.allowed(caller, tool, hash(arguments))
    return result
```

### Python

```python
def call_tool(caller, tool, arguments):
    if not policy.allows(caller, tool):
        audit.denied(caller, tool)
        raise PermissionError("tool not allowed")
    result = router.route(tool, arguments)
    audit.allowed(caller, tool, hash_args(arguments))
    return result
```

### C#

```csharp
async Task<object> CallToolAsync(Caller caller, string tool, JsonElement args)
{
    if (!policy.Allows(caller, tool))
    {
        audit.Denied(caller, tool);
        throw new UnauthorizedAccessException("tool not allowed");
    }
    var result = await router.RouteAsync(tool, args);
    audit.Allowed(caller, tool, HashArgs(args));
    return result;
}
```

### Spring (Java)

```java
@PostMapping("/mcp")
ResponseEntity<?> call(@RequestBody ToolCall call, Authentication auth) {
  if (!policy.allows(auth, call.tool())) {
    audit.denied(auth, call);
    return ResponseEntity.status(403).body("tool not allowed");
  }
  var result = router.route(call); // route by tool name
  audit.allowed(auth, call, result); // hashes arguments, never stores values
  return ResponseEntity.ok(result);
}
```

This is the shape, not the whole gateway. The real work is federation, policy matching, and keeping audit records useful without leaking values. TypeScript follows the Python shape closely, so it is left out here to keep the page short.

## Failure modes and honest limits

- The gateway is a new single point of failure. Run it like infrastructure, with health checks and more than one instance.
- Tool name collisions across upstreams need a naming rule, or routing gets ambiguous.
- RBAC patterns can overlap. First match wins is simple, but overlapping wildcards need tests so nobody grants more than intended.
- A gateway controls calls, not intent. An allowed tool can still be misused by a prompt-injected agent, which is why approval gates and bounded autonomy exist as separate patterns.
- Audit hashes prove what was called, not what the values were. That is the right trade for secrets, but investigations need the upstream system logs too.

## Try it

spring-mcp-gateway implements this pattern in Spring Boot: Streamable HTTP federation, per-tool RBAC, hashed audit logs, and graceful errors when an upstream is down. It is on Maven Central and in the Official MCP Registry.

- Repo: https://github.com/vinayduvvada/spring-mcp-gateway
- Maven Central: https://central.sonatype.com/artifact/io.github.vinayduvvada/spring-mcp-gateway-starter

## How I built this

spring-mcp-gateway is my implementation of this pattern, built for enterprise teams that run more than one MCP server and need control in one place. It federates upstream MCP servers over Streamable HTTP: it fans out tools/list, merges the results into one catalog, and routes tools/call by tool name. If an upstream is down, its tools return a labelled gateway error entry instead of breaking the whole list.

Identity and policy sit at the gateway. OAuth 2.1 JWT auth is available as a resource server and is off by default, so local evaluation stays simple. Per-tool RBAC uses exact names and trailing wildcard patterns, first match wins, deny by default. Every call writes a structured JSON audit record with the caller, tool, decision, and timing, and the arguments are hashed, never stored as values, so secrets stay out of the log. It also publishes a Server Card and a well-known catalog so clients can discover it.

Honest limits: rate limiting, multi-tenancy, and dynamic upstream discovery are not there yet, and overlapping RBAC patterns need care. It is published on Maven Central and in the Official MCP Registry if you want to run it: https://github.com/vinayduvvada/spring-mcp-gateway

## Recall questions

1. Why does direct agent-to-tool wiring fail the first security review?
2. What three checks happen at the gateway before a tool runs?
3. Why does the audit log store argument hashes instead of argument values?
