# English AI-Writing Tells (26 Patterns)

> Distilled from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup) and MIT-licensed `blader/humanizer` v5.0.2.
> Patterns marked ***Weak alone*** should not trigger a rewrite unless paired with other tells in the same passage.

---

## A. Staging instead of stating

1. **Not X, but Y (Negative parallelisms)**
   - Tells: "not just X, but Y", "less X, more Y", "rather than simply", clipped "no guessing", or a denial sentence followed by a correction nobody asked for.
   - Fix: Cut the invented strawman negative; keep genuine corrections or real contrasts.
   - *Before:* It's not just a faster build tool. It's a workflow upgrade that saves hours every week.
   - *After:* The new build tool runs faster and saves hours every week.

2. **One-line closers and dramatic fragments**
   - Tells: "That is the real win", "Let that sink in", "This matters because...", "Overall / Ultimately" wrap-ups, or tiny clipped fragments leading to a moralizing payoff.
   - Fix: End on the concrete event or number. When you cut a generic moral, stop there—don't invent a new moral.
   - *Before:* We cut cold starts in half. No hacks. No workarounds. That's the real win.
   - *After:* We cut cold starts in half without adding workarounds.

3. **Sayings that sound deep**
   - Tells: "at its core", "what really matters", "the deeper issue", "the currency of", "the architecture of".
   - Fix: Say what actually happened unless a metaphor clarifies an unfamiliar concept.

4. **Staged run-up before the point**
   - Tells: "I'm thrilled to announce", "Let's dive in", "Here's the thing", "Honestly?", "The part nobody tells you about?"
   - Fix: Delete the drumroll and open with the point.

5. **Arguing with no one**
   - Tells: "I'm not saying", "don't get me wrong", "some might say", "a tempting approach would be".
   - Fix: Cut imaginary objections; keep real tradeoffs the reader actually faces.

---

## B. Rhythm by rule

6. **Forced triads (Rule of three)**
   - Tells: Compulsive triplets ("connection, collaboration, and community"; "innovative, transformative, and groundbreaking"), or repeating example + imagined benefit + lesson in every paragraph.
   - Fix: Keep only genuinely distinct items.

7. **Repeated sentence openings**
   - Tells: Mechanical repetition ("We checked the logs. We checked the config. We restarted the worker.")
   - Fix: Combine or vary openings unless the repetition is an intentional rhetorical beat.

8. **Dashes as the universal connector** *(Weak alone; Wikipedia notes heavy em-dash use peaked 2022–Sept 2026)*
   - Tells: Multiple em dashes (`—`) or spaced dashes chaining every clause in a sentence.
   - Fix: Replace repetitive dashes with commas, periods, or clear conjunctions. Keep dashes in numeric ranges (20–25 °C) and intentional dramatic pauses.

9. **Stacked qualifiers** *(Weak alone)*
   - Tells: "could potentially", "might arguably suggest".
   - Fix: Collapse redundant hedges while preserving the true degree of uncertainty.

10. **Hyphenated pairs everywhere** *(Weak alone)*
    - Tells: Over-stuffed pre-modifiers ("a well-documented, future-proofed process").
    - Fix: Unpack into natural predicate phrasing where clearer; keep standard compounds.

11. **Passive voice and missing subjects** *(Weak alone)*
    - Tells: "An error was made on our end and a refund was issued."
    - Fix: Name the actor when it clarifies responsibility ("Sorry, we charged you twice. We refunded the extra charge today.").

---

## C. Inflation and borrowed authority

12. **Overused AI vocabulary** *(Weak alone)*
    - Tells (clusters of): `additionally`, `beacon`, `crucial`, `delve`, `enduring`, `foster`, `intricate`, `landscape`, `meaningful`, `pivotal`, `quietly`, `realm`, `robust`, `showcase`, `tapestry`, `testament`, `underscore`, `watershed`.
    - Fix: Replace vague praise with concrete specifics. A single literal use ("turned the key quietly") is completely fine.

13. **Inflated significance**
    - Tells: Turning an ordinary product tweak or historical fact into a "pivotal milestone", "watershed moment", or sweeping trend; stock "Challenges & Future Outlook" sections; invented stranger reactions ("You feel it on a Tuesday afternoon...").
    - Fix: State the concrete result and stop.

14. **Vague connection or association**
    - Tells: "associated with", "connected to", "linked to" when the exact relationship is known.
    - Fix: Name the exact relationship ("He co-founded Acme Corp in 2021").

15. **Shallow `-ing` participial analyses**
    - Tells: ", highlighting...", ", underscoring...", ", reflecting...", ", symbolizing...", ", showcasing..." tacked onto the end of a factual sentence.
    - Fix: Cut the empty commentary; keep only a real, verifiable consequence.

16. **Sales & travel-brochure language**
    - Tells: "breathtaking", "nestled in the heart of", "groundbreaking", "must-visit", "seamless", "unmatched experience".
    - Fix: Describe what is actually there.

17. **Borrowed authority**
    - Tells: "Industry experts say...", "Observers note...", vague lists of prestige outlets substituting for evidence.
    - Fix: Name the actual source and claim, or rely on the concrete evidence already in the paragraph.

18. **Avoiding simple `is`, `are`, and `has` (copulative avoidance)**
    - Tells: "serves as", "stands as", "boasts", "features" used merely to dodge plain verbs.
    - Fix: Use `is`, `are`, `has` unless the verb carries literal meaning.

---

## D. Formatting by rule

19. **Bold as decoration & redundant labeled bullets**
    - Tells: Bolding random nouns in prose; `- **Search:** Search now checks invoice numbers.`
    - Fix: Turn redundant labeled lists into clean prose; keep bolding only for scannable steps, warnings, or true comparison keys.

20. **Decorative headings & emoji bullets**
    - Tells: `## 🚀 All Six Options, On One Screen` or an emoji before every subheading/bullet.
    - Fix: Plain, informative sentence-case headings; remove decorative emojis unless they match the platform/voice.

21. **Curly vs. straight quotation marks** *(Weak alone)*
    - Follow the target publication format; never alter punctuation inside direct quotes.

---

## E. Leftovers from chat and drafting

22. **Chatbot residue**
    - Tells: "Great question!", "You're absolutely right", "Sure, here is...", "I hope this helps!", "Let me know if you'd like a deeper dive."
    - Fix: Delete completely in standalone text.

23. **Knowledge-limit disclaimers & unsupported guesses**
    - Tells: "As of my last update...", "Information is not publicly available, suggesting she prefers a low profile."
    - Fix: Remove model-cutoff chatter; never infer motive from missing data.

24. **Heading repeated in the first sentence**
    - Tells: `## Uptime` followed by `Uptime is critical.`
    - Fix: Start immediately with the substance.

25. **Writing about the document instead of its subject** *(Weak alone)*
    - Tells: "The table below compares...", "Compiled from vendor pages...", "This section explores..."
    - Fix: State the facts directly; keep methodology only when needed for reproducibility.

---

## F. Writing for the wrong reader

26. **Re-explaining what the reader already knows**
    - Tells: Repeating shared context or prompt premises before giving the answer ("As you know, we agreed that...").
    - Fix: Lead with the answer or decision; keep only the evidence or next steps the reader needs.
