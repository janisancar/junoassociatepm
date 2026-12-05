# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://janisancar.github.io/junoassociatepm/02-prototype/juno-prototype.html

The prototype is a single self-contained HTML file, [`juno-prototype.html`](juno-prototype.html), served through GitHub Pages. If the link doesn't open, GitHub Pages isn't turned on yet. Download the file from this folder and open it in any browser.

_____

## What it demonstrates

How customer feedback becomes backlog priorities, in three visible steps. Juno groups what customers said into themes, matches each theme to a ticket and scores it, and shows the backlog ranking before and after. The product manager accepts or rejects each recommendation and watches the ranking update. It tests whether a PM can answer "why is this ranked first?" from the screen alone.

What the screen makes visible:
- **Feedback to theme to ticket:** A themes row shows trend and who raised each theme (plan reviewers or applicants). Selecting a theme shows the recommendation it led to.
- **How the priority is built:** Each card breaks the score into mentions, target persona, recency and ticket fit, with the weights shown, plus a separate confidence level and the reason for it.
- **Backlog before and after:** A live panel shows the ranking now and if the PM follows Juno, with moved tickets marked and rejected suggestions left out.

It follows the skill file (`01-prompting/skill-file.md`):
- **Cites the client and the interview:** Every quote shows an anonymized client ID, the interview number and the date.
- **Extra weight for several different clients:** Counts use different clients, not repeat mentions, and the score's mentions part reflects that.
- **Flags ambiguity:** Every recommendation has an "Ambiguity flagged" line.
- **Emphasizes what's missing from the backlog:** Things several clients raised that no ticket covers get their own recommendation, marked "Missing from backlog and roadmap", with the reasoning.
- **Insights database:** A table with the same fields every week, copyable as JSON for Confluence and Jira.

It follows the PRD and agent control panel (`03-harness-prd/prd.md`, `04-agentic-workflows/agent-control-panel.md`):
- **Defends every call:** Each recommendation carries quotes, counts and a tradeoff.
- **Persona tracking and memory:** Plan reviewers are the target persona. Their quotes are marked, target persona has its own 25% weight in the score, and a "What Juno remembers" panel shows who said what and the two-month keep-or-drop check.
- **Permissions:** Read and draft are automatic, write needs the PM's confirmation, and send is blocked. Accepting a recommendation only creates a draft Jira change.
- **Confidence rules:** Each theme and recommendation shows its rule: fewer than 5 clients are always surfaced, 1 client is set aside, 10 or more are eligible for a change (the PM still confirms).
- **Failure behavior and stop conditions:** Feedback that can't be matched is flagged with the reason, and Juno pauses on a ticket it has asked about twice.
- **Structured outputs:** Suggestions for mis-prioritized work, plus lists of unclear tickets and tickets not tied to any customer need.
- **Incremental updates:** The header and each theme show what came from this week's new interviews. "Ask for an extra pass" is there for when the PM wants one.
- **Deliberate omission:** Backend and system maintenance tickets are ignored, and the screen says so.

_____

## Debrief

- **What worked:** _To confirm after you click through it._ The design intent is that the evidence, ticket and tradeoff sit together on one card, so the PM doesn't have to hunt for the reasoning before deciding. Check whether that holds up when you review the four sample recommendations.
- **What broke / felt like a toy:** It runs on made-up data, with no connection to real transcripts or Jira. "Ask Juno why" returns a placeholder reply, not a real answer. The Jira write is simulated. Decisions reset when the page reloads, and nothing is remembered between weeks.
- **What I'd change next pass:** Connect it to real transcripts and backlog tickets, and call the Claude API to generate the recommendations and the follow-up answers. Add memory, so Juno remembers past decisions and which personas said what. Show how a recommendation changed since last week, and add a way to tell Juno why a rejection happened, so the next run learns from it.
