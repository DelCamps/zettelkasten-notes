---
date: 2026-11-29
section: AI
importance: Med
kind: value
source: "Azure Updates"
url: https://azure.microsoft.com/updates?id=581498
status: unread
id: 2026-11-29-foundry-mcp-gateway-preview
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# Foundry Agent Service can route every MCP tool call through the client's own AI Gateway or

Platform teams can now put a governed Azure AI Gateway or APIM endpoint in front of the MCP tools Foundry agents call, applying access control and policies, publishing approved tools behind one endpoint, and logging tool calls, policy decisions and routing. It is a public preview announced on 24 November.

## Details

**Availability and price**
Public preview for evaluation, without a production SLA. The update names no regions and no price; APIM and Foundry usage are billed as usual.

**Caveats**
Preview only, with manual setup (gateway route first, then the endpoint in Foundry). Competes with third-party MCP gateways, and Microsoft's own Ignite roadmap post does not describe it yet.

**Client use cases**
- Banks and insurers that need every agent tool call to pass an approved, logged choke point for audit and DORA evidence.
- A central catalogue of approved MCP tools behind one APIM endpoint, shared by many business-unit agent teams.
- Rate limits, auth and policy checks on agent calls into SAP, Dynamics or internal APIs that APIM already fronts.
- Tool-call logs and traces feeding SOC monitoring of what agents actually invoke.

**How we could offer it**
- Agent-tool governance assessment and an APIM/AI Gateway reference architecture (skills: APIM policy authoring, Entra ID, MCP).
- Pilot moving the MCP tools of 2-3 existing Foundry agents behind the gateway, with policy and logging dashboards.
- Managed 'agent tool registry' service: onboarding new MCP servers, policy reviews and log monitoring.

**Pitch**
Microsoft now lets Foundry agents send every MCP tool call through the client's own API Management gateway, so we can sell agent-tool governance on infrastructure most clients already run, as a fixed-scope add-on to their agent projects.

**What it is**
A public-preview option in Microsoft Foundry Agent Service that sends MCP tool traffic through an existing Azure AI Gateway or API Management endpoint the organisation already runs. Teams configure the MCP route in the gateway, then enter the gateway-routed endpoint in Foundry. Foundry does not register the MCP server automatically or replace direct endpoints; the aim is central control for platform teams while developers keep building in Foundry.

**Concepts:** [[Agents]] · [[Agent security]]
**From:** [[2026-11-29]]

# My notes


---
# References
[Azure Updates](https://azure.microsoft.com/updates?id=581498)
