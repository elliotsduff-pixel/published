---
type: article
publisher: "[[Substack]]"
url: https://elliotduff.substack.com/p/the-directory-is-dead-long-live-the
date: 2026-10-22
related:
  - "[[Close But No Cigar]]"
  - "[[In the Wrong Format]]"
  - "[[Why Don't We Know This?]]"
  - "[[The Data War We Are Losing]]"
  - "[[Australia is Building an AI Engine on the Wrong Fuel]]"
  - "[[From Graphs to Paragraphs]]"
---
Existing Is No Longer the Same as Being Present

This article was written with the assistance of Claude AI, and is part of [[The Knowledge Series]].

![[Published/Images/Gemini_Generated_Image_mtju6pmtju6pmtju.jpeg]]

---

In 1997 I built my own staff page. Nobody asked me to. I wanted my work to be findable, and a page on the web was how you were found.  A little later, our research group's website filled up with links — to related groups, shared resources, collaborators. We understood, without anyone explaining it, that those links made us discoverable. To be linked to was to exist. We were, in a small and unwitting way, curating a directory.

Then search took over, and we stopped thinking about it. Discoverability became an algorithm's problem. For two decades it stayed solved. Until recently, it wasn't.

I asked an AI system one open question: "What is the state of wave energy in Australia?"[1]

