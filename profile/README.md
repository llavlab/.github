<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/llavlab/.github/main/profile/assets/banner-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/llavlab/.github/main/profile/assets/banner-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/llavlab/.github/main/profile/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/llavlab/.github/main/profile/assets/banner.svg" alt="LLav Lab, the lla ecosystem. One personal agent, three open building blocks. llachat: the personal agent you talk to, invite-only test. llav decides: a probability for every question (open 4B; llav Pro coming soon). llavRAG finds the evidence across your documents (open source, Apache-2.0). llav-memory remembers each user; updates, forgets, deletes (coming soon in December)." width="100%">
  </picture>
</p>

**LLav Lab** builds the **lla ecosystem**: the judgment, evidence and memory that personal agents need, private and
trustworthy.

### Why we build it

Personal agents are becoming the entry point to everything people do online. They will read for us, decide with us
and remember for us. To be trusted with that, an agent needs three things a chatbot does not have:

- **Judgment it can measure.** llav models return decisions with a probability for each question, so an agent acts on
  its own only when it is confident and asks a person when it is not.
- **Evidence it can show.** llavRAG finds what an answer rests on, follows it from document to document, and logs
  every judgment for review.
- **Memory that people control.** llav-memory remembers each person, keeps facts current, forgets, and truly deletes
  on request.

These pieces run on your own machine, and they are open source, so anyone can check how they work and use each one on
its own. llachat is the agent we are building on top of them.

### Products

| | what it is | status |
|---|---|---|
| **llachat** | The personal agent you talk to, which we are building on llav, llavRAG and llav-memory. | invite-only test · [llachat.com](https://llachat.com) |
| **llav** | Decision models. They return decisions with a probability for each question, so software acts only when it is confident. | open llav 4B, Apache-2.0 · llav Pro, our flagship decision model (managed API, waitlist) |
| **llavRAG** | Open-source evidence retrieval. It follows the evidence over rounds, with each passage judged by llav with a probability you can audit, on your own machine. | open source, Apache-2.0 |
| **llav-memory** | Open-source long-term memory for agents. It remembers each user, updates and forgets, truly deletes on request, and runs locally. | Coming soon in December |

### Open source

| | what | licence |
|---|---|---|
| [**llavlab/llavrag**](https://github.com/llavlab/llavrag) | llavRAG: local evidence search over your documents, as a command line, a Python API, an MCP server and an Agent Skill | Apache-2.0 |
| [**llavlab/llav**](https://github.com/llavlab/llav) | llav decision models: how llav 4B decides, results, the v0.4 research snapshot | Apache-2.0 |
| [**llavapp/llav-4b**](https://huggingface.co/llavapp/llav-4b) | the open llav 4B weights and model card, on Hugging Face | Apache-2.0 |
| **llav-memory** | long-term memory for agents | Coming soon in December |

The method behind llavRAG and llav 4B, with its held-out evaluation and limitations, is in the paper:
[*llavRAG: Evidence-Conditioned Multi-Hop Retrieval with an Open 4B Decision Model*](https://llav.app/llavrag#paper).

### Get involved

- **Try it and tell us where it falls short.** Bugs, questions and ideas go to the issues of
  [llavrag](https://github.com/llavlab/llavrag/issues) or [llav](https://github.com/llavlab/llav/issues).
  Pull requests are welcome; for larger changes, open an issue first.
- **Security.** Please report vulnerabilities privately, never in a public issue: use **Report a vulnerability** on
  the repository's **Security** tab, or email [llachat.co@gmail.com](mailto:llachat.co@gmail.com).
- **Everything else:** [llachat.co@gmail.com](mailto:llachat.co@gmail.com) · [llav.app](https://llav.app)

### The long view

[Web A.0](https://weba0.com): an internet where AI agents act on our behalf as accountable, first-class participants.
lla is our part of it: agents whose judgment, evidence and memory people can check.

---

<p align="center"><sub><b>LLav Lab</b> · <a href="https://llav.app">llav.app</a> · <a href="https://github.com/llavlab">github.com/llavlab</a> · <a href="https://huggingface.co/llavapp">huggingface.co/llavapp</a> · <a href="mailto:llachat.co@gmail.com">llachat.co@gmail.com</a></sub></p>
