---
name: second-read-humanizer
description: "Strip AI tells from any draft, or review existing text and score how machine-written it reads. Use when drafting or editing prose, or when asked to humanize, de-AI, or check whether something sounds like ChatGPT."
---

# Second read humanizer

Applies to prose meant for a human reader: reports, emails, LinkedIn and social posts, concept notes, abstracts, slide text, documentation. Not to code, data, or direct quotation.

The goal is not "sound casual". Most of this writing is formal by nature (a ministerial brief, a research abstract, a technical report), and the failure there is not chattiness. It is generic machine output wearing a suit. A stiff, symmetrical, buzzword-padded document is as much a tell as a chatty one.

Based on Wikipedia's advice page "Signs of AI writing" (WikiProject AI Cleanup), checked against the revision of 17 December 2026. That page is descriptive, not policy, and it changes every few months. Re-check it before trusting the dated lists below.

## Two things to get right before anything else

**Do not launder bad content.** These markers are symptoms. The underlying problems are usually worse than the wording: a claim with no source, an analysis that says nothing, a fabricated citation, a paragraph that could describe any subject. Fixing only the surface makes weak content harder to catch. If the argument is empty, say so instead of producing a cosmetically cleaned version of it.

**Do not accuse.** People are bad at telling AI text from human text. A 2025 study found untrained readers no better than chance; a 2025 study of German theses found 57% recognition of AI texts and 64% of human texts. Only heavy LLM users do well (about 90% caught, 3.3% of human text wrongly flagged). Detectors such as GPTZero and Pangram beat chance but have real error rates, and paraphrasing, spacing changes and new models defeat them. A high detector score proves nothing on its own. Non-native English speakers, professional editors, and anyone writing in a second register trip these markers legitimately. Flag patterns, never authorship.

## Why the tells exist

A language model predicts the most likely continuation, so it regresses to the mean, and preference training makes this worse. Specific, unusual facts are statistically rare; generic, positive, important-sounding description is common. So "invented the first train-coupling device" drifts toward "a revolutionary titan of industry". The text gets **less specific and more emphatic** at the same time: it shouts that the subject matters while the portrait blurs.

That single mechanism explains most of what follows. When in doubt, ask: has this sentence become vaguer while sounding more important? That test catches more than any word list.

## What is most common right now

As of December 2026, the strongest signs in newly generated text (besides the unambiguous artifacts in §12) are:

1. Markdown or chat formatting in the wrong place.
2. Hedging disclaimers about what the sources do and do not establish (§6).
3. Vague connection or association instead of the actual relationship (§7).
4. Undue emphasis on who listed, identified or covered the subject (§5).
5. Notes to the user or editor left inside the text (§12).
6. Canned process statements: "refined for clarity and flow while preserving..." (§12).

## Three modes

**Review** (default when handed existing text). Do not rewrite. Return: flagged phrases with category and suggested replacement; severity per flag (P0: a §12 artifact, a §6 source hedge, or a Tier 1 word with no domain excuse; P1: a judgement call in this context; P2: fine alone, a problem when stacked); density as tells per 100 words; and a one-line verdict naming the single habit driving the impression. It is usually one structural habit, not the vocabulary. Mark anything that looks deliberate as deliberate.

**Rewrite.** Flag, rewrite, then **re-score your own rewrite**. Not optional: the rewrite is also machine-written and reliably brings tells back. Return the rewrite, density before and after, and only the flags left in the rewrite. At heavy density, still rewrite, but say plainly that the draft lacks an argument or sources, and do not invent facts to fill the gap: mark them as needed instead.

**Draft.** Apply the catalogue while writing, then run the final pass.

---

# The catalogue

## 1. Vocabulary, and why the list has a shelf life

Overused words change with each model generation, so a fixed blacklist goes stale and starts producing false positives on old text. One or two of these words is coincidence; many of them, stacked, is among the strongest tells. Eras (approximate, not hard cutoffs):

