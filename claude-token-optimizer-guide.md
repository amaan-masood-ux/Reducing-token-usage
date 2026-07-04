# The Claude Token Optimizer Guide

**How to get the same quality answers from Claude while using fewer tokens — with real before/after examples.**

Claude, like every large language model, charges by the token. A token is a small chunk of text — roughly a word, part of a word, or a punctuation mark. Every prompt you send (input tokens) and every reply Claude generates (output tokens) counts toward your usage. If you use Claude for coding, SEO, research, or content work on a regular basis, small habits compound into real savings — in both cost and response speed.

This guide is a practical checklist, not a theory lesson. Each technique below includes a real before/after example with estimated token counts, so you can see the effect rather than just take it on faith.

> **Token estimates in this guide** use the common ~4-characters-per-token approximation for English text. Actual counts vary by model and content — use [Anthropic's count_tokens API](https://docs.claude.com/en/api/messages-count-tokens) if you need exact numbers.

---

## 1. Give precise instructions, not open-ended ones

Vague, all-encompassing requests invite long, unfocused responses. Naming the specific thing you want gives Claude a target to aim for — and a natural stopping point.

| | Prompt | Est. tokens |
|---|---|---|
| ❌ Before | "Analyze everything about this website and tell me every possible issue." | ~16 |
| ✅ After | "Identify the top five technical SEO issues affecting indexability." | ~14 |

The input cost barely moved — but the *output* is where this really pays off. "Everything" and "every possible" have no ceiling, so Claude has no signal to stop expanding. A bounded ask produces a bounded answer.

## 2. Name the output format you want

If you only need a table or a list, say so up front. Claude won't spend tokens on an intro paragraph, a restatement of your question, or a closing summary if you've already told it what shape the answer should take.

```
Return the result as a markdown table with columns: Issue, Impact, Recommendation.
```

## 3. Don't re-paste context you've already given

Many people re-paste the same background — a codebase, a brand brief, a dataset — into every message. If you're in the same conversation, Claude already has it. Reference it ("using the file from earlier") instead of resending it. If you're starting a new conversation, send the context once and keep working there rather than starting over each time.

## 4. Put a number on the length you want

This is the single highest-leverage habit on this list, because it caps *output* tokens — usually the more expensive side of the ledger (output tokens are billed at a higher per-token rate than input on every current Claude model).

- "Maximum 200 words"
- "Three recommendations only"
- "One paragraph"
- "Five bullet points, one line each"

## 5. Break large documents into sections

Uploading an entire 100-page document and asking for "a full analysis" tends to produce a shallow, generic response — the model has to spread its attention across everything at once. Splitting the document into logical sections (chapters, topics, date ranges) and asking targeted questions per section usually gets you:

- Lower token usage per request
- More accurate, more specific answers
- Easier output to review and act on

## 6. Strip data down to what's relevant before you send it

Before pasting logs, exported code, or spreadsheets:

- Remove duplicate rows or repeated log lines
- Delete sections unrelated to your question
- Keep only the columns or functions actually in scope

Every extra character is a token you're paying to send *and* a token Claude has to read before it can even start answering.

## 7. Build reusable prompt templates

Instead of re-writing a prompt from scratch every time, save a short template for repeat tasks:

```
Audit this page for technical SEO. Return: Issue, Impact, Fix, Priority.
```

A standardized template is shorter than an improvised one, and it produces more consistent output — which means less back-and-forth clarifying what you meant.

## 8. Split big asks into follow-up steps

A single mega-prompt that asks for an audit, a fix, an implementation plan, and examples all at once forces Claude to generate all of it regardless of whether you need every part. Break it up:

1. Generate the audit.
2. Ask for fixes on the specific issues you care about.
3. Ask for implementation only where needed.
4. Ask for examples only if the explanation wasn't enough.

You'll often use *fewer total tokens* this way, because you stop paying for sections you decide you don't need after seeing step one.

## 9. Tell Claude when you don't want the preamble

If you only want the answer:

- "No introduction."
- "No summary."
- "Return only the final output."
- "Don't explain your reasoning."

This is a direct, no-cost way to trim boilerplate off every response.

## 10. Structure your input instead of writing paragraphs

Long, narrative prompts are harder to parse precisely and often bury the actual ask. Structured input is both shorter and clearer:

```
Website: https://example.com
Goal: Improve indexability
Issues: 404 pages, soft 404s, duplicate canonicals
Output: Priority table with recommendations
```

---

## A combined before/after

Here's what stacking a few of these techniques looks like on a real prompt:

**Before** (~46 tokens, and an output with no ceiling):
> "I would like you to please kindly explain in as much detail as possible how prompt caching works, and make sure you cover every single edge case and give me a really really thorough answer."

**After** (~18 tokens, output capped):
> "Explain how prompt caching works in one paragraph, then list two edge cases."

Roughly 60% fewer input tokens — and because the output is now bounded, the response itself comes in dramatically shorter too. That's the real lever: input savings are nice, but capping the output is usually where the bulk of the cost reduction lives.

---

## Quick checklist before you hit send

- [ ] Did I name the specific thing I want, not "everything" or "every possible X"?
- [ ] Did I specify the output format (table, list, JSON, paragraph)?
- [ ] Did I put a number on the length (words, bullets, sentences)?
- [ ] Am I re-pasting context Claude already has in this conversation?
- [ ] If this is a large document, should I be asking about one section instead of all of it?
- [ ] Did I strip out irrelevant data before pasting logs/code/exports?
- [ ] Do I actually need everything I'm asking for in one shot, or could this be two smaller asks?

---

*Found this useful? Feel free to fork it, share it, or open a PR with techniques you've found that work.*
