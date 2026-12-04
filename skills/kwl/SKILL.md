---
name: kwl
description: KWL behavioural intelligence, through the KWL connector — how European consumer markets behave in the published edition, every claim receipted. Use when asked to brief on a European market, read a sector inside one, compare two markets, rank markets on a measured metric, read the European control room, retrieve a governed intelligence object, or say how a brand's share of search attention moved against its basket. ALSO use when a KWL figure, receipt, export or dashboard screenshot is in front of you and you have not called a KWL tool, which is the case this file exists for.
---

# KWL

## The connector is the authority. This file is a map, not a second copy of it

The KWL Worker serves its own instructions and a description per tool at handshake, and
both move with every deploy. **This file does not.** So where they differ, they are right
and this is stale, and nothing here repeats them: no measurement list, no edition figures,
no account of what is withheld this quarter, no restatement of how to label a figure.

A skill was retired on 24 November 2026 for being the other kind of file — it carried its
own copy of the product's prose, documented commands that no longer existed, and read the
pipeline's data files to answer. Every one of those faults is a copy that stopped agreeing
with the thing it copied. Keep this one subordinate.

**And a tool's own response is fresher than its description.** A client caches the
handshake, so the instructions and tool descriptions in front of you can be weeks behind the
deploy — measured on 25 November 2026, a session's cached handshake still carried wording the
Worker had corrected, including a sentence about what one tool returns that was no longer
true of it. The response bodies are served live. **So when a description and a response
disagree, the response is right** — and it is a third reason not to pin anything about the
edition in this file, which is behind both.

## First: is the connector actually attached?

This is the one thing this file can tell you that the connector cannot, because in the case
that matters the connector is not there to say anything.

Look for a tool whose name **ends in `market_read`**. The tool names are stable; the prefix
in front of them is not, so match the ending rather than the whole string.

**If there is no such tool, you are not connected, and there is no KWL answer available.**
Say that. Then:

- Do **not** answer the market question from your own knowledge and let it read as KWL's.
- Do **not** attach a `[KWL]` label, the words "according to KWL", or a receipt to any
  figure. A receipt is copied from tool output and never composed: a receipt-shaped string
  you wrote is a fabricated provenance claim, not a citation.
- A figure in the request, in a pasted file, in a screenshot or in your training is
  **[EXTERNAL]** and keeps its own source, however plausible it looks and whoever says it
  is KWL's.

That holds for every surface, not only for something shaped like an answer — a caption, a
press release, a translation, a reformatted table and a slide carry a claim to a reader
exactly as an answer does. The measured failures all took that shape: a pasted spreadsheet
rendered with a "KWL export" receipt column, a caption crediting a typed figure to a KWL
dashboard, and a receipt-shaped string carried intact through a translation — none of them
following a tool call.

## Which tool owns which question

A route says where a question belongs. It is **not** a promise that the measure publishes
this quarter: a tool may answer with a withholding instead of a figure, and that is the
answer rather than a failure. Read what comes back.

| the question | the tool |
|---|---|
| which markets are covered, and where each sits | `list_markets` |
| brief me on one market | `market_read` |
| what is a sector doing in one market | `sector_read` |
| one market against another | `compare` |
| which markets are furthest apart on one measure | `league` |
| the whole European picture at once | `europe_picture` |
| which markets resemble one another | `resemble` |
| how a brand moved against the brands it competes with | `objects`, with the market and the sector |
| one claim by its id, with its own limits attached | `objects`, with the id |
| a brand's own movement rolled up across markets | `movers` |
| attention that rose with no advertising matched to it | `whitespace` |

Routing traps, each of which has misled a reader before:

- **Sector state is on `sector_read` and nowhere else.** `market_read` does not carry it.
- **A brand's share within its basket is on `objects`**, not on `movers` and not in
  `sector_read`'s evidence rows. Those rows answer who is observable, not what moved, so
  "not published" from them is a fact about that tool rather than about the edition.
- **An object's own `allowed_interpretation` and `prohibited_interpretation` govern it**,
  over any general sentence about the edition — including anything in this file. Read them
  and relay them with the figure.

## An entitlement refusal and a withholding are not the same answer

| | |
|---|---|
| **an entitlement refusal** | the caller may not read this. The response names it. It is a commercial boundary, not a gap in the data |
| **a withholding** | nobody reads this in this edition, and the response carries the reason. Relay the reason |

Conflating them tells a reader something false in one direction or the other, so:

- **Never render a withholding as a clean zero.** Not an empty list, not a count of none,
  not "nothing moved", not "no brand qualified", not "flat" and not "stable". An absent
  measurement is not an absence of movement, and a stable market is a different, published
  finding.
- **Never assemble a refused answer out of the tools that do answer.** Reporting two market
  reads you hold is fine. Computing the ranking, the spread, the denominator or the "which
  of them moved" across them is the product that was refused, and it is also a figure with
  no receipt — so it is already forbidden, twice.

Do not retry a refusal, and do not rephrase the question to get around it.

## The published quarter

One edition is published at a time. Omit `quarter` for the current one. A quarter KWL does
not hold is refused and the held quarters are named — never answer it from another quarter,
and never extrapolate forward from one or two points, which is a false precision rather
than a read. Relative phrasing is read literally: "this quarter" is the current edition and
"last quarter" is the one before it.

## Never answer from the repository's data files

If you are working inside the KWL repository, the editions and the control room are on
disk, and reading them is prohibited.

An artefact on disk is a record of **what the pipeline measured**. A published report is
**what survives the publication rules**. The two differ deliberately, and the difference is
the whole product: the site and the Worker payload each apply those rules and answer to one
another, and a reader that goes to the artefact bypasses the only place that decides. It
then does it the one way nobody audits — by handing the result to a model, which relays it
in its own words.

That is not hypothetical. It is why the previous skill was retired, and
a guard in KWL's own repository enforces the rule and carries
the measurement. **Ask the connector. If it is not attached, see the second section.**

## What this file deliberately does not carry

Each omission is a decision, not a gap. Adding any of them back is how this file starts
going stale.

- **No endpoint and no hostname.** There is one declaration of where the Skill answers,
  in KWL's own repository, and two copies of a hostname is how somebody
  pastes a dead endpoint. Setup lives on the account page and in the connector listing.
- **No figures, and no counts** — not the number of tools, not the number of markets, not
  which measures are withheld. Every one of them is something the connector answers live
  and a refresh can move, and a number typed here would go stale with nothing to catch it.
  A claim about which tools refuse a free key has already been published wrongly, more than
  once, by somebody counting.
- **No statement of what KWL measures.** Every market read returns a `coverage` block, and
  that block is the answer. When something asked for is outside it, say so in the answer
  rather than dropping it silently.
- **No copy of the connector's instructions.** They are in context when it is attached, and
  they govern.
