---
title: "Notes from Prof. Elizabeth Churchill's Talk on Human-Centered AI"
summary: How much should we hand over to AI, and how do we keep hold of what matters? Notes from a talk at NUS on people and AI working well together.
date: 2026-12-01

authors:
  - me

tags:
  - Human-Centered AI
  - Human-AI Interaction
  - AI Agents
  - Trust
  - AI Safety

# Cover image: shown under the title and on the blog card.
image:
  filename: featured.jpeg
  alt_text: "The speaker holding up a tote bag that reads: I didn't design this; nothing you can say will hurt my feelings."

# Publish only the resized slide images, not the original photos. Exception: featured.jpg is
# published as is, because the theme uses it for social previews. Its metadata has been stripped.
build:
  publishResources: false
---

*How much should we hand over to AI, and how do we keep hold of what matters?*

Prof. Elizabeth Churchill gave a talk on 24 November 2026, during her week-long visit to NUS. She is [Professor and founding Department Chair of Human-Computer Interaction at MBZUAI](https://mbzuai.ac.ae/study/faculty/elizabeth-churchill/) in Abu Dhabi, UAE. She spoke about human-centered AI and how people and AI can work well together. These are my notes from the talk.

You can [watch the full talk on YouTube](https://www.youtube.com/watch?v=ypxNLdXbEkY). Thanks to Praveen Sasikumar for recording the talk and sharing the video.

*Disclaimer: This post was written with assistance from AI, based on draft notes I took during the talk.*

---


## Levels of automation: who holds authority?

As AI does more, control moves from you to the machine. She showed five levels:

1. **You do it.** You write the email yourself.
2. **It suggests.** Autocomplete offers the next words.
3. **You approve.** It drafts, you press send.
4. **It acts, then tells you.** It reschedules and sends a note.
5. **It acts silently.** Your spam filter quietly decides.

The levels are based on Sheridan and Verplank (1978) and Parasuraman, Sheridan and Wickens (2000).

![Slide showing five levels of automation, from the person doing the task to the system acting silently](levels-of-automation.jpg "Slide: Levels of automation, who holds authority?")

---

## Memory and scaffolding

She talked about the hippocampus, the part of the brain that turns short-term memories into long-term ones and helps us find our way. She also mentioned the memory palace, the technique of remembering things by placing them in an imagined, familiar space.

Her point: **AI systems should scaffold you.** They should help you do the things you already do, but do them better.

---

## Substitute, scaffold or stretch

AI can help people in three ways, and each one leads to a different result:

| Mode | What AI does | What the human does | Result |
|---|---|---|---|
| **Substitute** | Does the task | Watches | Skill decays |
| **Scaffold** | Supports | Does the task | Skill grows |
| **Stretch** | Raises the ceiling | Goes further | Capability extends |

![Slide comparing three ways AI can help people: substitute, scaffold and stretch](substitute-scaffold-stretch.jpg "Slide: Substitute, Scaffold, Stretch")

---

## Five design questions for delegated autonomy

When we let AI act for us, every design should answer five questions:

1. **Do.** What can it do on its own?
2. **Tell.** What will it tell me about what it did?
3. **Ask.** When must it check with me first?
4. **Challenge.** How can I push back on a decision?
5. **Stop.** How do I take back control?

The questions draw on mixed-initiative interaction (Horvitz, 1999) and coactive design (Bradshaw et al., 2013).

![Slide listing five design questions for delegated autonomy: do, tell, ask, challenge and stop](five-design-questions.jpg "Slide: Five design questions for delegated autonomy")

---

## Chatbots and trust

Conversation with machines is not new. Joseph Weizenbaum built **ELIZA**, the first chatbot, at MIT in the 1960s.


She described **trust** as a dynamic and asymmetric process. It is built slowly from experience, drops fast after a failure, and then recovers slowly and only partly.

![Slide with a chart of trust rising slowly, falling sharply at a failure, and recovering slowly and partially](trust.jpg "Slide: Trust, a dynamic and asymmetric process")

---

## Who is responsible?

She mentioned [*AI Gone Wild*](https://www.netflix.com/title/82772145), a Netflix Instadocs documentary, which leads to a hard question. When AI goes wrong, who should take the blame: the companies, or policymakers and enforcement?

Having a person watch over everything is not a full answer, because a person can only watch over so much. **The human span of control is finite.**

---

## Guardrails: designing safety boundaries

AI agents stay safe through layers of imperfect barriers. Three principles shape them:

- **Least privilege.** Give the agent only the authority it needs for the task.
- **Defense in depth.** Use many layers, because each layer is imperfect.
- **Legible boundaries.** Limits must be enforceable and tied to escalation.

The layers around an agent, from the inside out:

1. Permissions
2. Sandbox
3. Budgets and limits
4. Circuit breakers
5. Escalation and audit

This part is based on Saltzer and Schroeder (1975) and Reason (2000).

![Slide on guardrails, showing the layers of safety boundaries around an AI agent](guardrails.jpg "Slide: Guardrails, designing safety boundaries")

---

## Open questions for human-centered AI

She shared six questions that are still open:

1. **Skill trajectories.** What does many years of AI use do to our expertise?
2. **Affective dependence.** When does warmth from AI help, and when does it harm?
3. **Trust repair.** How should agents recover after serious failures?
4. **Group dynamics.** What changes when people and agents share tasks?
5. **Culture.** Do delegation norms and trust differ across Singapore, the UAE and elsewhere?
6. **Measurement.** How do we assess human agency in long-horizon agentic work?

![Slide listing six open questions for human-centered AI](open-questions.jpg "Slide: Open questions for human-centered AI")

---

## Priority research questions

She closed with key research questions across different areas of AI:

| Area | Question |
|---|---|
| **Embodied AI** | Who is liable when a robot's action harms someone? |
| **Human-centric AI** | Which rights survive delegation: attention, consent, appeal? |
| **Resource-efficient AI** | Should energy and compute use be disclosed like financial risk? |
| **Cyber security** | How do we audit agents without handing attackers a map? |
| **Agentic AI** | How are permissions and liability assigned to an agent? |
| **AI for science** | How do we credit, check and secure AI-made discoveries? |
| **AI theory** | What can law require if some guarantees are provably impossible? |
| **Quantum computing** | How do we explain and secure decisions that rely on quantum parts? |

![Slide listing priority research questions across eight areas of AI and computing](priority-research-questions.jpg "Slide: Priority research questions as seen through this lens")

---

### References and pointers

- Sheridan and Verplank, *Human and Computer Control of Undersea Teleoperators*, MIT, 1978
- Parasuraman, Sheridan and Wickens, *A Model for Types and Levels of Human Interaction with Automation*, IEEE Transactions on Systems, Man, and Cybernetics, 2000
- Horvitz, *Principles of Mixed-Initiative User Interfaces*, CHI 1999
- Johnson, Bradshaw et al., [*Coactive Design: Designing Support for Interdependence in Joint Activity*](https://doi.org/10.5898/JHRI.3.1.Johnson), Journal of Human-Robot Interaction, 2014
- Saltzer and Schroeder, *The Protection of Information in Computer Systems*, Proceedings of the IEEE, 1975
- Reason, *Human Error: Models and Management*, BMJ, 2000