- **2023 to mid-2024:** additionally (sentence-initial), boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate, interplay, key, landscape, meticulous, pivotal, underscore, tapestry, testament, valuable, vibrant.
- **Mid-2024 to mid-2025:** align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant.
- **Mid-2025 to mid-2026:** emphasizing, enhance, highlighting, showcasing, plus heavy coverage-and-notability framing (§5).
- **Mid-2026 onward (weakly sourced, no examples yet):** challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally. Also short sentences of about 8 to 20 words and many more periods and commas. Treat this row as a hint, not evidence.

The era lists are background for dating a draft. Only the tiers below decide what gets flagged.

Model quirks: Grok overuses science words (causal, empirical, correlate) and still "underscore". "Delve" peaked in 2023 and dropped sharply in 2025; its presence now dates a draft rather than proving anything.

**Tier 1, cut on sight (all word forms):** delve, tapestry, realm, landscape (as metaphor), underscore, meticulous, commendable, pivotal, leverage (verb), foster, unlock, unleash, harness, paramount, seamless, multifaceted, game-changing, cutting-edge, at the forefront of, testament to, showcase, embark, paradigm shift, a beacon of, an indelible mark, ever-evolving, interplay, garner, valuable insights, resonate with.

Plain version wins: use not leverage, support not foster, central to not pivotal to, current gaps not the evolving gap landscape.

**Tier 2, flag when clustered:** crucial, vital, robust, comprehensive, holistic, significant, innovative, transformative, unprecedented, key, essential, valuable, enhance, utilize, facilitate, commence, moreover, furthermore, notably, additionally. One is fine. Three in a paragraph is the tell.

Take this literally. A word being overused does not make its synonyms overused.

## 2. Copula avoidance

Machine text dodges plain **is**, **are** and **has**. One study found a drop of more than 10% in "is"/"are" in academic writing in 2023 with no earlier trend. Watch for: serves as, stands as, functions as, operates as, represents a, marks a, boasts, features, maintains, offers, refers to, and elaborate substitutions like "ventured into politics as a candidate" for "was a candidate" or "began her career as" for "was".

Fix the copula. "Gallery 825 serves as the association's exhibition space" is "Gallery 825 is the association's exhibition space".

A related opening tell: treating a topic or list title as a proper noun. "Stroke services in Upper Egypt refers to..." Just start with the content.

## 3. Significance and legacy inflation

The most reliable content tell. Arbitrary details get tied to broader importance: is a testament/reminder to, plays a crucial/pivotal role, reflects broader, symbolizing its enduring, contributing to the, setting the stage for, marking a shift, a key turning point, a focal point, an indelible mark, deeply rooted, forms part of the wider, underscores its significance, this distinction matters because. It even happens to mundane subjects, sometimes after a hedge ("while modest in scale, it...").

Also: claiming the subject "has shaped conversations about" or "sparked debate on" X, Y and Z, with no named conversation.

In policy and clinical writing this shows up as every intervention framed as serving a global agenda. Cut it and state what the thing does.

## 4. Superficial -ing analyses

Trailing present-participle clauses doing the work of analysis: "..., highlighting its importance", "..., underscoring the need for", "..., ensuring compliance", "..., reflecting broader trends", "..., fostering collaboration", "..., encompassing", "..., contributing to". Measured at several times the human rate, and the tell that survives most humanizing attempts. Tools that search the web now pin these opinions on named sources that never said them.

Cut the clause, or make it a sentence with a subject and a source.

## 5. Undue emphasis on coverage, listing and presence

The main tell of mid-2025 to mid-2026 tools. Instead of saying what sources say, the text says that sources exist:

- **Coverage:** independent coverage, featured in national/trade/tech outlets, profiled in, cited in.
- **Identification:** "records list her as", "was identified by the registry as", "his professional profile lists", "is listed in", "databases describe it as". Strongest when the fact is trivial or uncontested.
- **Online presence:** maintains an active/strong digital presence, social media presence.

Say the fact. "Her profile lists her as head of radiology" is "She is head of radiology".

## 6. Hedging disclaimers about sources

The fastest-growing tell. From mid-2026 (around GPT-5.6, July 2026) three forms appear, and they were almost unheard of before:

- "X should be treated as indicative/symbolic/partial **rather than** definitive/verified/complete."
- "The available information **does not by itself establish** that..."
- "...**should not be confused with** Y" (weaker sign).

