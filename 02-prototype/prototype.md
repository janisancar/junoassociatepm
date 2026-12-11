# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://janisancar.github.io/junoassociatepm/02-prototype/juno-prototype.html

The prototype is a single self-contained HTML file, [`juno-prototype.html`](juno-prototype.html), served through GitHub Pages. If the link doesn't open, GitHub Pages isn't turned on yet. Download the file from this folder and open it in any browser.

_____

## What it demonstrates

How customer feedback becomes backlog priorities. Juno groups what customers said into themes, matches each theme to a ticket and scores it, and shows the backlog ranking before and after. The product manager accepts or rejects each recommendation and watches the ranking update. It tests whether a PM can answer "why is this ranked first?" from the screen alone, without having to read everything at once.

The screen is split into four views, so the PM sees one kind of information at a time:
- **Review:** The week's recommendations as rows in a table, with type, evidence and decision columns. A summary above the table gives the count, the mix (move up, keep, new ticket) and how many are reviewed. Selecting a row opens its details. The backlog ranking sits beside the table, showing the order now and the order if the PM follows Juno.
- **Customer themes:** A table of themes with trend, number of different clients, and how many plan reviewers and applicants raised each one. Each theme links to the recommendation it led to.
- **Open items:** Juno's questions for the PM and the things it flagged.
- **About Juno:** What Juno is allowed to do and what it remembers.

What a recommendation's details show:
- **Feedback to theme to ticket:** The quotes behind the recommendation, who raised it, and the ticket it maps to.
- **How the priority is built:** The score broken into mentions, target persona, recency and ticket fit, with the weights shown, plus a separate confidence level and the reason for it.
- **Tradeoff:** What accepting the recommendation costs and which tickets it pushes down.

It follows the skill file (`01-prompting/skill-file.md`):
- **Cites the client and the interview:** Every quote shows an anonymized client ID, the interview number, the role and the date.
- **Extra weight for several different clients:** Counts use different clients, not repeat mentions, and the score's mentions part reflects that.
- **Flags ambiguity:** Every recommendation carries an open question, marked in red on its row and shown first in its details.
- **Emphasizes what's missing from the backlog:** Things several clients raised that no ticket covers get their own recommendation, marked "Not in the backlog or roadmap", with the reasoning.
- **Insights database:** The Customer themes view has the same fields every week and can be copied as JSON for Confluence and Jira.

It follows the PRD and agent control panel (`03-harness-prd/prd.md`, `04-agentic-workflows/agent-control-panel.md`):
- **Defends every call:** Each recommendation carries quotes, counts and a tradeoff.
- **Persona tracking and memory:** Plan reviewers are the target persona. Their quotes are marked, target persona has its own 25% weight in the score, and the About Juno view shows what Juno remembers and the two-month keep-or-drop check.
- **Permissions:** Read and draft are automatic, write needs the PM's confirmation, and send is blocked. Accepting a recommendation only creates a draft Jira change, which the PM confirms separately.
- **Confidence rules:** Each recommendation shows its rule: fewer than 5 clients are always surfaced, 1 client is set aside, 10 or more are eligible for a change (the PM still confirms). The control panel has no rule for 5 to 9 clients, and the prototype says so.
- **Failure behavior and stop conditions:** The Open items view flags feedback that can't be matched, with the reason, and Juno pauses on a ticket it has asked about twice.
- **Structured outputs:** Suggestions for mis-prioritized work, plus unclear tickets and tickets not tied to any customer need, listed in the Open items view.
- **Incremental updates:** The summary says how many interviews are new this week, and each theme shows its trend. "Ask for an extra pass" is in the About Juno view for when the PM wants one.
- **Deliberate omission:** Backend and system maintenance tickets are ignored, and the Open items view says so.

_____

## Debrief

- **What worked:** _To confirm after you click through it._ The design intent is that the PM sees one row per recommendation and opens the evidence only when they need it, so the weekly review reads as a short list with the reasoning one click away. Check whether that holds up when you review the four sample recommendations.
- **What broke / felt like a toy:** It runs on made-up data, with no connection to real transcripts or Jira. "Ask Juno" and "Ask for an extra pass" return sample replies, not real answers. The Jira write is simulated. Decisions reset when the page reloads, and nothing is remembered between weeks.
- **What I'd change next pass:** Connect it to real transcripts and backlog tickets, and call the Claude API to generate the recommendations and the follow-up answers. Add memory, so Juno remembers past decisions and which personas said what. Show how a recommendation changed since last week, and add a way to tell Juno why a rejection happened, so the next run learns from it.