The answer was competent. [Carnegie's CETO.](https://carnegiece.com/ceto-technology/) The M4 demonstrator at UWA. It did not mention UniWave200 — one of Australia's most significant completed wave energy demonstrations. TRL 8 on the nine-point [Technology Readiness Level](https://en.wikipedia.org/wiki/Technology_readiness_level) scale — a full-scale prototype proven on a working grid. Its performance analysed by the US Department of Energy's Pacific Northwest National Laboratory in a peer-reviewed paper. Freely published, for years, on the well-built website of [ARENA, the Australian Renewable Energy Agency.](ARENA, the Australian Renewable Energy Agency.)

The knowledge wasn't missing. It wasn't paywalled. It was published, maintained and open. Yet the AI's answer behaved as if it barely existed.

When I looked into why — I wrote about it at length elsewhere — the failure seemed less about publication than about how the public record was connected, and what those connections made visible. My working diagnosis was that UniWave200 had too few inbound links — the old signal — and too little explicit structure to compensate.

## The Search Bargain

In 2001, Yahoo still called itself a directory. You weren't searching the web — you were browsing a hierarchy a person had built. Arts. Business. Computers. Recreation. Someone had read a website, decided what it was, and filed it. [DMOZ, the Open Directory Project](https://en.wikipedia.org/wiki/DMOZ), crowdsourced the same idea: tens of thousands of volunteer editors, each making a small judgment about what a page was and where it belonged.

Then Google won — not by curating better, but by not curating at all. [PageRank](https://en.wikipedia.org/wiki/PageRank) exploited the web's link structure, treating links as signals of a page's importance. The approach scaled without human editors, and for finding things it was simply better. By the mid-2000s the directories were relics. DMOZ shut down in 2017, long after most people had stopped using it. 

The bargain was reasonable. We traded curation for scale — "someone read this and can vouch for it" for "many things point at this, so it's probably relevant." 

For twenty years the trade paid off.

What we didn't notice is that popularity was never understanding. Search never knew what a page *meant*. It didn't need to. It put things in front of you and let your judgment do the understanding. Search delegated meaning to the reader and called it efficiency.

Someone did notice. In 2001, Berners-Lee proposed the [Semantic Web](https://en.wikipedia.org/wiki/Semantic_Web): tag everything with machine-readable meaning, so computers could reason over relationships rather than just follow links. It identified a problem that would become much more consequential two decades later. But it asked the whole web to do the work before anyone had a reason to. There was no payoff for structuring a page Google could already find, so almost nobody did. Structure that costs effort and pays nothing gets skipped.

One particularly successful descendant emerged from the Semantic Web community. [Semantic MediaWiki](https://en.wikipedia.org/wiki/Semantic_MediaWiki) showed how structured data could live inside an editable wiki; [Wikidata](https://en.wikipedia.org/wiki/Wikidata), launched in 2012, turned it into a shared knowledge base anyone could edit. What made people contribute wasn't semantic correctness. It was an immediate, visible payoff: a query that dropped straight back into a page. Wikidata now holds over a hundred million entities, demonstrating that a shared, machine-readable knowledge base can operate at enormous scale. 

## The AI Problem

AI removes the reader's step. It doesn't hand you ten blue links and wait. It reads for you, synthesises for you, and hands you a conclusion. Something still has to do the comprehension a directory editor once did — and now it's the machine, working from whatever structure it can find.

On structure, most of the public record has nothing to offer. UniWave200 is a case in point. Too little around it told a machine how the pieces related: who built it, what it built on, why it mattered next to the fifty other things competing for the same paragraph of a synthesis. Link-counting still works as a filter. It no longer works as a source of meaning. 

And meaning is what AI synthesis runs on.

This is the incentive the Semantic Web never had, and that Wikidata found early, in miniature — now offered to everyone. Structure a page well and it is far more likely to be found, weighted and cited correctly. Structure it badly and it doesn't vanish from the web. It vanishes from the answer, which for most readers is the same thing.

Search killed directories because finding became cheap.

AI is reviving them because understanding is expensive again.

Concretely, AI systems need not more pages but more *structure* — named entities, dated relationships, explicit [provenance](https://en.wikipedia.org/wiki/Provenance). A well-curated, wiki-based knowledge graph can make those relationships visible to both humans and machines.

A PDF can contain all the facts. It rarely makes the relationships between them explicit in a form a machine can reliably traverse.[2]

This isn't a private theory. Researchers have named it [Generative Engine Optimization](https://en.wikipedia.org/wiki/Generative_engine_optimization), and the marketing industry adopted it within a year: structuring content around explicit statistics, quotations and cited sources lifted a page's visibility in AI-generated answers by up to 40 %.[3] 

Computer scientists are converging from the other side: explicit graph structure measurably improves what a model retrieves and reduces hallucination.[4] 

GEO is about *ranking* — whether a page gets cited.

The graph research is about *quality* — whether a body of knowledge can be understood at all. 

Neither asks what this series asks: what happens to a *nation's* knowledge — its research, its provenance, the record of what it built — when nobody is responsible for making it legible to the machine that now mediates access to all of it. 

That national question rests mainly on quality, not ranking.

A brand that loses the optimisation game loses market share.

A nation that loses it - loses its own memory.

## Shown, Not Known

There is a complication, and it matters.

Wikipedia occupies an unusual position. Its contents have been widely represented in the data used to train language models, so some of its knowledge may already be embedded in their parameters. Most specialised public records — this article, [iwiki.au's UniWave200 page](https://iwiki.au/index.php/UniWave200_King_Island_Project), ARENA's reports — have no comparable assurance. Their contents must be retrieved, selected and interpreted at the moment a question is answered. Wikipedia is, in part, *known*. Most of the record can only be *shown*. And even being known isn't enough. [*Duboisia myoporoides*](https://en.wikipedia.org/wiki/Duboisia_myoporoides) — the Australian plant behind the D-Day motion-sickness pills — has a Wikipedia entry, but it is filed as botany, and the industry Australia built around it survives as a few orphaned sentences.[5] 

Absorbed, but shelved in the wrong section of the library.

The old directory was an *address book*. A Yahoo entry was a title, a line of description and a link — a pointer that said *the thing you want is over there*. The meaning lived at the far end of the link, waiting for a person to read it. The new directory can't work that way, because AI often doesn't travel to the far end of the link. It works from whatever structure has been made explicit *about* the thing. So the directory has to carry the meaning the old one only pointed at. Not "UniWave200 — a wave energy project, see link," but facts a machine can traverse: UniWave200 *is a* wave energy converter, *developed by* Wave Swell Energy, *deployed at* King Island, *reached* TRL 8, *analysed by* the US Department of Energy's Pacific Northwest National Laboratory.

Record those relationships and you are no longer listing entries — you are drawing edges between nodes. A directory catalogues things. The moment it records how they connect, it becomes a [knowledge graph](https://en.wikipedia.org/wiki/Knowledge_graph). A knowledge graph makes relationships explicit, giving AI systems a structure they can traverse when retrieving evidence, connecting facts and constructing an answer. What doesn't change is the human at the centre. Take two claims: that UniWave200 reached TRL 8, and that Zebedee, the handheld 3D mapping system, was invented by the team credited with it. AI cannot establish those claims from the graph alone. Someone who knows the subject has to assert them and stand behind them.

## Long Live the Knowledge Graph

Knowledge graphs themselves aren't new. Google launched its own in 2012 — the box of structured facts beside your search results. Enterprises have run them for longer, wiring together products, customers and suppliers so software can reason over the connections. For a decade, a knowledge graph was something a large company built for itself, closed and pointed inward.

What's changed is the demand. 

As AI agents began needing structured context, organisations raced to build knowledge graphs of their own operations. The rush proves two things. The incentive is real — firms are building these graphs because their own AI needs them. But the incentive stops largely at the property line. Each company has a reason to model its own products, customers and operations so its own AI can answer well about its own business.

Public knowledge has a different problem. Its benefits are distributed, its ownership is fragmented, and responsibility for maintaining the connections between discoveries, people, projects and products is scattered across institutions. Governments fund research databases. Universities maintain repositories. Agencies publish reports. But no one is accountable for making the national record of what Australia has learned, built and contributed legible as a connected body of knowledge.

Nobody needs to own the commons for it to matter. But it does need maintaining.

I know the public version works because I built one — over two years ago, on no authority at all, long before I had a theory for it.

I started [The Innovation Wiki of Australia (iwiki.au)](https://iwiki.au/) to document innovation provenance — so that Australian innovation history wouldn't disappear the way CSIRO's own Zebedee page disappeared within a month of being published.[6] I built it for the common good, and for selfish reasons: I wanted an AI, when asked who invented something, to get the answer right.

It did. ChatGPT named me and my team as Zebedee's inventors.[7] Its source wasn't CSIRO, IEEE or any government site. It was my iwiki.au — which it called "a specialised knowledge graph for Australian robotics and CSIRO history," adding that I had "accidentally built a very effective corpus for AI-assisted historical retrieval."

It was not accidental. I built it around named entities, explicit relationships and chronology because I wanted machines to find and connect the information. I had no theory about retrieval-augmented generation — just a grudge against disappearing web pages and thirty-six years of stubbornness. The theory came later.

One anecdote isn't the argument. To a person, iwiki.au looks like a directory — pages, categories, links. To a machine, it is a knowledge graph. That is the way this decade's directories have to be built: for humans to curate and machines to navigate. The format changed. The job didn't.

Look at what UniWave200 showed. Australia's knowledge can exist, be public, be authoritative, sit on a well-built government website open to anyone — and still be absent from the machine-mediated version of reality that people, and increasingly institutions, now treat as the record. Existing is no longer the same as being present. That gap between a nation's knowledge and its legibility to the systems that now mediate all knowledge is not one person's to fill with a wiki. It is national infrastructure that does not yet exist, and nobody's job to build.[8]

iwiki.au covers robotics and CSIRO history — one person's corner of one country's innovation record, offered as proof the method works, not as the solution. Scaling it to a nation isn't a matter of more stubbornness. It means deciding that keeping a country's knowledge present, not merely published, is a responsibility someone actually holds — with the authority to vouch for the record, and the independence to protect it from whoever has the most to gain from shaping it. Which is the next question, and the harder one: not *how* the new directory gets built, but *who* is responsible for keeping the knowledge inside it alive.

The directory is dead. Long live the directory.

---

## Postscript

A technical confession first. iwiki.au runs on [MediaWiki](https://en.wikipedia.org/wiki/MediaWiki), the software behind Wikipedia — not on Semantic MediaWiki. Its structure lives in how pages are named, linked and categorised, not in machine-readable statements. A migration to Semantic MediaWiki is the obvious next step, and one that should be undertaken. But that is not where this started.

On Australia Day 2024, I called on Australians to add our innovations to Wikipedia.[9] When I tried it myself, I found how hard it can be. A Wikipedia page needs published reference material, and for many Australian innovations that material has been removed or was never created. We don't tell our own stories. Without the reference material, there is no Wikipedia page.

That is when I decided to build my own website — one where I had editorial control. Over time, I hoped, with the right support, it might become the reference material Wikipedia needs.

It was only when I discovered that AI was finding my pages that I went down the rabbit hole of knowledge graphs. The idea resonated immediately. I have always been interested in graphs. In fact, it is the way I think.[10]

---

## References

[1] Duff, E. (2026). "Close But No Cigar." *Substack*. https://elliotduff.substack.com/p/close-but-no-cigar

[2] Duff, E. (2026). "In the Wrong Format." *Substack*. https://elliotduff.substack.com/p/in-the-wrong-format

[3] Aggarwal, P. et al. (2024). "GEO: Generative Engine Optimization." *KDD '24*, pp. 5–16. https://doi.org/10.1145/3637528.3671900

[4] Edge, D. et al. (2024). "From Local to Global: A Graph RAG Approach to Query-Focused Summarization." arXiv:2404.16130. See also "Less is More: Denoising Knowledge Graphs for RAG," arXiv:2510.14271 (2025); "SRAG: RAG with Structured Data Improves Vector Retrieval," arXiv:2603.26670 (2026).

[5] Duff, E. (2026). "Why Don't We Know This?" *Substack*. https://elliotduff.substack.com/p/why-dont-we-know-this

[6] Duff, E. (2026). "The Data War We Are Losing." *Substack*. https://elliotduff.substack.com/p/the-data-war-we-are-losing

[7] Duff, E. (2026). "My Second Attempt at EgoPrompting." *LinkedIn*. https://www.linkedin.com/posts/elliotduff_a-second-attempt-at-ego-prompting-ugcPost-7464800256703004672-vgZE

[8] Duff, E. (2026). "Australia is Building an AI Engine on the Wrong Fuel." *Substack*. https://elliotduff.substack.com/p/australia-is-building-an-ai-engine

[9] Duff, E. (2024). "Australia Needs You." *LinkedIn*. https://www.linkedin.com/posts/elliotduff_techcringe-hiddeninnovation-madeinaustralia-activity-7156834605814210561-3D9y

[10] Duff, E. (2026). "From Graphs to Paragraphs." *Substack*. https://elliotduff.substack.com/p/from-graphs-to-paragraphs
