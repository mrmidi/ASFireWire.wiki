# Development

Start with [CONTRIBUTING.md](https://github.com/mrmidi/ASFireWire/blob/main/CONTRIBUTING.md):
focused fixes, simplification, architecture, compatibility evidence, and ownership
matter more than adding code. Discuss substantial changes in an issue first.

| Topic | Resource |
| --- | --- |
| Build, signing caveats, host and Swift tests | [Building and Signing](https://github.com/mrmidi/ASFireWire/wiki/Building-and-Signing) |
| Layers, startup, recovery, and teardown | [Architecture Overview](https://github.com/mrmidi/ASFireWire/wiki/Architecture-Overview) |
| FireWire/OHCI background and references | [FireWire Fundamentals](https://github.com/mrmidi/ASFireWire/wiki/FireWire-Fundamentals) |
| Current audio model and historical semantic design | [Audio Semantics](https://github.com/mrmidi/ASFireWire/wiki/Audio-Semantics) |
| Hardware evidence and reporting | [Device Compatibility](https://github.com/mrmidi/ASFireWire/wiki/Device-Compatibility) · [Reporting Issues](https://github.com/mrmidi/ASFireWire/wiki/Reporting-Issues) |
| Engineering constraints | [CLAUDE.md](https://github.com/mrmidi/ASFireWire/blob/main/CLAUDE.md) |
| Audio publication/recovery shell | [AudioDeviceHost source](https://github.com/mrmidi/ASFireWire/blob/main/ASFWDriver/Audio/Host/AudioDeviceHost.hpp) |

The isolated AudioDriverKit lab is retained locally for a separate project; it is not
part of this checkout or required by the main build.

The repository now retains only fixtures under `documentation/`. Earlier research can
be inspected in Git history, but should not be treated as a current contract. Validate
behavior against source, tests, and relevant references. Do not copy their implementations.

## Optional developer MCP control plane

The ASFW app hosts a developer-only MCP endpoint, disabled by default and bound to
`http://127.0.0.1:8766/mcp`. Keep it on localhost and enable it only for active diagnostics.
It crosses the existing app/driver connector, not a separate driver or audio path.

Read `asfw://control-plane/health` first. It reports ready/degraded/unavailable state,
reasons and expected generation; deeper queries should respect that health and generation.
Use the app's **Run read-only smoke** action for a bounded hardware check.

Read/inspection tools and guarded writes have distinct policy gates. Some advertised
capabilities remain unavailable; report the gap rather than inventing state or using
a write as a substitute. Tool availability changes with the checked-out build, so
inspect its catalog/health instead of maintaining a second static schema table here.
Raw register/FCP/CAS operations can affect real hardware and need explicit authorization
for the exact action; an agent/client flag never bypasses server policy.

The repository includes a [Codex client skill](https://github.com/mrmidi/ASFireWire/blob/main/skills/asfw-mcp-control-plane/SKILL.md):

```bash
mkdir -p ~/.codex/skills
cp -R skills/asfw-mcp-control-plane ~/.codex/skills/
python3 ~/.codex/skills/asfw-mcp-control-plane/scripts/asfw_mcp.py health
python3 ~/.codex/skills/asfw-mcp-control-plane/scripts/asfw_mcp.py summary
```

Run the copy commands from the repository root. `health` and `summary` are inspection
entry points; preserve returned generation information for subsequent bus requests.

Current details live with the implementation:
[core/resource handling](https://github.com/mrmidi/ASFireWire/blob/main/ASFW/MCP/ASFWMCPCore.swift),
[tool catalog](https://github.com/mrmidi/ASFireWire/blob/main/ASFW/MCP/ASFWMCPToolCatalog.swift),
[resource catalog](https://github.com/mrmidi/ASFireWire/blob/main/ASFW/MCP/ASFWMCPResourceCatalog.swift),
[read-only smoke runner](https://github.com/mrmidi/ASFireWire/blob/main/ASFW/MCP/ASFWMCPHardwareSmokeRunner.swift),
and [MCP tests](https://github.com/mrmidi/ASFireWire/tree/main/ASFWTests/MCP).
Use the repository client skill for supported inspection workflows.
