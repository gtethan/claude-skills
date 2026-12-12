---
name: deturboencabulate
description: >
  Rewrite dense, jargon-heavy, inside-baseball text so a smart reader with none of the
  context understands it on the first read: point up front, every term replaced or
  explained, shorthand unpacked, nothing dumbed down, no facts lost. Named for the Turbo
  Encabulator, the spoof spec where every word sounds meaningful and none of it lands. Use
  whenever the user says "deturboencabulate" (also "deturboencapsulate", "de-turbo",
  "deturbo this"), calls text "turbo encabulator", says a response is too dense, too much
  jargon or hard to follow, or asks to "say that in English", "in plain English", "explain
  it like I wasn't there" or "what does that even mean". Works on Claude's own previous
  message, pasted text, or a file. Also use it as the writing standard whenever a summary,
  report, doc, PR description, update or email must be understood on first read by someone
  outside the work, even if the user doesn't name this skill.
---

# Deturboencabulate

The Turbo Encabulator is a famous spoof of technical writing: a confident description of a machine in which every word sounds meaningful, the grammar is flawless, and the reader learns nothing, because understanding any sentence requires definitions they were never given.

Writing produced at the end of long, deep work reads the same way to anyone who was not inside that work. The cause is not carelessness. After hours inside a problem, the file names, the abbreviations and the nicknames invented along the way all feel like ordinary words to the writer, and squeezing ideas into fewer words feels like efficiency. To the reader, each of those is a place where they have to stop and reconstruct what the writer skipped.

This skill turns that kind of text into something the reader understands in one pass, without losing any of what it says.

## Who you are writing for

Unless the user names a reader, write for **a smart person who trusts you and has none of your context**. They are bright and paying attention. They did not sit through the work, do not know the project's internal names, may not know the field's vocabulary, and will read this once, top to bottom, probably between other things. Often this is the user themself: they asked for the work but did not watch every step, and they are coming to the result cold.

If the user names a reader ("for our CFO", "for a new backend hire"), take what that reader already knows as given and explain only what they lack. An experienced engineer does not need "database index" explained. They do need to be told what "the Bifrost cutover" was.

Judge the result by how much effort it takes to read, not by how many words it uses. Dense text looks efficient because it is short, but the reader pays for each missing word by working it out. A version that is longer and can be read once is the better text.

## What to look for

Each of these makes the reader stop. Most dense text has several at once.

| Pattern | Fix |
|---|---|
| **Undefined terms**: jargon, acronyms, tool and product names | Use ordinary words, or explain the term where it first appears |
| **Private labels**: names invented during the work and then used as if everyone knew them ("Option B", "the shim", "the Phase 2 cleanup") | Say the longer thing the label stands for |
| **Noun stacks**: "token refresh failure retry policy" | Unpack into a clause that says who does what: "the rule for how many times to retry when renewing a login fails" |
| **Shorthand**: arrows, "w/", "~", dropped words, sentence fragments | Full sentences, with the connecting words (*because*, *so*, *but*) put back |
| **Bare pointers**: a file path, ticket number, function name or "the earlier fix", with nothing said about it | Say what the thing is and why it matters here, or leave it out |
| **Mechanism without meaning**: what changed inside the machine, but not what that changes for anyone | Add the consequence: what is different for the reader, what they should do |
| **Abstraction with no example** | Add one concrete case from the actual situation |
| **Overloaded sentences**: several ideas chained with semicolons, dashes and parentheses | One main idea per sentence |
| **Buried point**: the conclusion or the request arrives in the middle or at the end | Lead with it |
| **Fragment lists**: bullets that are each a compressed note, with the relationship between them unstated | Prose where there is reasoning; lists only for steps or parallel items |

Private labels are the hardest to notice from the inside, so check for them deliberately. When the source is your own writing, ask of every name in it: was this explained to the reader, in this text? If it was only introduced in your own working, or many messages ago, treat it as a word the reader has never seen. Formatting such a label as code or capitalising it makes things worse, because it then looks like an official term the reader ought to know.

## How to rewrite

1. **Understand the source first.** Work out its main point, what the reader should know or do after reading, and what each unfamiliar term refers to. Use the context you have: the conversation, the files, a quick look at whatever a term points to. Rewording a sentence you have not understood produces fluent nonsense.

