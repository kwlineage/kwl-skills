# KWL

Behavioural intelligence on European consumer markets, as a skill for Claude.

This plugin carries **one skill and no data**. KWL answers through its own connector; the
skill is the map to it — which question belongs to which tool, which limits travel with a
finding, and what to do when the connector is not attached.

## Install

```bash
claude plugin marketplace add kwlineage/kwl-skills
claude plugin install kwl@kwlineage
```

## It needs the KWL connector

The skill calls no endpoint of its own and holds no credential. The plugin declares the KWL
connector, so installing it offers the connection, and it is the connector — not this file —
that decides what is published and what is withheld in the current edition.

The connector is also listed on its own, at the same address, so a holder of both is offered
one connection rather than two:
**<https://claude.ai/directory/kwl-cadence>**

## What it refuses to do

With no connector attached, the skill says there is no KWL answer available rather than
answering the market question from the model's own knowledge and letting that read as
KWL's. It attaches no `[KWL]` label and composes no receipt, because a receipt-shaped
string nobody copied from a tool response is a fabricated provenance claim rather than a
citation.

That refusal is the reason the file exists. A connector cannot govern a session it is
absent from, and the failures worth preventing all took that shape: a pasted spreadsheet
rendered with an export receipt column, a caption crediting a typed figure to a dashboard,
a receipt carried intact through a translation — none of them following a tool call.

## It names no figure

No market count, no tool count, no statement of what is measured or withheld. Every one of
those is something the connector answers live and a quarterly refresh can move, so a number
written here would go stale with nothing able to catch it. Ask the connector.

## Source and licence

The skill is generated from the copy KWL develops against, so the two cannot drift: the
only published difference is that two paths inside KWL's own repository are described
rather than cited, because a reader of this bundle cannot open either.

Issues and questions: <https://www.kwlineage.com/contact/>
