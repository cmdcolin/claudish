---
name: anti-ai-writing-tropes
description: Checklist of prose habits that make technical writing read as generated, each with a before/after rewrite. Use when writing or editing docs, READMEs, tutorials, code comments, commit messages, PR descriptions, release notes, manuscripts, figure captions, chart titles, axis labels and legends, agent instruction files (CLAUDE.md) or an explanation written in a chat, and when asked to review or clean up writing for AI tropes.
allowed-tools: Bash(bash *scan.sh*)
---

# Anti-AI writing tropes

Write plain technical English in ordinary declarative sentences. Each entry
below pairs a habit with a rewrite, so the fix is a pattern to copy. The text
before each arrow is the habit, and the text after it is the sentence to write.

## Workflow

- Writing: draft normally, then reread against the checklist. Rewrite the
  whole sentence around a trope, because a synonym in the same sentence pattern
  is the same trope.
- Reviewing a file or repo: run the `scan.sh` beside this file on the target,
  then read each hit in context. A hit is a lead, and some em-dashes are fine.
  For many repos, `scan.sh --summary` counts the hits per file.
- Fixing: keep every fact, number and claim. Reread the diff for a fact the
  rewrite deleted and for a detail it added to make a sentence concrete. See
  [Preserve](#preserve).
- Changing: rewrite only a sentence with a trope from this checklist. A
  rewrite that reorders the same words ("What decides it" → "The deciding
  factor") or swaps a term for a paraphrase gives the reader nothing, and it
  hides the real fixes in the diff.
- Shortening: delete the sentences and clauses the page can do without, and
  keep the rest as full sentences. Compressing every sentence yields a
  [staccato run](#sentence-shapes) or a
  [compressed noun phrase](#sentence-shapes).
- Improving a document: start by cutting. A pass that fixes every sentence and
  keeps every paragraph makes the document longer, because the fixes add clauses. Keep
  the tables, numbers and examples a reader looks up, and delete the prose that
  walks through them.
- Rewording a paragraph: rewrite the whole paragraph and reflow it. See
  [Rewrite the paragraph as a unit](#paragraph-transitions).
- Answering in a chat: apply the same checklist. A writer explaining a system
  slips into agency tropes ("the cache earns its place"), so make a program or
  a person the subject and describe data with contains, lists or holds.
- Reviewing for someone else: report every instance, then triage. Write one
  line per finding: `file:line`, the trope name, the quoted phrase, the
  rewrite. Group lines by file and put the tropes that recur across the
  document at the top, because one habit fixed at the source clears many lines.
- Delegating a review: name every section of this checklist in the brief with
  one example each, then run a second pass for the sections `scan.sh` cannot
  find, such as Stance and agency, quoting misses from the files as examples.
  Read each returned diff for changed claims.
- Reviewing a website: scan the text of the built pages as well as the source,
  because templates and code write most of the sentences a visitor reads. Fix
  a hit in the code that generates it (see [Preserve](#preserve)), and rerun the
  scan on the rebuilt pages. `scan.sh` reads `.mdx` posts directly.
- Reviewing figures: `scan.sh` reads prose files, so grep the plotting code
  and figure pages for their strings (titles, subtitles, axis labels, legends,
  captions) and read them against [Figure text](#headings-and-labels). Then
  regenerate the figure, because an image keeps the old text.
- Auditing a user guide: run [user-guide-audit](../user-guide-audit/SKILL.md)
  first, since it cuts and merges whole sections, then this checklist on what
  is left.
- Instruction files: fix `CLAUDE.md`, `AGENTS.md` and similar files first,
  because agents copy their prose into everything they write. Write each style
  rule in the style it asks for, and pair it with the rewrite to copy: a model
  follows a positive example more reliably than a prohibition.

## State what a thing is or does

Describe a thing by what it is and does. The positive half of a sentence
usually states the whole fact, so delete the clause that defines the thing
against an alternative the reader never raised.

> Each cache entry is stamped with an expiry time, not compared against the
> source. → Each cache entry is stamped with an expiry time.
>
> CI runs the install command from the README, so it is tested rather than
> remembered. → CI runs the install command from the README, so the command is
> tested.
>
> It's not a cache. It's a log. → It is a log.
>
> The CLI doesn't just fetch the page, it caches it. → The CLI fetches the page
> and caches it.
>
> Not X. Not Y. Just Z. → Z.

Delete the contrast clause in the same way from "not because X but because
Y", "is not X's job", "is not the point" and a negative question-word clause
("records what the build contains, not who requested it").

**A bare negative sentence.** Write the fact the negative points at, which is
usually where the missing thing comes from, or delete the sentence. State a
limitation as what the thing accepts.

> A record from a shard does not store its sample name. The sample table adds
> the names. → Sample names come from the sample table.
>
> The `fetch` and `count` functions do not accept a region on a sample. A
> region is a range on the reference path. → A region in `fetch` and `count` is
> a range on the reference path.

**"Only" against a complement nobody raised.** "X reads only the header"
leaves the reader to supply what else there was. State what happens to each case
the reader cares about, or drop "only".

> The exporter names only the primary sample and labels every other sample
> `unknown#N`. → The exporter labels each sample other than the primary one
> `unknown#N`.
>
> The importer reads the headers, then loads only the selected files. → The
> importer reads the headers, then loads the selected files.

Keep "only" where the restriction is the fact: "the pager reads only the 64 KiB
blocks a query touches" answers a bandwidth question the reader has.

**When a contrast stays.** Keep the negative half when a reader who never saw
it would choose wrongly or believe something false:

- An option the reader would otherwise pick: "Use `--force-with-lease`, not
  `--force`" names the flag people type by mistake.
- A choice whose alternative gives a different result: "Median, not mean"
  matters when outliers make the two differ.
- A design record naming the option it declined, which is the record's
  purpose.

Judge one sentence at a time, because a decision record or an API reference
still contains contrasts written for rhythm. "The strict runner propagates a
throw to the caller instead of logging it" is the whole difference between two
functions, so keep it or write one positive statement per function. A plain
sentence usually states a kept contrast better: "Latency is the median, because
the mean is skewed by timeouts."

Give a question-word clause ("not who has what") or two stacked contrasts its
own sentence that says what is missing.

> The manifest records what the build contains, not who requested it, because
> the `owner` field is the build host and not the user. → The manifest records
> what the build contains. Who requested the build is absent, because the
> `owner` field holds the build host.

## Stance and agency

**Give an action to something that can perform it.** A component acts: the
parser rejects a file, the CLI warns. A value, column, file or figure has no
knowledge and takes no action. The test: could the subject perform the verb if
you ran the program? When it could not, name the actor that does the thing, or
use a verb of description (marks, contains, shows, lists, is).

> The lockfile knows which versions to install. → The lockfile lists the
> versions to install.
>
> The log remembers every request. → The log contains every request.
>
> The boxes say which files changed; the arcs say how they depend on each
> other → The boxes mark the changed files, and the arcs mark dependencies
> between files.
>
> the cache sees the first request → the cache stores the first request
>
> GTEx's transcript estimates put APP695 in brain → In GTEx's transcript
> estimates, APP695 is highest in brain
>
> the measures disagree → the isoform has a third of the gene by TPM and almost
> no junction reads
>
> which a document leaves to the host → which the host supplies, since the
> format has no field for it
>
> signs that disagree → one end marked `+` and the other `-`
>
> Passing the cache as the filehandle collapses the reads to four fetches →
> With the cache as the filehandle, the reader fetches the four chunks once and
> answers every read from them

**Keep a subject that does act.** A person, a drug, an enzyme or a ribosome
performs its verb, so the sentence needs no rewrite. Turning it into a noun
phrase hides the claim.

> A drug that changes splicing (keep) → An antisense drug for exon 7 (vaguer)

**Describe having with "has", "contains", "lists" or "holds".** A sequence, a
file, a record or a config has its contents. "Carry" casts that relation as an
action, and "carriage" casts it as a quantity. Name a count by what it counts:
"samples with the inversion" for "the inversion's carriers". The clinical
"carrier of a recessive allele" stays.

> each haplotype that carries the allele → each haplotype with the allele
>
> the config carries the track → the config holds the track
>
> a lane colored by carriage → a lane colored by how many haplotypes have each
> segment

Pick a verb of description, because "names", "shows", "takes", "keeps", "sends"
and "stores" leave the same inanimate actor. Where no such verb fits, make the
component or person that acts the subject.

**A patch, log, file or spec as the one who records.** "Records", "describes",
"tells", "expresses", "encodes" and "captures" make a data object the author of
its own contents. A patch does not record anything; a program wrote it, and a
program reads it. Say what the object contains, then say what the reader can do
with that. Keep the verb a spec defines for a field, such as a renderer that
declares `stable`.

> Patches already record what changed. → A patch contains the ref of each node it
> changes, so the viewer can tell which nodes to update.
>
> The changelog tells you what broke. → The changelog lists each breaking
> change.
>
> The header encodes the byte order. → The header holds a byte-order flag.

**A price word for work.** "What a change costs", "cheap", "expensive", "pays
for", "the price of" and "a tax" give a file, a change or a function a budget.
Name the quantity that differs: time, bytes, memory, requests, or the work the
program does. Keep "cost" in a term the field uses ("cost function", "cost
model") and where the page defines it as a measured quantity.

> What a change costs depends on the renderer. → Whether a change only redraws
> or also rebuilds geometry depends on the renderer.
>
> Cheap updates, such as a color change → Updates that redraw without preparing
> the renderer again, such as a color change
>
> A zoom is expensive → A zoom rebuilds the geometry of every track in view

> CD8A is carried by the CD8 rows → the CD8 rows have signal at CD8A
>
> the allele rose and carried its neighbours with it → the allele rose in
> frequency, and its neighbouring variants rose with it

"Carries on" becomes "continues", and "carries over" becomes "stays" or
"applies".

**Describe an artifact by what it contains or does.** "The choice it exists to
offer" and "the failure this layer exists to avoid" give a purpose or a will to
a thing that has neither. State what the thing does or contains.

> which is the tree saying it cannot resolve them → the support values are too
> low to resolve them

**Name the relation a possessive stands for.** "Its own", "their own", "the
haplotype's walk" and "the track's genes" credit a lane, file or column with
ownership. Say which input the thing came from, what it is annotated on, or how
many there are per what. "Its own X" nearly always means one X per Y.

> each tab renders its own settings → each tab renders the settings stored for
> that tab
>
> each lane draws its own cluster genes → each lane draws the cluster genes
> annotated in that genome
>
> each haplotype takes its own row → the display draws each haplotype in a
> separate row

A possessive for a literal relation is fine: "each library bundles its own
copy", "a module addresses only its own linear memory". The tell is "own"
beside a verb of action on a drawn or displayed thing.

**Describe a technical term by its behavior.** Keep the term the tools use and
fix the sentence around it.

> `useEffect` is eager to re-run → `useEffect` re-runs whenever a dependency
> changes

Keep the domain's own word, such as query, chunk or index, when you rewrite the
sentence around it. A paraphrase is longer and vaguer: "each kind of search
people ask for multiplies the file size" says less than "each kind of query
multiplies the file size".

**Write the literal word.** For each verb or noun that is not literally true of
its subject, ask what literal word it stands for, and write that word. Keep a
figure when no literal phrase exists or the field has adopted it as a term
("memory leak", "race condition"), and use it once, because an image repeated
through a page ("doors", "walls") becomes a dead metaphor.

> each bar rises to the height its frequency earns → each bar's height is
> proportional to its frequency

| Figure | Literal |
|---|---|
| earns its keep, earns its place | is needed, is used |
| buys (room, time, safety) | saves, gives, allows |
| for free, costs nothing | with no extra code, adds no request, takes no time |
| costs, cheap, expensive, pays for | takes N ms, reads N bytes, redraws without preparing again |
| records, tells, encodes (a data object as subject) | contains, lists, holds |
| stands between X and Y | prevents X from becoming Y |
| a dial / knob / lever | a parameter, an option |
| load-bearing | required, depended on |
| a one-way door | irreversible |
| rots, drifts, goes stale | falls out of date when X changes |
| lives in, lands in, arrives | is defined in, is stored in, is loaded |
| the shape (of a problem, of data) | the structure, the format, the pattern |
| surfaces (a problem) | reports, shows |
| collapses (calls, requests) | merges, reduces to N |
| a footgun, a trap | an error-prone API; name the error |
| moves the needle | changes the measured result by N |
| restores (an exon, a function) | raises the share of transcripts that include it; name what was measured |
| credits X with, puts X in (estimates as subject) | in the estimates, X has … |
| falls, drops (a value per item) | has A in one and B in the other |

**Name the actor in the active voice.** Write "The parser leaves the field
unset" for "The field is left unset", and "We measured it and rejected it" for
"It was measured and rejected". Keep an idiomatic passive ("is required", "is
deprecated") and a passive whose actor does not matter. Keep the passive when
the actor is unknown too, because "the service keys requests" or "a cleanup
step collapses the calls" invents a component the reader will look for.

> The arena sizes itself up front → The arena is sized up front (the record
> pass sizing it would be a component the reader goes looking for)

## Sentence shapes

**The cleft: "X is what does Y".** Use the plain verb.

> column-locking is what stacks them → the overlay places domains by column,
> which lines them up
>
> Rounding is what buys the room → Rounding shrinks the file

After removing "is what", check the verb against
[Stance and agency](#stance-and-agency).

> What each accessor costs is what says which are worth tuning → The time each
> accessor takes on first access shows which are worth tuning

**The significance announcement.** "The point", "the whole point", "the honest
answer", "the payoff", "the key insight" and "worth naming" announce a fact
without stating it. Start on the fact.

> The linter checks only syntax, and the syntax is valid. It accepts the file,
> which is the honest answer to the question it was asked. → The linter checks
> only syntax, and the syntax is valid, so it accepts the file.
>
> The key insight is that the index is sorted, which lets lookups use binary
> search. → The index is sorted, so lookups can use binary search.

**The floating fact.** A sentence that states something true about a thing and
draws no consequence leaves the reader guessing why it is there. The common
form glues two facts with "and", one about where the thing came from and one
about what it does. End the sentence on the consequence, and put a fact the
compared things share (both are lightweight) first, since it explains no
difference.

> The tool was created for lightweight deployments and redraws every item to a
> canvas after a zoom. → The tool redraws every item to a canvas after a zoom,
> so its redraw time grows with the number of items in view.

When the cause is the writer's own work, name it with "we" and "because". A
generality in its place reads as evasion.

> The margin is widest at high coverage, where that work is largest. → The
> margin is widest at high coverage, because we put our optimization work into
> the parsers, and more reads mean more parsing.

**Narrated deliberation.** Write the change or the point itself.

> what it changes is worth being precise about → The change moves validation
> from the client to the server.

**Dramatic negation.** A sentence whose subject is "nothing", "no one" or
"none", or a "not X's job", reads as a pronouncement. Say what does happen.

> Nothing is prepared for the viewer → The example loads the published URL as
> is.
>
> Producing the file is not the viewer's job → The CLI produces the file.

**Two conclusions stacked on "so".** Give the second conclusion its own
sentence.

> The key includes the path, so a rename misses the cache, so the first load
> after a rename is slow. → The key includes the path, so a rename misses the
> cache. The first load after a rename is therefore slow.

**A mannered inversion or dropped subject.** Open on the subject and its verb.

> Known now is which latency the number reports: the queue's own. → The number
> reports the queue's own latency.
>
> Hence the second pass. → The parser makes a second pass to resolve forward
> references.

**A fragment standing in for a sentence.** A caption or bullet gets a subject
and a verb.

> Nine load paths, no unit test that can reach them. → There are nine load
> paths, and no unit test reaches any of them.
>
> A file in, a filter applied, a PNG out. → The command reads the file, applies
> the filter and writes a PNG.

**Staccato, or telegraphic, sentences.** Each full stop in a run of short
sentences drops the "so", "and" or "because" that links one fact to the next.
Join sentences that share a subject or where one causes the next, and keep a
short sentence for a single step or a standalone fact.

> The parser reads the header. It checks the version. It rejects old files. →
> The parser reads the version from the header and rejects old files.
>
> The key includes the path. A rename changes the key. The cache misses. → The
> key includes the path, so a rename changes the key and misses the cache.

**A short verdict sentence.** A sentence of a few words that sums up its
neighbours ("Those reads are small and clustered.", "The rest was
structural.", "We rejected it.") reads as stilted, even alone among long
sentences. It is often what is left of a colon lead-in split at the colon.
Fold the verdict into the sentence that shows it, as a modifier or a clause,
or delete it when that sentence makes the point. An instruction ("Commit the
regenerated files.") is fine.

> A query reads a few index nodes and the blocks they point at. Those reads are
> small and clustered. Panning twenty windows issues 23 of them, and all 23 fall
> inside four chunks. → A query reads a few index nodes and the blocks they
> point at. Panning twenty windows issues 23 of these small reads, and all 23
> fall inside four chunks.

**A colon lead-in.** Start on the facts. A colon that introduces a list or an
example ("four sets of measurements: ...") is fine; a generalization before
the colon with specifics after it makes the reader match the abstract half to
the concrete half. A full stop in place of the colon leaves the same
generalization as a [short verdict sentence](#sentence-shapes); fold it into
the specifics.

> Each cache invalidates where a stale read costs most: the session cache
> invalidates on logout → The session cache invalidates on logout

**A comma-hung appositive.** A noun phrase, a comma, then "one that" or "a
design that" restates the subject, and the comma does a semicolon's work. Fold
the appositive into a relative clause on the noun, or split the sentence.

> Version 2 is an editor without that limit, one that opens files in tabs →
> Version 2 is an editor that removes that limit by opening files in tabs
>
> Version 1 opens one file, a design that cannot compare two → Version 1 opens
> one file, so it cannot compare two
>
> A graph stores each haplotype as a walk, its path through the nodes → A graph
> stores each haplotype as a walk that lists, in order, the nodes it passes
> through

A possessive opener ("a walk, its path through ...") gets a relative clause
that says what the noun contains. A comma gloss that names a new term for the
first time ("Ribbons, the bands drawn between aligned regions, join ...") is
fine.

**A fronted "So that" clause.** Open on "To" with the goal, or put the purpose
after the main clause.

> So that the page loads faster, we added an index → To make the page load
> faster, we added an index

**A compressed noun phrase.** A noun phrase packs a clause into its modifiers:
an option or a verb becomes an adjective ("a dirty half", "the named half of
each record", "private bytes"), or a chain of prepositions stands in for a
subject and a verb ("a page with no entry at the root"). The test: could a
reader who has not seen the code expand the phrase? If so, keep it. Otherwise
write the sentence, or delete it when the page can do without it.

> The flush writes the dirty half of each page. → The flush writes the half of
> each page that has unsaved changes.
>
> The reader then trims to the kept set. → The reader then removes the rows the
> filter rejects.
>
> `maxSkip` caps the cold bytes a read skips → `maxSkip` caps the bytes a read
> skips in blocks that no other read touches

A term the page defines, or an API name in code font such as `keep`, is fine.
See also [An invented concept label](#register).

**A verb dropped from the second clause.** A clause that borrows its verb from
the clause before ("and B the rest") reads as a list until the reader backs up
to find the verb. Write the verb in each clause.

> The strand became a reversed region, and `positions` the four exons end to
> end. → The strand became a reversed region, and `positions` laid the four
> exons end to end.
>
> The old viewer draws one lane a gene and the new one each transcript. → The
> old viewer draws one lane per gene, and the new one draws one per transcript.

**A list the reader joins wrongly.** When the first item of a list can also
end the clause before it, the reader parses the wrong list: "a patch sets
params or inserts" reads as setting params or inserts. Move that item to the
end of the list. Two "and"s in one list ("aliases and label and category
columns") put one list inside another, so split them with a comma and "the".

> A patch sets params or inserts, removes or moves nodes. → A patch inserts,
> removes or moves nodes, or sets their params.
>
> the format, URL, index, aliases and label and category columns → the format,
> URL, index and aliases, and the label and category columns

**A subject held apart from its verb.** Examples, parentheses and modifiers
between a long subject and its verb make the reader hold the subject until the
verb arrives. State the claim on a short subject, then give the examples.

> Data in two dimensions, such as genotypes per sample (a `matrix`), contacts
> per pair of positions (a `grid`) or links between sites (`pairs`), arrives
> whole. → Two-dimensional data arrives whole, whether it is a `matrix` of
> genotypes per sample, a `grid` of contacts per pair of positions or `pairs`
> of linked sites.
>
> List-palette colors and value ranges left to the data over coverage computed
> from reads could differ. → Two things could differ: the colors a list palette
> gives, and the y range of coverage computed from reads.

**"And" joining a contrast.** "And" tells the reader the second clause
continues the first. Join two clauses that pull against each other with "but"
or "though".

> Keeping the URLs in host code works for an app that shares the code, and any
> other program needs them from elsewhere. → Keeping the URLs in host code
> works for an app that shares the code, but any other program needs them from
> elsewhere.

**Em-dash asides.** One per paragraph is punctuation. For three, promote one
aside to a sentence and demote another to a comma. A ` -- ` in a code comment
follows the same rule. After a pass, split a sentence that states unrelated
facts, and keep dependent facts together.

## Openings and closings

**An aphorism closing or opening a section.** End the section on a fact.

> The rate limit counts retries. A retry is still a request. → The rate limit
> counts retries as requests.
>
> The snapshot is the API. Every field below is a property of the model. →
> Every field below is a property of the model.

**A conclusion standing in for the mechanism.** Write what the machine does and
name the actor.

> A marker that does not parse stops the build. → The generator exits with an
> error on a marker it cannot parse, so the build fails.

**Silently, quietly, invisibly.** Name what the reader observes.

> The second bug silently writes the wrong value. → The second bug writes the
> wrong value and raises no error.

**A refrain.** State a project rule ("the viewer computes nothing", "no external
services") once, in the design doc, and link to it. Restated as the closer of
every caption or section intro, it reads as boilerplate by the second
appearance.

**An announcer.** "Here's the thing", "Here's where it gets interesting",
"Let's break this down" and "Think of it as" promise content. Start on the
sentence after the announcer. A preview that names its parts is fine: "The
design has two constraints: it must run offline and fit under 50MB."

**The claim first.** Put the claim ahead of its evidence, start at the first
observation, and stop a section at the last one. Introduce a feature in the
paragraph that defines it.

**The list before the question about it.** "These", "the following" or a
question about "them", written before the list it refers to, sends the reader
ahead to the list and back again. Put the list first, then the question or the
claim about it. A colon that introduces the list is fine.

> Any second reader would need these. Would they fit as kernel fields? (a list
> follows) → Any second reader would need: (the list) Would these fit as
> kernel fields?

**A closing that ends with the last fact.** "In summary", "As we've seen", a
paragraph restating each section, a tie-back to the opening question ("So, to
answer the original question: yes") and a final sentence that stacks clause
after clause all restate. A reference page ends when its last fact does.

**Length matched to substance.** A report or PR description leads with the
outcome, meaning what changed or what was found, and puts supporting detail
after it. A reference page needs no overview, per-section summary or
boilerplate "Future work".

**An overview that repeats each section.** In a long report, an overview
bullet that restates its section in full, followed by the section and then a
closing list of questions, gives each finding three times. Give each overview
bullet one sentence and a pointer to its section, and keep the detail in the
section. A closing list of questions or actions is fine, because the reader
acts on it.

> **Streaming.** Both viewers fetch one region at a time. A stream also has a
> manifest, and the adapters have none, so list-palette colors and value
> ranges left to the data over coverage could differ (section 5). →
> **Streaming.** Both viewers fetch one region at a time, so streamed sources
> fit, though a few colors and value ranges could differ (section 5).

**The strongest request in a table cell.** A reader looks a reference table up
row by row, so a request or a judgment inside a cell ("for our users, this is
a big reason to open the view") goes unread. State it in the prose, and add it
to the list of questions when the page has one.

**Short paragraphs.** A paragraph or bullet over about four lines on the page
reads as a wall of text. Split it into a short lead and a few bullets with a
bold preface each, or into two paragraphs, and cut the sentences that restate
a table or list nearby. For Markdown,
[user-guide-audit's `walls.sh`](../user-guide-audit/SKILL.md#wallssh) marks
paragraphs and bullets over four lines.

> I read your question as whether X could open Y, so I tried it. I wrote a
> loader and ran it on a set of documents. The short answer is yes, once
> something supplies the file locations. The spec made this easy because…
> Below, a reader is… → The question and the short answer in two sentences,
> then a bullet for how I checked and a bullet for why it was easy.

**A subject named at the start of a paragraph.** A reader arriving by search hit
or deep link has no antecedent for "It", "This", "That" or "that limit". Name
the subject, even when the previous paragraph named it.

> It runs the same engine as the app. → The renderer runs the same engine as the
> app.
>
> That limit is why we wrote a second parser. (after a paragraph on the 2 GB
> file limit) → The 2 GB file limit is why we wrote a second parser.

**Nouns in place of a count.** "Both", "neither", "either", "the two" or "all
three" as a subject works when the sentence before names the things as nouns
side by side. Elsewhere the reader finds only steps, a figure or a paragraph
further back, and often more than one pair that could fit. Point to the noun
phrases the count replaces; if none exist, write the nouns.

> In the web app, click **Share** and copy the JSON. In the desktop app, save
> the session to a file. *(video)* Both hold the same JSON. → The JSON from the
> Share dialog and the saved session file contain the same session.

"Linux and macOS ship `tar`. Both accept `-z`." is fine, because the count
directly follows the sentence that names the pair.

"The same X" opening a paragraph compares against a first X that a heading or
code block may hide. Name the thing.

> The same track feeds the graph view. → The `coverage` track also feeds the
> graph view.

## Paragraph transitions

A paragraph that introduces a design or a project states the problem with the
prior state in one sentence and gives the response in the next.

**State the limitation as a limitation.** The pattern: *A is limited to X. B
removes that limit by doing Y, so it can Z.* Word the limitation generally,
because one that matches the new tool's headline features exactly reads as
back-formed.

> Version 1 opens one file at a time. Version 2 opens several, in tabs →
> Version 1 is limited to one open file at a time. Version 2 removes that limit
> by opening several files in tabs
>
> Version 1 cannot show a diff between two files. Version 2 opens files in tabs
> and shows diffs → Version 1 is limited to one open file at a time. Version 2
> opens files in tabs, so it shows diffs

**Cite or cut the narrative bridge.** A sentence about how the field moved
("teams have since shifted to monorepos", "that design fit its era") written to
motivate the turn is a claim the reader will test. Start at the limitation.

> Build tools have since moved toward incremental compilation. Our build
> recompiled every file on each change. We added a dependency graph, so it now
> recompiles only the files a change affects. → Our build recompiled every
> file on each change. We added a dependency graph, so it now recompiles only
> the files a change affects.

**Make the new thing the subject.** A paragraph introducing a new format or
tool names it in the first sentence. Keep the old tool's limitation to a clause
or fold it into the goal, and mention the old format where it enters the
mechanism, such as the file the new one is converted from.

> A viewer that reads a log file downloads the whole file to show any line
> range. We created a chunked format, which `make-chunks` generates from a log
> file. → To limit the data transferred to the line range in view, we created a
> chunked format, which `make-chunks` generates from a log file.

**Rewrite the paragraph as a unit.** A clause or sentence pushed into an
existing paragraph to keep the change small breaks the sequence the host
sentences were written in: a new subject arrives with no backward link, a
three-item list gains an example on two items, a citation is attached to the
second mention of a name. A sentence moved verbatim keeps its old defects.
Rewrite the paragraph, then read the rules against the whole.

> The process limit caps the batch size, where the server renders each
> report in a separate process because each report is an independent job →
> Each report is an independent job, so the server renders each one in a
> separate process. The operating system caps the processes per user, so a
> batch with more reports than that would exceed the cap

## Headings and labels

**Name the subject.** A teaser heading withholds it.

> The one setting nobody else has → Offline mode
>
> Spinal muscular atrophy and the exon a drug restores → Spinal muscular
> atrophy and exon 7 of SMN2

A title built on a relative clause ("the exon a drug restores") breaks three
rules at once: it withholds which exon and which drug, it packs a clause into a
[compressed noun phrase](#sentence-shapes), and its verb is a figure (see
[Write the literal word](#stance-and-agency)).

**State the finding.** A claim heading ("A hit needs the same chunk span, not
just the same bytes") tells a scanning reader what the section shows, so keep
it. Rename a heading that only gestures at a topic, and write the finding in
its place; rearranging its words leaves it as vague as before.

> What copying records costs → The cost of copying records (same heading) →
> `jbrowse text-index` copies the whole record onto every indexed word

Rename a teaser, a heading built on a pronoun ("What it says"), and one in ALL
CAPS or title case the same way.

**Name what the section contains.** A scanning reader learns little from a
heading that gives its subject agency or says what a thing is not.

> What a database answers → Contents and limitations
>
> What a card holds → Card contents
>
> What it does not do → Limitations

**Sentence case.** Capitalize the first word and proper nouns.

**Plain labels in a reference table.** A flag table is read by someone looking
one thing up.

> `--seed=<n>` | the dice → `--seed=<n>` | random seed

**Figure text.** A title, subtitle, axis label or legend entry names the
quantity plotted, in the units on the axis. Labels get the same agency verbs,
possessives and figures of speech as prose, and a title phrased as a
clause about the subject ("where its partners touch it") leaves the reader to
work out what is drawn.

> PRPH2: where its predicted partners touch it, and the variants there →
> PRPH2's predicted interface residues and ClinVar variants
>
> How much of the experimental interface the prediction finds → Share of each
> experimental interface the prediction covers
>
> Interfaces more conserved than the median surface patch (over a bar of
> percentages) → Share of complexes whose interface is more conserved than the
> median surface patch
>
> With its own copy → With a copy of itself
>
> hover a row to run them up past the variants → hover a row to draw its
> residues as columns through the variant rows

**Plain bullets.** Bold marks a term being defined, as in a glossary. Keep a
list, table or heading wherever the content has several parallel parts a reader
will scan or look up.

**A heading or label that stands alone.** A reader skimming the page reads
headings and bold prefaces and little else, so each one names its subject in
full. "The same", "both", "the two", "this", "these", "such", "other", "the
rest", "it" or "them" in a heading or label points at something the skimming
reader never read. In running text, the same words need their noun in the same
sentence or the one before; otherwise name the noun again. The first sentence of a list item follows the
same rule as a paragraph's (see [A subject named at the start of a
paragraph](#openings-and-closings)): no "It", "This" or "So" with nothing before it.

> **PIF, our answer to the same problem.** → **PIF, which we created to read
> alignments by region.**
>
> **Other views.** → **Synteny, dot plot and circular views.**
>
> ## Where the two viewers will differ → ## Where Seq\* and JBrowse will differ
>
> PIF … It indexes each alignment on both genomes, so a viewer fetches only
> what's in view on either one. (a sentence after a clause about PAF) → PIF
> indexes each alignment on both genomes, so a viewer fetches only the
> alignments in view on either genome.

**A bold preface the first sentence repeats.** Delete the repeat. A run of
narrative cut into bullets with labels ("Test documents.", "Validation.",
"Details.") reads as a form, so write it as a paragraph and keep labeled
bullets for parallel items.

> **With the GPU off.** We also measured the viewer with the GPU off. On
> short-read BAM, cold loads took as long with Canvas2D as with WebGL2. →
> **With the GPU off.** On short-read BAM, cold loads took as long with
> Canvas2D as with WebGL2.

**Table notes in the caption.** Bullets that explain a table's columns ("The
middle column has what the config sets") belong in the caption or the column
headers, where a reader looking at the table finds them.

## Comments and history

**A comment states the constraint the code satisfies,** with the measurement if
there is one. History ("used to", "the previous version", "found while
debugging") belongs in the commit message.

> reset() used to leave the Cancel button showing → reset() also hides the
> Cancel button

**Documentation describes the current behavior.** The history goes in commits
and release notes ("we switched to X after Y broke"). When a passage is wrong,
rewrite or delete it, because a new paragraph that corrects the one above
leaves both for the reader to reconcile. Replace the history with the current
fact, and keep the claim it made.

> a lot of machinery for what used to be a `for` loop → a lot of machinery for
> what a `for` loop could do instead (now claims the loop would work) → the
> largest piece of machinery in the library, in place of a sequential `for` loop

**Give the rationale in one clause.** Keep the measurement and the non-obvious
constraint, and put repeated rationale in one place with pointers to it.

> // We considered leaving the keys in fetch order, but the diff output has to
> // be stable across runs and fetch order is not, so we sort them first. →
> // Sort the keys so the diff output is stable across runs.

**Lowercase emphasis.** Put the emphasis in the wording: "the ONLY difference"
becomes "the only difference".

## Register

**Plain comparatives.** A plain unqualified comparative ("faster", "much
smaller") is fine, because a made-up or overly precise number reads worse than
the word it replaces.

**Round numbers and checkable figures.** "130,510 rows", "ranked 50th of
9,444" and "an index of 37,545 bytes against the old one's 20,622" claim an
authority the page cannot back, and they go out of date when the data or code
changes. Say which way the result went, and point at a figure, a table or a
script that shows how far. A round magnitude ("about a thousand"), a
coordinate, an identifier and a published size stay.

> The new index is 37,545 bytes against the old one's 20,622 → The new index is
> nearly twice the size of the old one

**A goal with a quantity.** "To optimize rendering" names a direction. Name the
quantity the design lowers or raises: bytes transferred, time to first draw,
memory per track.

> To optimize the rendering of alignments, we created an indexed format → To
> limit the data transferred when drawing alignments to the region in view, we
> created an indexed format

**The verb a user of the tool would say.** A verb from the program's vocabulary
("hydrates" a record, "resolves" a path, "names" a column) reads as translated.
Use identify, label, look up or fill in, and keep the internal word in code
font where it is an identifier.

> The loader hydrates each record from the cache or the database. → The loader
> fills in each record from the cache or the database.

**An abbreviation glossed at first use.**

> The output is a WAL file → The output is a WAL file, the write-ahead log the
> database appends each change to

**A description in place of a pitch.** A pitch sells the thing's capability or
standing in plain vocabulary, and the tell is a claim the reader cannot check:

- A capability boast: "does more than draw", "is not limited to alignments".
- An unquantified superlative: "the most modern GPU API", "state of the art".
- A future-potential teaser: "they could do much more".
- A novelty or priority claim: "the first tool to index CSV".

Write what the thing does. A superlative needs the measurement that ranks it,
and a priority claim needs the citation it comes before.

> The library is the most modern JSON toolkit, and it does more than parse: it
> validates against a schema, and it could do much more. → The library parses
> JSON and validates it against a schema.

**Plain words for promotion and authority.** Replace `vibrant`,
`groundbreaking`, `boasts`, `flagship`, `crisp`, `seamless`, `robust`, the
`delve` / `tapestry` / `testament` / `showcase` / `pivotal` cluster and "This
changes how we think about configuration" with what the thing does. Cite
`industry reports`, `surveys show`, "a classic" and "famously", or drop them.

**Clauses for transitions.** "Additionally", "Furthermore", "Moreover",
"Notably", "Importantly", "Ultimately" and "Overall" say a sentence relates to
the last without saying how. Delete the adverb, or write the relation as a
clause.

> Ultimately, the index is the bottleneck. → The index is the bottleneck.

**The plain verb.** Write use, simplify, let, check and make for `leverage`,
`utilize`, `streamline`, `empower`, `unlock`, `ensure` and `enable`. Drop
`comprehensive`, `crucial`, `essential`, `key`, "a variety of" and "a range of",
and add no count or list the original lacked.

> The tool leverages a comprehensive set of heuristics to ensure correctness.
> → The tool uses a set of heuristics to check correctness.

**The claim as its own sentence.** `…, highlighting how the two stages interact`
is a claim with nobody making it. Write it as a sentence or drop it.

> Scores drop after the tokenizer change because the tagger was trained on the
> old token boundaries, highlighting how the two stages interact. → Scores drop
> after the tokenizer change because the tagger was trained on the old token
> boundaries.

**Descriptions for invented labels.** "The staleness trap", "the dangerous
shape" and "config creep" read as established terms. Describe the thing the
label stands for.

**One noun per referent.** A track called a lane, then a layer, suggests three
things. Pick the noun and repeat it, along with any distinctive word reused
from earlier in the page ("quietly" in two sections).

**One referent per noun.** The reverse misleads too: "item" for a fetched
record, then two sentences later for an entry in the list below. Give the
second thing a second noun.

> Seq* gives an item its lane when its region arrives. Each item below depends
> on everything in view. → … Each value below depends on everything in view.

**Name the kind of thing.** On a page about two formats or two programs, a
bare "a document", "a config" or "the file" leaves the reader to guess which
one. Name the kind at first use, and define the short form once if the page
repeats it.

> A document holds only an id for each file. (in a reply comparing SeqViewSpec
> documents with JBrowse configs) → A SeqViewSpec document holds only an id
> for each file.
>
> Below, a *document* is a SeqViewSpec document, and a *reader* is any program
> that opens one.

**"Is" for "serves as".** Write "is" for "serves as", "stands as" and
"represents", and the literal word for "reads straight off", "tells a story",
"counterpoint", "actually" and "genuinely".

> The cache serves as the source of truth → The cache is the source of truth

## Preserve

- The claim. A rewrite that changes what a sentence asserts is worse however
  plain it reads.
- Measurements. Numbers, identifiers, file paths and the names of mechanisms
  are the content. A rewrite adds precision the original never claimed when
  "the absolute heights survive the trip" becomes "the absolute heights
  round-trip exactly"; the code has to say so.
- The mechanism. "In the same way as tool X", "each record consists of" and
  "collapses into a single run" make new claims the spec may contradict. Check
  the sentence against the spec or the code, or cut it.
- Terms the tools use for a flag or a field.
- An idiom an author uses deliberately and consistently across a corpus.
- The author's voice in a README tagline or a personal note.
- The option a design record declined, with both halves of the contrast.
- Generated prose. Fix the generator, since an edit to the output lasts until
  the next build.

## Quick scan

`scan.sh` beside this file splits the Markdown (including MDX), LaTeX,
reStructuredText and plain-text files under a path into sentences, greps each
sentence for the markers above and labels each hit with the kind of trope:
`contrast`, `negative`, `shape`, `agency`, `figure`, `gerund`, `colon`,
`apposition`, `opening`, `passive`, `history`, `register`, `pitch`, `claim`,
`number`, `float`, `coldstart`, `label`, `staccato` and `short`. Read each hit
in context.

- The scan skips YAML frontmatter, fenced code, inline code, URLs and HTML
  comments, and prunes `node_modules`, `dist`, `esm`, `build`, `.claude` and
  similar directories. In MDX it also skips `import` and `export` lines and
  the attributes of a JSX tag, and reads a `{…}` expression in text as `…`.
- A hit prints the whole sentence with the line it starts on, so a pattern
  that spans a line break still matches.
- `contrast` marks "doesn't just" and a sentence that opens on "It's not a",
  "This is not the" and the like, the first half of "It's not X. It's Y."
  "This is not supported" passes.
- `agency` marks a subject other than a person or pronoun (user, reader,
  developer, we, they and the like) that knows, remembers, forgets, wants,
  understands, cares, believes, decides or insists.
- `agency` also marks a patch, log, file, spec, schema or header that records,
  describes, tells, expresses, encodes or captures, and a document, file,
  config or other data object that leaves something to someone ("the document
  leaves the URL to the host").
- `figure` marks the figures in the [Literal](#stance-and-agency) table that
  `agency` does not: lands in, lives in, collapses to, a knob, and price words
  for work ("what a change costs", cheap, expensive, pays for).
- `gerund` marks a sentence whose subject is an act ("Passing the cache
  collapses the reads"), which then performs the verb.
- `float` marks an origin statement ("was created for") or a "where that work
  is largest" generality.
- `claim` marks a comparison to another tool ("in the same way", "similar to"),
  which needs checking against that tool's documentation.
- `pitch` marks boasts, superlatives, teasers and priority claims. A
  superlative that reports a measurement is fine.
- `number` marks a number grouped in thousands or with two or more decimal
  places, but not a version after a tool name ("Python 3.10").
- `coldstart` marks a paragraph or list item that opens on a pronoun, a demonstrative, a
  count such as "Both" or "The two", or a sentence-initial "So", "And" or
  "Hence". A paragraph after a list that opens on "These" is usually fine.
- `label` ignores a heading's `{#anchor}` id. It marks a heading or bold
  preface (`**…**`, `\textbf{…}`, `\section{…}`) with a word that points
  outside it (same, both, the two, this, these, such, other, rest, it, them or
  they), and a heading that opens on "What".
- `staccato` marks a paragraph or bullet with three sentences in a row of six
  words or fewer.
- `short` marks a sentence of seven words or fewer, with no code or link, in a
  paragraph of two or more sentences: a candidate verdict sentence. A citation
  ending in a year ("Stankey et al. (2024).") is skipped, as is a sentence
  opening on "See", "For example", "Returns", "Run" or "Use". A sentence does
  not end at an author's initial ("Li H.") or a menu label's ellipsis
  ("**Y axis... → Clip**").
- `history` matches ALL-CAPS emphasis words such as NOT, ONLY and SAME, but
  not inside a hyphenated abbreviation ("T-ALL").

```sh
# installed as a plugin
bash "$CLAUDE_PLUGIN_ROOT"/skills/anti-ai-writing-tropes/scan.sh docs/
# copied into ~/.claude/skills
bash ~/.claude/skills/anti-ai-writing-tropes/scan.sh docs/
# hit counts per file and per label, across repos
bash ~/.claude/skills/anti-ai-writing-tropes/scan.sh --summary ~/src/*/
```

`test/run.sh` checks the patterns against a fixture after an edit.