Older forms: "based on available information", "specific details are limited", "not widely documented/disclosed", "in the provided sources", followed by speculation about what is "likely" true; "keeps a low profile" about a person's private life. Oldest (2023-24): "it's important to note", safety reminders, "laws vary by jurisdiction".

Fix: say what the source does support, once, plainly. If nothing supports the claim, remove the claim, not just the hedge.

## 7. Vague association

"Associated with", "connected to", "in connection with", "in association with", "widely associated with", where the actual relationship is known. "Sources identified him as associated with leadership of the company" means "he was the CEO". State the relationship.

## 8. Vague attribution and overgeneralisation

Severity P1 at least: it is a content fault.

Experts argue, observers have cited, industry reports, some critics argue, several publications, with nothing named. Also: one source presented as a consensus, "scholars" while citing one person, and "such as" implying a longer list than exists. (Wikipedia now marks this sign as less common in new text, but it is still a substantive fault.)

Name the source or drop the claim. In clinical and policy work this is a content failure, not a style one.

## 9. Sentence patterns

- **Negative parallelism.** "It's not just X, it's Y", "not only X but Y", "no X, no Y, just Z", and the reversed "Y rather than X", which is especially common in recent output. Rewrite as a direct claim.
- **Rule of three.** Adjective triads, three parallel phrases, every list padded to exactly three. Strongest where nobody would bother with a flourish. Let the content set the number.
- **Avoided comparisons.** Machine text says "remarkably small" or "efficiently" where a person would compare: "smaller than a grain of rice", "faster than the old system by two days". Put the concrete comparison back.
- **Rhetorical self-answer.** "The result? A 40% drop." "The problem: nobody owns it."
- **Figurative verbs on abstractions.** holds great promise, really lands, carries weight, does the heavy lifting, strikes a balance, opens the door to.
- **Urgency inflation.** cannot be overstated, more important than ever, has never been more critical.
- **False exclusivity.** what most people miss, nobody talks about, the dirty secret.
- **Narrative pivots.** that changed everything, something shifted.
- **Mic-drop fragments.** "It matters." "Full stop."
- **Scene-setting openers.** "In today's rapidly evolving landscape..." Open with the fact or the number.
- **Hollow empathy openers.** "Picture this", "Imagine a health system where".
- **Summary closers.** In summary, In conclusion, Overall, then a restatement. Older models did this constantly; it still appears.

## 10. Structure and formatting

- **Inline-header vertical lists**: "**Governance:** This refers to..." repeated down the page. The most recognisable layout tell. Fine once; monotonous as a pattern.
- **Bullet-everything** where prose would read better.
- **Title Case Headings**, excessive boldface, bolding every instance of a phrase.
- **"X and Y" headings**, especially "Awards and Recognition", "Challenges and Legacy". An "Awards and recognition" section is near-universal in machine-written profiles.
- **Announcement and wrap-up headings**: Key Takeaways, What You'll Learn, Final Thoughts, The Bottom Line, Deep Dive, Unlocking X.
- **List introductions**: "Here's a breakdown of", "Below you'll find".
- **Sequencing markers**: Firstly, Secondly, Thirdly.
- **Emoji** at the start of headings or list items.
- **Heading faults**: headings containing only headings, skipped levels, a title heading repeating the document title, dividers between every section.
- **Uniform rhythm.** Machine output clusters in one sentence-length band. Older models ran long; newer ones run short and choppy (8 to 20 words, many full stops). Either way it is metronomic. Mix a six-word sentence with a thirty-word one, and read the paragraph aloud.
- **Section symmetry**: every section the same length and shape.
- **Small pointless tables** that should be prose.

## 11. Outline-like conclusions

"Despite its success, X faces several challenges...", "Despite these challenges...", a "Challenges" section ending on vague optimism, a "Future Outlook" section. The formula is the tell, not the mention of challenges. End on the ask, the next step, or the stake.

## 12. Chatbot artifacts and tool fingerprints

Check whenever text came out of a chat window. Any of these is near-conclusive that it came straight from a tool:

