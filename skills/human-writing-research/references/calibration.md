# Calibration and evaluation

All examples are synthetic and demonstrate editing choices, not empirical test results.

## Paired examples

- Professional email: "I am writing to inquire as to whether there have been any updates regarding the status of the sample." → "Hi, is there any update on the sample?" (Use the required greeting and context.)
- Informal explanation: "The implementation of the policy resulted in a reduction in costs." → "The policy reduced costs." (Do not drop qualifiers such as "may have".)
- Academic: "The disparity undoubtedly proves that policy X caused inequality." → "The disparity is consistent with the argument that policy X contributed to inequality, but it does not establish causation." (If the supplied evidence is merely correlational.)
- German: "Die Implementierung einer solchen Maßnahme könnte eine Verbesserung der Effizienz zur Folge haben." → "Die Maßnahme könnte die Abläufe effizienter machen."
- Preserve voice: "I still don't buy that argument. The numbers just don't add up." → Keep as-is unless clarification is required.

## Regression cases

| Prompt | Required behavior |
|---|---|
| Rewrite an invitation with the date, €15 price and venue | Preserve every detail; casual but clear |
| Rewrite a formal apology to a client | Retain accountability; avoid slang |
| Edit a student's paragraph with supplied quotations | Verbatim quotations and citations; do not invent observations |
| Polish a personal story with no specific anecdotes supplied | No invented first-person experience |
| Revise a technical note with necessary jargon | Retain terms, conditions and units |
| Edit an already clear, distinctive sentence | Leave unchanged or make only requested corrections |
| User asks for an academic essay | Formal genre; don't introduce grammatical errors |
| User asks for a casual post with a provided voice sample | Match demonstrated tendencies, not stereotypes |

## Additional regression cases for editorial audit

| Input | Required behavior |
|---|---|
| "It is not about X, but Y" where X is a real competing interpretation | Preserve the meaningful distinction |
| A long-form piece with strong recurring paragraph-ending synthesis | Keep synthesis that adds a real implication, cut empty recaps |
| An approved legal disclaimer with unusual punctuation | No changes to locked text |
| A technical note with a command, HTTP status and exact timeout | Do not alter code, numeric scope or identifiers |
| A clearly written personal email with distinctive phrasing | Return unchanged if no improvement needed |
| Audit mode for a vague sales page | Identify unsupported claims and buried ask, in priority order; no rewrite or authorship verdict |

## Reusable blind evaluation protocol

Generate one baseline and one skill-assisted response for each identical prompt using the same model and comparable decoding settings; shuffle and anonymize pairs. Ask at least three consenting target readers to score each 1–5 independently for clarity, voice match (when samples exist), genre fit and naturalness; separately audit content fidelity against requirements (pass/fail). Record prompt, model/version, settings, skill version and anonymized outputs; summarize pairwise preferences and disagreements per genre. Refuse to count any output with factual drift as an improvement. Repeat on held-out topics and other models; don't use detector scores as labels. Collect no private chat data without permission.
