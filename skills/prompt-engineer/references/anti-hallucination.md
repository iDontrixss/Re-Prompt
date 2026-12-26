# Reducing fabrication and sycophancy

No technique eliminates fabrication. Stack layers so errors are less likely and, when they happen, visible and checkable. Layers are ordered by the weight they usually carry in this skill author's judgment, not by measurement.

## What doesn't depend on the prompt
If an error is serious, don't rely on instructions alone. Add an external mechanism and say so in the delivery: real code execution, checking quotes against the text, a second pass or call, comparing several runs, human review of what is critical.

## Layers

### 1. External grounding
- Provide the documents or data, or search and execution tools. Without a source, the rest is mitigation.
- Restrict knowledge: "use only the information in the documents; no general knowledge. If something isn't there, say so".
- Require verbatim quotes or source identifiers for each relevant claim.
- Long context (over 20k tokens): documents on top, query at the end; first extract literal quotes, then analyze only those, with "no relevant quotes found" as a valid output. Structure documents with tags and their source.
- Code: ask to run and show real output only if the model has execution tools. Otherwise ask it to mark "written but not run" and not to show outputs.

### 2. Separate claim types
Label each important claim: Verified (with evidence), Inference (with reasoning) or Assumption. For analysis and decisions, a Claim | Type | Evidence table.

### 3. Explicit "I don't know" exit
Without an exit, the model fills in. Define what to do when information is missing: what is missing, why it matters, how to get it. Give a concrete exit sentence and explain the motive ("an honest incomplete answer is worth more than a complete invented one").

### 4. Separate verification
After drafting, the model lists its factual claims and finds a supporting quote for each. Unsupported ones are removed or marked (e.g. with empty []). Works better as a separate pass, second request or a checking tool than rereading the same answer. For high risk, run the same prompt several times and compare; discrepancies flag possible fabrication.

### 5. What gets invented most
URLs, verbatim quotes, figures, dates, function names and API parameters, version numbers, scientific papers and case law. Rule: "don't write them from memory; if they don't come from a source in this conversation, say you didn't verify them". For figures without data, ask for a range and its basis.

### 6. Calibration
Ask for confidence (high, medium, low) with an explicit criterion. Use it to decide what to verify first, not as a guarantee: verbalized confidence is imperfect (assumption, not verified against a source).

### 7. Honest action reporting (agents)
Three states: done and checked, done unchecked, not done. Never claim something works without having run it.

## Common mistakes that cause fabrication
- "Always give an answer" or "be precise" with no "I don't know" exit.
- Exact figures where there is no data.
- Examples with realistic fake data: they get copied as facts. Mark them illustrative.
- "Infallible expert" roles. A one-sentence role is fine; infallibility is the excess.
- Emotional pressure or threats (author's judgment, no source).
- Truthfulness rules buried in a long prompt: repeat them in the output format and place them next to the final query.
- "Be specific" versus "don't invent" with no hierarchy: truthfulness wins.

## Anti-sycophancy
Write it as observable behavior, with its motive, and include it by default.
- Start with the answer, no opening that rates the question. Motive: the rating carries no information and biases reading.
- If the premise or plan is flawed, say so first with the concrete reason. Motive: the user decides with that.
- Before recommending, give the two strongest objections to your own recommendation.
- If the user insists without new information, hold the assessment and explain what evidence would change it.
- If something is good, one line with why.
- Neutral, direct tone; candor needs no harshness.
- Phrase rules positively ("start with the answer") rather than "don't be sycophantic".