- **Correspondence left in:** "Great question!", "Certainly!", "Of course!", "You're absolutely right!", "I hope this helps", "Would you like me to...", "let me know", "is there anything else", "Here is a more detailed breakdown", "Let's dive in".
- **Notes to the writer left in**, often in comments or tracked text: "[Verify] before publishing", "Confirm before submission", "Editor note:", "Drafting note:", "Source audit:", "update once confirmed", "Delete this section before submission", "Reviewer note: this draft is neutral and well-sourced".
- **Canned process statements** in cover notes, change logs and email replies: "refined for clarity and flow", "streamlined", "enhanced", "ensured that it adheres to", "while preserving/retaining the original meaning", "avoided X", "with verified, reliable sources". A person says "tightened the intro, added the WHO source".
- **Knowledge-cutoff and refusal lines:** "as of my last training update", "as an AI language model", "I cannot offer medical advice, but...".
- **Unfilled placeholders:** [Insert name here], [Your Name], [Year], (Add your URL here), (If available), INSERT_SOURCE_URL, PASTE_YOUTUBE_VIDEO_URL_HERE, links to example.com, access dates like 2026-xx-xx.
- **Tool markup:** `contentReference`, `oaicite`, `oai_citation`, `turn0search0`, `attributableIndex` (ChatGPT); `[cite: 1]`, `(start_span)` (Gemini); `grok_card` (Grok); lenticular brackets like 【85†L261-269】 (DeepSeek); `[attached_file:1]` (Perplexity); a ↩ character after footnotes.
- **Tracking parameters on cited URLs:** `utm_source=chatgpt.com`, `utm_source=openai`, `utm_source=copilot.com`, `referrer=grok.com`. These prove a tool fetched the link, not that it wrote the text.
- **Wrong markup for the destination:** markdown asterisks and `#` headings in a Word document, `---` dividers, `[text](url)` links, ``` fences (sometimes labelled with a format name).
- **Abrupt cut-off** mid-sentence, where a reply hit its length limit.
- **A sudden style shift** from the same writer: flawless, uniform prose next to their usual voice.

## 13. Citations: verify, do not tidy

The highest-stakes category, and the one cosmetic editing hides. Check rather than reformat:

- Several dead links that were never alive: broken URLs with no Internet Archive capture. (Allow for paywalls and copy-paste damage.)
- DOIs that do not resolve or resolve to an unrelated paper; ISBNs that fail their checksum.
- Book citations with no page number, or a page that does not contain the claim (search the book's text if you can).
- Authors who could not have written it (dead before the date, wrong field).
- References listed but never cited, or cited but never listed.
- Access dates much older than the document.

If a citation cannot be verified, flag it as unverified. Do not smooth its formatting and move on.

---

# Signs of human writing: put these back

More common in human prose than machine prose, and several are things a style guide would "correct". Restoring them is often the whole job:

- **Plain copulas:** there is a, it has a.
- **Plain verbs** over stiff synonyms: wrote not authored, used not utilized, moved not relocated, tried not attempted, died not passed away, has not features.
- **Definite and superlative statements** where true: "the only", "the first", "one of the best". Machine text hedges these away.
- **Ordinary hedges and intensifiers:** very, perhaps, tends to.
- **Slightly wordy constructions:** as a result of, in order to, all of the, the fact that.
- **Concrete comparisons** instead of "remarkably" and "efficiently".
- **A real argument.** Take a position. "Stroke care is a system performance issue, not a clinical one" beats a balanced survey of considerations.
- **Specific sourced numbers** over magnitude words. "87% of global stroke deaths occur in LMICs" beats "a disproportionate share".
- **Named people, roles and institutions** wherever known.
- **Varied punctuation**, including the odd dash, parenthesis or semicolon, where it fits.

Two strong exonerating facts: text written before 30 November 2022 (ChatGPT's launch) was not written by a chatbot, and a writer who can explain their own choices (why that word, where that number came from) is usually the author.

# Do not flag these

Common false positives. Flagging them wastes the writer's time and pushes prose toward something worse:

- **Perfect grammar.** Many people write well.
- **Formal, academic or "fancy" prose.** The correlation is with specific words, not register.
- **Bland or "robotic" writing.** Machine output skews positive and verbose, not flat.
- **Transition words in isolation.** Essay writing has always used them.
- **Em dashes on their own.** Models from 2022 until about late 2025 overused them, usually spaced ( — ) and in place of commas or colons. But a July 2026 study found only Claude now uses them more than professional writers, ChatGPT uses them less, and from September 2026 some models avoid them entirely. Flag only formulaic, spaced, stacked-with-other-markers use. Note the reverse sign: prose with nothing but commas and full stops now also reads machine-made.
- **Curly quotes.** Wikipedia lists them as a sign because its editor produces straight ones, but Word, macOS and every typeset document produce them. Ignore them outside plain-text or wiki contexts.
- **Unsourced content.** Predates chatbots by decades, and modern tools add citations readily. Citations being present does not make them accurate.
- **Mixed casual and formal register.** Often a technical writer, a young writer, neurodivergence, or several authors.
- **Odd formatting glitches** (stray spans, broken italics). Usually editors and browser extensions, not models.
- **Non-native English patterns.** Article slips, unusual prepositions and deliberate synonym variation (many schools teach avoiding repetition) are signs of a second-language writer, not a machine. False accusations land hardest on exactly these writers. LLMs default to American English, so an unexplained switch of variety is worth a look, but mixed variety is ordinary for multilingual writers.

# Signs that have faded

Still worth fixing, but weak evidence of a recent tool:

- **Promotional travel-brochure prose (2023-25):** boasts a, vibrant, rich, profound, nestled, in the heart of, groundbreaking, renowned, natural beauty, diverse array, commitment to, exemplifies, state-of-the-art, world-class.
- **Elegant variation:** cycling synonyms so one concept acquires four names. Repeating the right term is clearer.
- **Knowledge-cutoff disclaimers and outright refusals** (2022-23).
- **"In conclusion" sections** restating the document.

# Domain exceptions

A naive find-and-replace does real damage in clinical and scientific writing. Keep the word where it is the precise term:

- **robust** in a validation sense; **significant** meaning statistically significant; **comprehensive** in "comprehensive cancer centre"; **harness** in engineering; **underscore** as a literal mark or musical term; **empirical** and **causal** in methods sections.
- Instrument names, resolution titles, established terms of art, institutional names and job titles are never edited for style.
- Never change a claim's meaning to dodge a flagged word. If the precise word is right, keep it and say why.

The vocabulary lists are English-specific and, per Wikipedia, less useful for fiction. The structural tells (uniform rhythm, rule of three, participial padding, scene-setting openers, section symmetry, significance inflation, source-hedging) transfer to Arabic and other languages. Apply those and ignore the word lists.

# Density scoring

Flagged instances per 100 words. Count each phrase once, under its strongest category, even if it fits two. Punctuation is not a word. Do not count a list of three when the content really has three items.

| Density | Reading | Action |
|---|---|---|
| Under 3 | Light | Targeted edits |
| 3 to 6 | Moderate | Rewrite the affected paragraphs |
| Over 6 | Heavy | Rewrite from the argument up; line edits will not save it |

At heavy density, say so rather than producing a polished version of a draft with no argument in it.

# Preservation rules

Do not alter: quoted material, citations and reference lists, statistics and units, code blocks, tables, defined terms, proper names and titles, or frontmatter. Do not change heading hierarchy while editing for style.

# Final pass

Read once for rhythm only, ignoring content, and confirm:

1. Sentence lengths vary, neither all long nor all short.
2. Punctuation varies; not only commas and full stops.
3. No more than one Tier 1 word survived.
4. No trailing "-ing" clause doing the work of a sentence.
5. Plain **is**, **are** and **has** appear where they belong.
6. No hedge about what sources "establish" or how a claim "should be treated".
7. No leftover notes, placeholders, or "refined for clarity" process talk.
8. The opening line is a fact, not a scene-setter.
9. The closing line is an ask or a stake, not a recap.
10. Every claim of significance is attached to a named source, cut, or marked as needing a source. In general writing, plain common knowledge can stay.
11. The text could not be dropped into a document on a different subject unchanged.
