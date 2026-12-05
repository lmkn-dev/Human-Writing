# Editorial diagnostic bank

Use only where the draft has a reader-facing problem. These are editorial heuristics, not statistical markers of authorship. Inspect the entire draft, including repeated paragraph shapes, and preserve a legitimate rhetorical device when the genre or samples call for it.

| Severity | Diagnostic | Repair |
|---|---|---|
| Critical | Key ask or answer hidden behind a preamble | Move the ask or finding where the reader expects it. |
| Critical | Claim has no support, evidence is overstated, source is vague | Retain calibrated uncertainty; flag missing support, never invent it. |
| Critical | A technical term changes names across paragraphs | Use the same term consistently; keep identifiers and units exact. |
| Major | Contrast rejects an idea nobody raised | State the actual claim; keep contrasts that resolve a genuine distinction. |
| Major | Closing sentence repeats the paragraph without adding consequence | Cut only the repetition; keep substantive synthesis. |
| Major | Ordinary observation is framed as a breakthrough or profound realization | State the specific observation and its real implication. |
| Major | An introductory sentence announces what the next sentence says | Begin at the point, unless context or suspense serves the genre. |
| Major | Adjectives promise impact but evidence is absent | Replace with supplied concrete facts or a more modest claim. |
| Major | Redundant alternative names or artificial synonym rotation | Repeat the precise term where needed instead of adding ambiguity. |
| Major | Assumes what a hypothetical reader might think, then refutes it | Address a real objection with evidence, or omit the invented debate. |
| Major | Unnecessary restating of context to a recipient who already knows it | Keep the context required to act, remove the rest. |
| Minor | Overuse of symmetrical lists, stacked fragments or identical sentence openings | Combine or split where it improves flow; preserve intentional parallelism. |
| Minor | Punctuation substitutes for a specific logical relation | Select an appropriate conjunction, sentence boundary or punctuation; respect the writer's habits. |
| Minor | Formatting overwhelms the actual content | Remove surplus bold or headings; keep navigation for long or technical content. |
| Minor | Boilerplate assistant wrapper or irrelevant offer | Remove it from the standalone deliverable. |

## Examples (original, synthetic)

- "This isn't simply a budget choice; it's a defining moment for our future." → "We need to decide which costs to prioritize." (Only if that is the supplied meaning; otherwise ask.)
- "The pilot took six days. This underscores the impressive speed of the pilot." → "The pilot took six days."
- "The supplier will potentially possibly deliver by Friday." → "The supplier may deliver by Friday."
- "The first estimate was €500, whereas the updated estimate is €650." → Keep: both sides of the comparison matter.
- "Before we dive into the invoice, here is what you need to know. The due date is 12 December." → "The invoice is due on 12 December."
- "The service returns HTTP 429; the client retries after 60 seconds." → Keep the exact code, unit and sequence.
- "I just don't think it's worth it. I'd rather wait." → Keep if asked only to make it natural.
- "Die Durchführung der Maßnahme trug möglicherweise zu einem Rückgang bei." → "Die Maßnahme könnte zu dem Rückgang beigetragen haben." Keep the uncertainty.

## Final sweep

Check that no new facts or implied promises entered the output, exact terms remain exact, and every changed passage has a real reader-facing benefit. Check the most significant structural patterns again rather than chasing isolated words. Stop once the requested editing goal is achieved.

## Inspiration and attribution

This original diagnostic bank draws on the structure-first editing approach of [blader/humanizer](https://github.com/blader/humanizer) (v4.0.0, MIT), the preserve/conform distinction and prioritized editorial findings of [ameenmo/humanize-skill](https://github.com/ameenmo/humanize-skill) (MIT), and general clarity principles described in [obra/the-elements-of-style](https://github.com/obra/the-elements-of-style). The rules and examples here are independently expressed and adapted to the research edition. Popularity is not evidence of effectiveness. See [research.md](research.md) for empirical foundations.
