# Granular citations extension - problem statement

- **Contributors**: Karthik Palaniappan ([@karth295](https://github.com/karth295)), Ola Hungerford
  ([@olaservo](https://github.com/olaservo)), Kyle Rubenok
  ([@krubenok](https://github.com/krubenok))
- **Status**: Draft

## tl;dr

Many popular MCP clients have **bespoke** formats for MCP servers to return rich citations (e.g.
[Copilot Plugins
citations](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-citations),
[ChatGPT search and fetch citations](https://developers.openai.com/api/docs/mcp)). Other popular MCP
clients **only** render citation chips from first-party features such as public web search (e.g.
Gemini) or from custom tools (e.g.
[Claude](https://platform.claude.com/docs/en/build-with-claude/citations)), making responses from
MCP servers appear less trustworthy.

We should create an [MCP extension](https://modelcontextprotocol.io/extensions/overview) to incubate
a standardized format for clients and servers to negotiate support for citations and to exchange
citation metadata.

## Problem

[Citations](https://en.wikipedia.org/wiki/Citation) are a core primitive in the knowledge ecosystem,
allowing knowledge producers to credit their sources of information and providing an entry point for
knowledge consumers to verify claims and learn more. @pdelboca (Open Knowledge Foundation) and
@metasj (Wikipedian) highlight in their
[comments](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3094#issuecomment-5522484672)
on SEP-3094 that citations additionally serve as a source of visibility for knowledge producers, and
often are a legal necessity for attribution (e.g. [Creative
Commons](https://en.wikipedia.org/wiki/Wikipedia:Text_of_the_Creative_Commons_Attribution-ShareAlike_4.0_International_License)).
Citations have been an integral part of the end-user experience of using LLM-based systems even as
early as [2022](https://arxiv.org/pdf/2203.11147).

Professionals such as lawyers and auditors are legally and ethically bound to produce work grounded
in hard evidence. When professionals do not verify AI outputs, the consequences can be severe. The
US court of appeals for the sixth circuit fined lawyers $30,000 for
[misrepresentations](https://www.reuters.com/legal/litigation/us-appeals-court-fines-lawyers-30000-latest-ai-related-sanction-2026-03-16/).
Damien Charlotin's [database](https://www.damiencharlotin.com/hallucinations/) underscores the depth
of the problem with nearly 1200 hallucinated cases cited before July 2026.

### Breadth of metadata

Citations can include metadata beyond a link, such as:
* Authors
* Date created/modified
* Publisher
* Version id and/or other permanent identifiers (DOI)
* Granular target within the work
* Some or all of the cited content
* Description of the work

Web-based clients often support further optional metadata to support rendering hovercards, such as:
* Thumbnail urls

Markdown, commonly used in AI outputs, does not have a structured way to annotate this information.
Dumping metadata into the tool response is a common pattern used today, but wastes tokens for the
consumer.

Clients today have varying support for citation metadata. Copilot, for example, supports titles,
subtitles, and thumbnail URLs, but does not support granular targeting
([docs](https://learn.microsoft.com/en-us/plugins/plugin-citations#citation-properties)). Claude
supports granular citations in custom tools, but does not support thumbnail URLs
([docs](https://platform.claude.com/docs/en/build-with-claude/citations)).

### Granularity of citations

Citations should be able to point to a granular target within the resource. For example:
* Sections or ranges of text within a document (such as a heading or [text
  fragment](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment/Text_fragments))
* Bounding boxes within a PDF or image, commonly used for scanned documents (see [PDF
  fragments](https://www.rfc-editor.org/info/rfc8118/))
* Cell ranges within an Excel spreadsheet

## Open questions

## Prior discussion and related work

- [SEP-3094 — Granular Citations
  Format](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3094)
- [Citation audit demo](https://github.com/olaservo/citation-audit-demo/)
- [Core Primitives WG Discord
  discussion](https://discord.com/channels/1358869848138059966/1579596334623621161)
