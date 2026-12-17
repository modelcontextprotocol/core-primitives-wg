# Granular citations extension - problem statement

- **Contributors**: Karthik Palaniappan ([@karth295](https://github.com/karth295)), Ola Hungerford
  ([@olaservo](https://github.com/olaservo)), Kyle Rubenok
  ([@krubenok](https://github.com/krubenok)), Patricio Del Boca
  ([@pdelboca](https://github.com/pdelboca))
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
on SEP-3094 that citations function as the fuel of knowledge ecosystems: they are the primary channel through which visibility translates into grants, tenure, revenue, funding and in some cases institutional survival.
Citations also are often a legal necessity for attribution (e.g. [Creative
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
* License or other terms of use
* Version id and/or other permanent identifiers (DOI)
* Granular target within the work
* Some or all of the cited content
* Description of the work

Web-based clients often support further optional metadata to support rendering hovercards, such as:
* Thumbnail urls

Markdown, commonly used in AI outputs, does not have a structured way to annotate this information.
Dumping metadata into the tool response is a common pattern used today, but wastes tokens for the
consumer. The model needs enough to say which source backs a claim. The client needs the full
metadata to render the citation and let the user verify it.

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
* Values within a tool result's structured content, which has no text to attach a marker to

## Open questions

- How does a client declare that it will show citations, and what should a server do for a client
  that will not, when the source's license requires credit?
- Where in a tool result does citation metadata go, given the tool result shape work in
  [#2](https://github.com/modelcontextprotocol/core-primitives-wg/pull/2) and
  [#3](https://github.com/modelcontextprotocol/core-primitives-wg/pull/3)? Should the model see
  it?
- When a model combines several tool results, each may label its sources `[1]`. Who relabels the
  markers, and how are the model's citations mapped back to their metadata?
- How does a model get citation metadata that the client keeps out of its context, when it needs it
  to answer?

## Prior discussion and related work

- [SEP-3094 — Granular Citations
  Format](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3094)
- [Citation audit demo](https://github.com/olaservo/citation-audit-demo/)
- [Core Primitives WG Discord
  discussion](https://discord.com/channels/1358869848138059966/1579596334623621161)
