# FoundrySoft

**We build AI agents that are still running a year later.**

An AI engineering studio in Chennai, India, working with teams across the US, UK,
Europe, and India. We build production AI: agents, retrieval systems, document
automation, and the evaluation and cost work that decides whether any of it
survives contact with real traffic.

Most of what we do is client work in private repos. What is public here is the
part we think is worth reading.

## Open source agents

Five vertical AI copilots. Each one solves a specific, boring, expensive problem
for a specific trade, and each one runs entirely in your own deployment. No
account, no signup, no SaaS in the middle.

| Repo | What it does | Built for |
|---|---|---|
| [**agent-for-logistics**](https://github.com/FoundrySoftHQ/agent-for-logistics) | Vet a freight carrier in 15 seconds instead of 10 minutes across four tabs | Brokers, 3PLs, small carriers |
| [**agent-for-field-service**](https://github.com/FoundrySoftHQ/agent-for-field-service) | Catches the 30% markup mistaken for 30% margin, a 7 point leak on every job | HVAC, plumbing, electrical, roofing |
| [**agent-for-accounting**](https://github.com/FoundrySoftHQ/agent-for-accounting) | Reconciles a month of bank and ledger CSVs down to the lines needing a decision | Small firms, bookkeepers, fractional CFOs |
| [**agent-for-insurance**](https://github.com/FoundrySoftHQ/agent-for-insurance) | Coverage position with clause citations in 2 minutes, not 45 | Independent adjusters, claims consultants |
| [**agent-for-agencies**](https://github.com/FoundrySoftHQ/agent-for-agencies) | Turns discovery notes into a defensible SOW with the scope traps named | Agency owners and operations leads |

### What they have in common

Every one of them refuses to do something.

The insurance agent will not state a coverage conclusion without citing a clause
from the policy you uploaded. The agency agent will not write a statement of work
without exclusions. The accounting agent will not give tax advice. The logistics
agent shows you the reason behind every red flag, so you can defend the call to
your customer.

That is deliberate. An agent that will confidently answer anything is easy to
build and impossible to trust. The interesting engineering is in the refusals:
what the thing declines to do, and what it insists on showing you first.

## How they are built

[eve](https://eve.dev) for the durable agent loop, the Vercel AI SDK underneath,
Next.js on top. MIT licensed, Node 24 or later.

Each README has a deploy button that puts a copy in your own Vercel project in
about two minutes, or clone it and run `npm run dev`. Nothing leaves your
deployment except the model calls you are paying for.

## Writing

We publish what we learn at [foundrysoft.co/blog](https://foundrysoft.co/blog),
mostly about the parts of AI engineering nobody puts in a demo.

- [Your Agent's Real Unit Cost Is Per Completed Task](https://foundrysoft.co/blog/cost-per-completed-task-agent-economics)
- [Long-Horizon Agents Are Batch Jobs. Build Them Like It.](https://foundrysoft.co/blog/long-horizon-agents-checkpoint-resume)
- [When Not to Build a Multi-Agent System](https://foundrysoft.co/blog/when-not-to-build-multi-agent-system)
- [Why 40% of Agentic AI Projects Get Canceled](https://foundrysoft.co/blog/why-agentic-ai-projects-get-canceled)

Every page on the site also answers as markdown. Append `.md` to any URL, or send
`Accept: text/markdown`, and you get the page without the layout.

## Work with us

We take on a small number of builds at a time, and we will tell you when the
arithmetic does not justify one.

[foundrysoft.co](https://foundrysoft.co) &nbsp;·&nbsp; [What we do](https://foundrysoft.co/services) &nbsp;·&nbsp; [Blog](https://foundrysoft.co/blog)
