# Changelog

## [1.0.5] - 2026-12-31

### Added
- **Day notes**: the agent can write in the «Note» field of a day. It must read the text first, so it never overwrites something it has not seen. Needs Neuron 0.8.12.

## [1.0.4] - 2026-12-28

### Fixed
- **Recurring payments**: the agent is told where to find subscriptions and instalments (`elenca_accessi` with `voci=spese`), so it no longer looks for a search command that does not exist.
- **False confirmations**: the instructions now say that a change is done only when the command that writes has answered ok.

## [1.0.3] - 2026-12-27

### Fixed
- **Finding documents**: the agent is told that documents need no workspace or database name, so it no longer asks the person for them.

## [1.0.2] - 2026-12-27

### Changed
- **Version only**: the commands are identical to 1.0.1. This release checks that Neuron updates the module by itself.

## [1.0.1] - 2026-12-27

### Fixed
- **Bills and invoices**: the instructions now tell the agent to search Neuron first, instead of asking for access to email or cloud drives.
- **Reading PDFs**: the agent is told that the text of a document is already extracted, so it can summarise it right away.

## [1.0.0] - 2026-12-27

### Added
- **First release**: the tool catalog of Neuron's MCP server as a separate, signed module.
- **Latest documents first**: `cerca_documenti` accepts `ordine` and `discendente`, so an agent can find the latest bill.
- **Recurring payments**: `modifica_ricorrente` changes the day, amount or account of future due dates.
- **Corrections**: `modifica_movimento` and `modifica_documento` edit existing expenses and filed documents.

[1.0.0]: https://github.com/TrismegistoOpenSource/NeuronMCP/releases/tag/mcp-formato1