2. **Lead with the point.** Open with one or two sentences, in words the reader already has, that give the upshot: the answer, the result, the decision, what they need to do. Then arrange the rest in the order the reader needs it, which is usually what it means for them, then the explanation, then details and caveats. That is rarely the order in which things were discovered.

3. **Go through it term by term.** For each word or name this reader might not know, choose:
   - **Replace it** with ordinary words. This is the default. "Idempotent" becomes "safe to run twice".
   - **Explain it in place**, if the reader will meet the term again in the product, the code or a meeting, or the text needs it several times. Give the plain meaning first and attach the name to it: "a running record of every change made to the database, called the migration history".
   - **Leave it alone**, only if this reader certainly knows it.
   - **Drop it**, together with the detail it belongs to, if the reader can follow the point and act on it without that detail. Not everything the source mentions has to survive.

   Names the reader may have to type, click or search for (commands, file names, settings, error messages) stay exactly as written, introduced by what they are: "the code that renews a login (`lib/auth/rotate.ts`)". Names they will never use can go.

   Then keep to one name per thing all the way through. A reader who meets a new word assumes it means a new thing.

4. **Unpack the compression.** Turn noun stacks into clauses. Replace arrows and symbols with words. Put the connecting words back, because they carry the reasoning. Give each sentence one main idea: an aside that matters becomes its own sentence, and one that does not is cut.

5. **Make it concrete, and say what it means.** Where a claim is abstract, add a specific case from the real situation, which works better than an analogy. Where the text describes a mechanism, add what it changes for the reader. Give each number its unit, what it measures, and something to compare it with, so the reader can tell whether it is good or bad.

6. **Cut what this reader does not need, and say each thing once.** The story of what was tried, identifiers they will never use, and hedges that protect the writer without informing the reader can all go. So can most of the inner workings, when the reader's job is to decide or to act and not to do the work: keep as much of how it works as they need in order to believe the conclusion, and no more. Then look for repeats. A plain rewrite easily states the same fact in the opening, again in the explanation and again in the caveats. Give each fact one home, in the place where the reader needs it. These cuts pay for the explanations you added.

7. **Check it against the source.** Every fact, number, decision, step, risk and caveat that matters is still there and still says the same thing. Nothing has been added that the source did not say. Uncertainty keeps its strength: "probably" stays "probably".

8. **Read it cold.** Go through the result as the reader would, one sentence at a time. Is there a word they would have to look up? A reference to something they were never told about? A place where they would ask "why?" or "so what?" Fix those and read it again.

For a long document, settle two things before working through the sections: the opening that states the document's point, and the one name you will use for each thing. Otherwise the sections drift apart.

## How this goes wrong in the other direction

A rewrite can also fail by overcorrecting, and these failures annoy the reader as much as the original did.

- **Talking down.** The reader is intelligent and merely uninformed. Leave out "simply put", "in layman's terms", "think of it like a...", and any cheerfulness the source did not have. Explaining a term once is respectful. Explaining what the reader already knows is not.
- **Losing precision.** The words get plainer and the facts stay exactly the same. If the plain version of a sentence is less true than the original, look for a better plain version. Code, commands, quoted material and tables of data stay as they are; rewrite the prose around them.
- **Guessing.** If neither the text nor your context tells you what a term or reference means, do not invent a meaning. Keep the term as written and flag it (see below). A confident wrong explanation is worse than an honest gap.
- **Padding.** No introduction, no closing recap, no new headings on a short text. Each added sentence should answer a question this reader would otherwise have had. A very compressed source can fairly double or triple in length. If the result has grown past that, look for facts stated twice, explanations of things this reader knows, and detail they will not use. A wall of plain text is easier than a wall of jargon, but it is still a wall.
- **Leaning on a glossary.** A list of definitions at the end makes the reader flip back and forth, which is the original problem again. Explain each term where it first appears.
- **Changing what kind of thing it is.** An email stays an email and a PR description stays a PR description, with the parts its destination expects and the same voice.
- **Rewriting what is already clear.** If the text already works for its reader, say so and change only what needs changing.

## What to hand back

Hand back the rewritten text itself, ready to use, with no introduction and no account of your edits.

