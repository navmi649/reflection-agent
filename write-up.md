# Design Rationale: Deterministic Reflection Agent

## Why These Questions

The central design challenge wasn't finding smart questions — it was finding questions an employee at 7pm, tired and half-checked-out, would actually answer *honestly* rather than clicking through to finish. Every question was tested against this constraint.

**The weather opener** (Axis 1) came from this constraint directly. "How was your day?" invites performance. "If today were a weather report" invites metaphor — and metaphor lowers defenses. It also gives me something to interpolate back later ("You said it was stormy — when things got difficult..."), which makes the conversation feel like it's listening rather than surveying.

**The "first move" question** for difficult days (A1_Q_LOW_AGENCY) was designed to surface behavior rather than self-concept. Asking "do you have an internal locus of control?" gives you socially-desirable answers. Asking "what was your first instinct when things broke?" gets you closer to actual behavior. Rotter's original instrument worked similarly — indirect, behavioral, not self-report on a trait.

**The "doing extra to be seen" option** in Axis 2 was the hardest to include and the most important. Organizational citizenship research (Organ, 1988) distinguishes between genuinely discretionary behavior and instrumental prosocial behavior — doing good things for visibility. Most reflection tools would never surface this. I included it because the tree's job is honest self-seeing, not affirmation.

**The "I only thought about them just now, when you asked" option** in Axis 3 was also deliberate. Perspective-taking (Batson, 2011) has to be active to matter. If the employee only noticed the end recipient because a question named it, that's useful data — the tree should reflect it back without shame.

---

## How I Designed the Branching

**The funnel structure per axis:** Each axis opens with a broad, non-diagnostic question (weather, energy direction, whose experience) that routes to a more precise follow-up. This serves two purposes: it warms the employee up before asking the harder question, and it makes the branching feel conversational rather than clinical.

**The rescue arc in Axis 1:** After external-leaning reflections, the tree doesn't end the axis — it routes to A1_Q_CHOICE, which asks the employee to find a single small moment of agency. This is the most important structural decision in the whole tree. The psychology behind it: even people with strong external locus can locate agency in retrospect when specifically prompted with concrete behavioral terms ("did you choose how you spoke to someone?"). The arc moves from diagnosis to micro-reframe without moralizing.

**The wildcard route in Axis 3:** The `answer=*` pattern in A3_D2_TEAM (sending any team-awareness answer to the altrocentric reflection) was intentional. If someone is already thinking at the team level when asked whose experience comes to mind, the precise sub-answer matters less — the signal is clear. This avoids over-branching for axes where one strong signal is sufficient.

**Trade-offs I made:**
- *Depth vs. length:* Each axis has 2-3 question nodes max. I could have gone deeper (more branches, more granularity) but the 7pm employee needs a session that feels light. I chose fewer, sharper questions over comprehensive coverage.
- *Axis 2 is the thinnest:* Entitlement is socially toxic to acknowledge, so the branching has to work harder to surface it indirectly. I'm not fully satisfied with the Axis 2 questions — they're the least behaviorally grounded. With more time, I'd add a "time log" question: "Think about the last 30 minutes of your day. What were you doing?" which surfaces entitlement more reliably than asking about feelings.
- *No shame branches:* Every external/entitlement/selfcentric path ends in a reflection that accepts the experience as real before naming the cost. This was a constraint I set for myself early. The wise-colleague tone means never responding to an honest answer with a lecture.

---

## Psychological Sources

- **Rotter (1954)**: Locus of Control. Core construct for Axis 1. I specifically borrowed his behavioral framing — the original I-E scale measured locus through concrete scenario choices, not self-report. My questions follow this pattern.
- **Dweck (2006)**: Growth Mindset. Influenced the framing of the agency rescue arc — the idea that noticing one small moment of agency is the beginning of a learnable pattern, not a character trait you either have or don't.
- **Campbell et al. (2004)**: Psychological Entitlement Scale. The construct of entitlement as invisible to the holder — people high on this scale genuinely believe they deserve more, not that they're being unfair — shaped how I wrote Axis 2. The questions have to make the ledger *visible* without accusing.
- **Organ (1988)**: Organizational Citizenship Behavior. The distinction between in-role performance and discretionary prosocial behavior is the entire frame for Axis 2. OCB is voluntary; asking whether someone did something "not required" is a direct operationalization.
- **Maslow (1969)**: The Z Theory / self-transcendence paper. The often-dropped peak of the hierarchy informed Axis 3's culminating reflections — specifically the idea that self-transcendence isn't self-erasure, it's contextualization within something larger. The reflection text tries to honor that nuance: "It doesn't erase your own experience. It contextualizes it."
- **Batson (2011)**: Perspective-taking research. The distinction between sympathy (feeling for) and perspective-taking (imagining the experience of) shaped Axis 3 question design. I wanted to surface whether the employee actively held another's experience, not just noticed them.

---

## What I'd Improve With More Time

1. **Behavioral specificity in Axis 2.** The current questions ask about orientation (what do you *focus* on?) but would be stronger if they asked about behavior in a specific past moment. "Think of the last time you had a win at work. Who did you tell first?" would surface recognition-seeking more reliably than asking about feelings.

2. **Cross-axis interpolation in the summary.** The current summary references each axis independently. The most interesting reflection would connect them: "You said today was stormy (Axis 1), and you stayed mostly in your own experience (Axis 3) — that combination usually means the day felt bigger than it actually was." Building those compound templates is the next layer.

3. **Streak and pattern state.** A single session is a snapshot. The tool becomes meaningfully more valuable with 5+ sessions of data — patterns like "you tend to go external after high-pressure days" are invisible from one session. The tree structure already supports this; it just needs a persistence layer outside the tree itself.

4. **Testing with real tired people.** I tested questions against AI personas (as instructed) but the options I think are too clean — real people at 7pm say things that don't fit neatly into four buckets. A/B testing options against real users would surface which ones feel like "none of these" and which ones make someone pause.
