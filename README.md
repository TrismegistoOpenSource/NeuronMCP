<h1 align="center">Neuron MCP</h1>

<p align="center"><b>The commands Neuron offers to AI agents, updatable without reinstalling the app.</b><br>
One signed, versioned file: tool names, descriptions and parameters for Neuron's MCP server.</p>

<p align="center">
<img alt="MCP" src="https://img.shields.io/badge/Model%20Context%20Protocol-tools-555?style=flat-square">
<img alt="MIT" src="https://img.shields.io/badge/license-MIT-555?style=flat-square">
</p>

## Features

- **Notes, tasks and projects**: read, create, edit, link.
- **Documents**: search by words and meaning, newest first, read the extracted text, suggest classification.
- **Expenses**: record and correct entries and recurring payments.

## Under the hood

- **Data only, no code:** the file describes tools. Each one points to an operation that Neuron already has.
- **Permissions stay in the app:** which operations read or write, and whether an agent is allowed to run them, is decided by Neuron, not by this file.
- **Signed:** Neuron installs it only if `SHA256SUMS.txt` carries a valid Ed25519 signature and the version is newer.
- **Forward compatible:** an older Neuron skips the tools it does not know.

## Download

In Neuron: **Settings → AI Agents → Agent commands → Update**. Then start a new chat in your agent.

Manual check:

```bash
shasum -a 256 neuron-mcp.json
```

Compare the result with `SHA256SUMS.txt` in the [latest release](https://github.com/TrismegistoOpenSource/NeuronMCP/releases/latest).

## License

MIT, see [LICENSE](LICENSE).