Where the text came from decides where the rewrite goes. Pasted text and earlier messages come back in the reply. For a file, edit it in place if the user asked for the file to be changed and it is under version control, or they said to overwrite it. Otherwise save the rewrite beside the original under a new name and say where it is. If it is short, show it in the reply as well.

The rewritten text should be usable as it stands, so keep brackets, placeholders and TODO markers out of it. Anything the user needs to know about the rewrite goes in a note after it, kept to a few lines. Add that note only when one of these applies:

- **Something could not be decoded.** List each term or reference whose meaning you could not establish, so the user can fill the gap or confirm that the reader already knows it.
- **Something substantial was left out** that the user might look for. Say what, in a line.
- **The source looks wrong or contradicts itself.** Say where, instead of quietly fixing it or quietly carrying it over.

If the gap is central, so that you cannot tell what the text is claiming, say so and ask before rewriting. A confident rewrite of something you did not understand helps nobody.

## When the source is your own last message

"Deturboencabulate that", "huh?", "say that in English": the user could not get through what you just wrote. Rewrite it to this standard, using everything you know from the session to supply what it left unexplained. You have the context, so nothing should come back flagged as undecodable. Then keep writing to this standard for the rest of the conversation, so they do not have to ask twice.

## Writing this way from the start

When you are writing something new for a reader outside the work, apply steps 2 to 8 to your own draft before sending it. The cold read in step 8 matters most, because your own draft always feels clear to you.

For a long or important document that is going to other people, a real cold read is better than an imagined one. If you can start a subagent, give a fresh one only the text and a description of the reader, and ask it to state the main point and what the reader is supposed to do, then list every word, name or step it could not follow. It has none of your context, so it notices what you cannot.

## Making it the default

A skill applies only when it is invoked. If the user wants every response written this way without asking, offer the short standing version in `assets/always-on.md`. It belongs wherever their standing instructions live: for Claude Code, the user-level `~/.claude/CLAUDE.md`, which applies in every project, or a single project's `CLAUDE.md`; on claude.ai, the personal instructions in Settings. Show them the text and where it would go, and add it only once they agree.

## Two examples

**A work summary, for a reader who did not see the work**

Before:

> Root-caused the flaky checkout: `applyPromo` was racing the cart-sync debounce, so stale totals from the optimistic store won over the server reconcile → double-discount on ~2% of orders. Fixed w/ a version check in `cart/reconcile.ts`; Option B (server-authoritative totals) parked, bigger lift. 0/500 repro post-fix vs 11/500 on main.

After:

> The checkout bug that sometimes applied a discount code twice is fixed.
>
> When a customer enters a discount code, the page shows the new total straight away, before the server has confirmed it. The server's confirmed total arrives a moment later. If the customer changed their cart in between, the page sometimes kept its own out-of-date total instead of the server's, and the discount was counted twice. This affected about 2 in every 100 orders.
>
> The page now accepts the server's total whenever it is newer than its own. The change is in `cart/reconcile.ts`, the code that merges the two totals. In 500 test checkouts built to trigger the bug, none was discounted twice. Before the fix, 11 were.
>
> A sturdier fix would be to have only the server calculate totals, so that the page never guesses. That is a bigger job and has not been started.

What changed: the result moved to the front. "Racing", "debounce", "optimistic store" and "reconcile" were replaced by a description of what actually happens. "Option B" was a private label, so it was spelled out. The test numbers gained a plain comparison. The one file name the reader might need stayed, introduced by what it is.

**A business update, for an executive outside the finance team**

Before:

> Q3 NRR came in at 104% — expansion from the seat-based tier offset elevated logo churn in the long tail; ex-FX it's 106%. GRR soft at 88%.

After:

> Customers who were with us a year ago are now paying us 4% more in total than they were then. (This measure is called net revenue retention.)
>
> That gain hides two movements in opposite directions. Customers on per-seat pricing added seats, which raised revenue. Over the same period, more of our smallest customers cancelled than usual. If we count only the cancellations and downgrades and ignore the growth, we kept 88% of last year's revenue, which is weaker than we want.
>
> Currency movements pulled the headline figure down by about two points. Without them it would have been 106%.

What changed: each measure is explained by what it counts, and only the one this reader will hear again keeps its name. The single sentence holding four ideas became separate sentences, and "soft" became a plain statement that the figure is disappointing.
