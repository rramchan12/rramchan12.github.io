---
layout: writing
title: "The Stale Commands Moved Too"
description: "Issue #6 of Systems That Can Act: guidance files, rule adoption, token costs and stale commands across 36 coding-agent runs."
permalink: /writing/the-stale-commands-moved-too/
issue: 6
---

[Context & instructions]({{ '/writing/#context' | relative_url }}) · Experiment notes

> **Full-text archive forthcoming.** This page is a placeholder with a summary and links to the published issue and its public experiment.
{: .evidence-note}

## Experiment at a glance

36 runs across two coding models. A 13-line guidance file carried a new team rule in 3 of 3 runs on both models; with no file, 0 of 3. A 203-line file also carried it, at up to 5.5x the tokens, and kept running commands that no longer exist.

These are observations from this experiment, not a general benchmark for every model or repository.

<figure class="report-figure">
  <a href="https://rramchan12.github.io/interoperable-context-poc/" target="_blank" rel="noopener noreferrer">
    <img src="{{ '/assets/images/context-experiment.webp' | relative_url }}" width="1280" height="596" alt="Screenshot of the public report summary showing the 36-attempt study." loading="lazy" decoding="async">
  </a>
  <figcaption>The public report behind this issue. Follow the image to inspect the live results.</figcaption>
</figure>

## Read & inspect

- [Read Issue #6 on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7543255025830227968/){: target="_blank" rel="noopener noreferrer"}.
- [Explore the Interoperable Context PoC results](https://rramchan12.github.io/interoperable-context-poc/){: target="_blank" rel="noopener noreferrer"}: the public results site for the harness, tasks, run ledger and report.
- [Browse the experiment repository](https://github.com/rramchan12/interoperable-context-poc){: target="_blank" rel="noopener noreferrer"}.

## Related writing

[Issue #5: How Much Harness Does a Coding Agent Need?]({{ '/writing/how-much-harness/' | relative_url }}) compares prescriptive and minimal harnesses across task complexity, accumulated instructions and fixed workflows.
