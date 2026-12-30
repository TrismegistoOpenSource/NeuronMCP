<h1 align="center">Neuron MCP</h1>

<p align="center"><b>The commands Neuron offers to AI agents, updatable without reinstalling the app.</b><br>
One signed, versioned file: tool names, descriptions and parameters for Neuron's MCP server.</p>

<p align="center">
<img alt="MCP" src="https://img.shields.io/badge/Model%20Context%20Protocol-tools-555?style=flat-square">
<img alt="MIT" src="https://img.shields.io/badge/license-MIT-555?style=flat-square">
</p>

<p align="center"><a href="#features">Features</a> · <a href="#under-the-hood">Under the hood</a> · <a href="#quick-start">Quick start</a> · <a href="#download">Download</a> · <a href="#license">License</a></p>

<table>
<tr>
<td width="33%" valign="top"><h3>No reinstall</h3>New descriptions and parameters reach your agents without a new Neuron build.</td>
<td width="33%" valign="top"><h3>Data only</h3>One JSON file, no code. Permissions are decided by the app.</td>
<td width="33%" valign="top"><h3>Signed</h3>Installed only with a valid Ed25519 signature and a newer version.</td>
</tr>
</table>

## Features

**60 tools** for your agent:

- **Notes, tasks and projects**: read, create, edit, link.
- **Day page**: create a day, add blocks, tick items, write in its «Note» field.
- **Documents**: search by words and meaning, newest first, read the extracted text, suggest classification.
- **Expenses**: record and correct entries and recurring payments.

## Under the hood

- **Data only, no code:** the file describes tools. Each one points to an operation that Neuron already has.
- **Permissions stay in the app:** which operations read or write, and whether an agent is allowed to run them, is decided by Neuron, not by this file.
- **Signed:** Neuron installs it only if `SHA256SUMS.txt` carries a valid Ed25519 signature and the version is newer.
- **Forward compatible:** an older Neuron skips the tools it does not know.

## Quick start

1. In Neuron open **AI Agents** and press **Download** next to the agent commands (later: **Update**, **Remove**). Without them your agent has no commands.
2. Start a new chat in your agent, so it reads the new list.

## Download

[Latest release](https://github.com/TrismegistoOpenSource/NeuronMCP/releases/latest) · [All releases](https://github.com/TrismegistoOpenSource/NeuronMCP/releases). The same file works on macOS, Windows and Linux.

| File | Note |
|---|---|
| `neuron-mcp.json` | the tool catalog |
| `SHA256SUMS.txt` | checksum of the file |
| `SHA256SUMS.txt.sig` | Ed25519 signature |

Check the file on macOS or Linux:

```bash
shasum -a 256 neuron-mcp.json
```

On Windows:

```powershell
Get-FileHash neuron-mcp.json
```

The result must match `SHA256SUMS.txt`.

## License

MIT, see [LICENSE](LICENSE).
