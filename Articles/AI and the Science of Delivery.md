---
type: article
publisher: "[[Substack]]"
url: https://elliotduff.substack.com/p/ai-and-the-science-of-delivery
date: 2026-10-27
related:
  - "[[Who is actually going to build the box?]]"
  - "[[The Clever Country That Made Two Mistakes]]"
  - "[[Triage Before Concierge]]"
  - "[[Where have all the projects gone?]]"
  - "[[The Directory is Dead. Long Live the Directory]]"
  - "[[Close But No Cigar]]"
  - "[[The Provenance War We Are Losing]]"
  - "[[The Salience War We Are Losing]]"
  - "[[The SERD Recommendation Nobody Talks About]]"
  - "[[Publish and Perish]]"
references:
  - "[[KISTI APOLLO 2.0]]"
  - "[[2026 SCOPR 2025 – Survey of Commercialisation Outcomes from Public Research]]"
---
>Everyone is asking what AI will do to scientific discovery. Few are asking what it will do to the delivery of science.

This article was written with the assistance of Claude AI, and is capstone article between the [the Knowledge Series](https://elliotduff.substack.com/p/the-knowledge-series) and [the Salience Series](https://elliotduff.substack.com/p/the-salience-series)

![[Published/Images/science_of_delivery_header.jpg]]
*Discovery, delivery, adoption, and the story of who made it. AI can help navigate all four.*

---

On a shelf at home I have a box. It's a ruggedised field computer, built more than twenty years ago to drive a mining vehicle autonomously through underground tunnels. I wrote the software that ran on it.

The box taught me one of the most important lesson of my career. After we had built the prototype and proved it worked in the field, the hardest question wasn't technical. It was this:

*Who is going to build the next box?*

In that case, we found an answer. We created a company, which was later acquired by Caterpillar, and the technology lives on in Cat MineStar Command for Underground. In many other projects, we didn't. The IP was abandoned, or commercialised offshore, or handed to a company without the capacity to take it on. I wrote about this in 2022 [1].

In the same article, I mentioned an idea I had come across on ABC Radio National, and then in a World Bank blog: the *science of delivery* [2]. Its message was simple. The world has invested heavily in *what* to deliver, and far too little in *how* to deliver it. As a result, good solutions often fail to reach the people they were meant to help.

We talk a great deal about the delivery of science. 
We talk very little about the science of delivery.

A delivery system needs to know what exists, who could use it, and where it came from. Those are not separate information problems. They depend on the same connected record.

Four years on, AI is everywhere. And we are repeating the mistake the World Bank warned about.

## AI is being aimed at the "what"

Look at where the attention is going.

In the United States, the Genesis Mission, established by executive order on 24 November 2025, directs the Department of Energy to harness AI across the national laboratories to accelerate scientific discovery [3]. Around the world, AI "co-scientists" are proposing hypotheses, designing experiments and analysing results.

Australia's own policy documents follow the same pattern. The 2026 National Research Infrastructure Roadmap Exposure Draft describes AI this way: "AI connects researchers to data, collections, literature, tools, simulators, instruments and people" [4]. Researchers. *Ambitious Australia*, the final report of the Strategic Examination of R&D, treats AI as an enabling technology to invest in [5]. But neither it nor the Roadmap makes AI-enabled research delivery a central strategic objective. Neither asks how AI could connect the country's research capabilities to unmet demand, or how Australia might capture more of the value created.

All of this is about the *what*: making science faster, cheaper and more productive.

Almost none of it is about the *how*.

## Three conversations about AI and research

I found three conversations that use the same words but aim at different things:

- **AI for discovery:** using AI to produce knowledge.
- **AI adoption:** getting AI technologies into use.
- **AI for research delivery:** using AI to improve how research reaches application and use.

In practice they overlap: an AI co-scientist still has to be adopted, and so does an AI that delivers research. But their purposes differ, and so does the attention they receive.

**AI for discovery** is by far the largest: the co-scientists, national laboratory programs and research infrastructure plans described above [3] [4].

**AI adoption** treats AI as the *thing being delivered*. The OECD has published extensively on it [6]. Australia's National AI Plan, released in December 2025, makes adoption and skills one of its three goals [7], building on the AI Adopt Program's centres for small and medium businesses [8]. Howard's ecosystem work sits here too [9]. Even when a 2020 *npj Digital Medicine* paper called for a "delivery science" for AI, it meant delivering AI into hospitals [10]. In this case, AI is the cargo, not the vehicle.

**AI for research delivery** is the smallest, and the subject of this article: using AI to connect research capabilities with unmet needs, identify pathways to application, support adoption, and learn from what happens after transfer. It is about improving the research-to-application system itself. The pieces exist: a 2025 *Journal of Technology Transfer* paper proposes AI-driven hubs for university–industry knowledge flow [11]; technology transfer offices use AI, mostly for paperwork such as prior art and contracts [12]; healthcare researchers are applying AI to implementation [13]; and Korea, as we'll see, is ahead of the literature [14].

What I did not find was a comparable national strategy for using AI to transform the delivery of publicly funded research as a connected system. That is where the opportunity is.

## Why this matters more than ever

If AI makes discovery faster and cheaper, but delivery does not improve, we risk growing the backlog faster than we grow the impact.

Australia already knows this problem. In the 2026 Global Innovation Index, it ranks 18th for knowledge creation but 50th for knowledge diffusion [15]. The gap has narrowed since I first wrote about it (24th and 78th), but it is still wide. AI aimed only at creation risks widening the underlying imbalance.

Commercialisation tells a similar story. In 2025, Australian research organisations spent $15.8 billion on research and earned $336 million in commercialisation revenue, about 2%, a figure lifted by a single exceptional deal, Sanofi's acquisition of the University of Queensland spinout Vicebio [16]. Revenue is a poor proxy for impact; most public research value flows through graduates, published knowledge and unlicensed use, and income should not be the test of research [17]. But as a signal of how well research reaches those who could build on it, the figure points the same way.

There is a second reason. As AI lowers the cost of producing and reproducing knowledge, more of its value shifts to whoever can connect it to a use. Howard makes a similar point about AI itself: the model earns commodity returns, and the value goes to whoever builds the complements [9]. Discovery will keep its value, but connection becomes an increasingly important source of it.

## What AI could do for delivery

Delivery has always been limited by people. Knowledge Commercialisation Australasia's (KCA) 2025 survey counted 333 commercialisation staff supporting 38,481 researchers across 56 Australian organisations: roughly one for every 115 [16]. Respondents describe "constrained access to investors and industry partners", and KCA calls for "improved connections to investors, industry, early customers and specialist networks". The report does not mention AI.

I have seen this from the inside. As one of four product managers at CSIRO's Data61, I helped identify 415 products on a Jira Kanban board: more than 100 each. Finding out what existed was hard enough. Working out who could take each one to market was beyond us.

Hiring alone is unlikely to close that gap. But AI is a tool that can scale. It doesn't replace the people who deliver; it extends their reach across the whole system. There are at least five places it could help:

1. **Matching needs to capability.** Translating a problem described in plain language into possible capabilities, across every provider. I have called this *triage* [18].
2. **Translating between languages.** A researcher writes "simultaneous localisation and mapping"; a mine manager asks "where is the vehicle underground?"
3. **Finding the next builder.** Finding the next builder begins as a search problem, and AI can search far more widely than any contact list. Securing one is an organisational and commercial problem.
4. **Tracing what happened.** Which projects led to products, and where did the IP go? Delivery can't become a *science* without that evidence.
5. **Telling the story.** Explaining to the public, in their own terms, what their research delivered.

## Someone is already doing part of it

On 22 October 2026, South Korea's KISTI launched APOLLO 2.0, an AI platform that works in both directions: give it a company's profile and it recommends publicly funded research; give it a research result and it identifies companies, products and markets that could use it, explaining its recommendations [14]. Korea built it because only around one in five transferred public technologies generates revenue, and, as a ministry official put it, there are physical limits to connecting technology with the market using only a limited number of specialists [19].

It is too early to know whether APOLLO improves that rate; a recommended match is not a commercial success. What it demonstrates is the capability, and a lesson. APOLLO is an AI application built on a national record of research, technologies, organisations and potential users. The model matters, but so does the infrastructure that makes it useful.

## The catch: delivery needs a record

AI can only connect what it can find. Korea spent years building a national R&D information system of connected projects, papers, patents and companies, and APOLLO's recommendations can only be as good as those records.

Australia doesn't have that connected foundation at a national level. It funds well over a thousand new research projects every year, and keeps no central registry of them [20]. The records that exist are scattered across agencies, universities and dozens of separate platforms [18].

So the first step in an Australian science of delivery is not an AI model. It's a directory: a connected, open record linking research projects, outputs, organisations and users, showing who built what, who funded it, and what happened next. By directory I don't mean another website. I mean a shared, federated data layer that links the records institutions already hold, so that people and AI systems can search across them.

The same record that lets AI connect research to its users also keeps the names of the people and places that created it. Without it, AI will simply accelerate the creation of knowledge that nobody can find.

It is important to note that a directory would be the foundation, not the finished delivery system. To make delivery a science, we would need to learn which connections lead to use, which fail, and why. Did the recipient have the capability to build? Was the technology ready? Were procurement, finance or licensing the obstacle? AI could help identify patterns, but the system would need to record outcomes, not just introductions.

That's the first catch. There's a second.

## The second catch: delivery without a name

This one is harder to see.

Solving the science of delivery may be good for the world. It is not automatically good for the nation, institution or person who created the science.

AI is becoming very good at producing answers from knowledge. It is much less reliable at preserving where that knowledge came from. When an AI system answers a question, it synthesises: the answer arrives, but the origin often doesn't. I have seen both sides of this. ChatGPT correctly credited my team as the inventors of Zebedee, because iwiki.au had recorded it [21]. But an AI asked about Australian wave energy missed UniWave200, a world-leading Australian demonstration, entirely [22].

The same thing happens without AI. The underground navigation system from the box on my shelf runs in mines around the world under another company's name [23].

Gardasil is perhaps the clearest example. The virus-like particle technology behind it was pioneered at the University of Queensland by Ian Frazer and Jian Zhou in 1991. UQ's commercialisation company, UniQuest, licensed it to CSL, which sublicensed it to Merck in 1996 while keeping the Australian and New Zealand rights [24]. Researchers in the United States made parallel contributions, and Merck did the development and clinical trials. By any measure, this is a remarkable example of research reaching public use.

Yet the Wikipedia entry for Gardasil opens by saying it "was developed by Merck & Co." The University of Queensland first appears in the History section, about four-fifths of the way down the page [25]. AI repeats the pattern. When I asked Google who developed Gardasil, its AI answer was:

> "The Gardasil HPV vaccine was developed by the pharmaceutical company Merck & Co., utilizing foundational virus-like particle technology discovered and patented by researchers Doug Lowy and John Schiller at the National Cancer Institute (NCI), alongside early research contributions from scientists like Dr. Ian Frazer and Dr. Jian Zhou."

The problem is not simply whether the answer is correct. It is whether it makes the different contributions legible. The answer distinguishes foundational research from vaccine development, but leaves the relationship between the contributions unclear. Merck's development work was real, and so was Lowy and Schiller's. But Frazer and Zhou appear only as "early research contributions", and the University of Queensland, where the work began in 1991, is absent. How an answer distinguishes discovery, development and manufacture shapes who readers recognise as central, and for many people the AI's answer is becoming the record.

The knowledge was delivered. The story of where it came from is much harder to find.

That matters, because when you lose the narrative, you lose salience. If Australians cannot see what their research has delivered, it becomes harder to sustain public understanding of its value, and ultimately the case for continued investment. I have called this the salience war, and science is currently losing it [26]. *Ambitious Australia* recognised this. Its final recommendation, Recommendation 20, calls for "a national narrative that persistently demonstrates the benefits of RD&I to the community here and abroad". But a narrative needs a record of who did what. When the IP leaves, the story leaves with it, unless someone has written it down [27].

So an Australian science of delivery has to deliver two things at once: the knowledge, and the record of who created it. AI makes the first easier. Only deliberate provenance protects the second. Attribution does not guarantee that Australia captures the economic value. But without a durable record of its contribution, even successful delivery can become invisible to the public that helped fund it. That is why attribution matters more, not less, in an age of AI [28].

## Who will build the delivery system?

More than twenty years ago, my question was who would build the next box.

Today, the question is bigger. Who will build the system that delivers Australian research to the people who could use it?

This is the challenge for Australia's National Research Infrastructure. As I argued during the consultation on the 2026 Roadmap, NRI has been designed primarily for one stakeholder, the researcher. If it is to deliver, it must also serve the people who could use research: technology transfer offices, companies, investors, government and the public [29].

The next National Research Infrastructure Roadmap should explicitly recognise research delivery as an infrastructure function: connecting existing records, supporting demand-led discovery, and tracking use and provenance across institutions. That does not require a new central platform. It requires the records Australia already holds to be linked and maintained, with public metadata open by default and appropriate controls for confidential information.

The World Bank's warning still stands. We have invested heavily in what to deliver. AI is about to make the *what* much cheaper and faster. If we don't invest in the *how*, our capacity to produce knowledge will grow faster than our capacity to put it to use. And if we invest in the *how* without recording the *who*, the world may benefit while Australia forgets what it built.

Everyone is asking what AI will do to scientific discovery.

We should also be asking what AI will do to the discovery of science: who finds it, who uses it, and who gets remembered for creating it.

## Postscript

After publishing, I asked several AI assistants the same question. Several named Ian Frazer and Jian Zhou at the University of Queensland. I was heartened.

But the answers also showed where the real difficulty lies: the difference between *invented* and *developed*. Ask who *invented* Gardasil and you are asking about the science. Ask who *developed* it and you are asking about clinical trials, manufacture and regulatory approval. Merck is a fair answer to that question. But it is not the whole answer.

I suspect that, where they got it right, it was less because they understood the distinction than because the record of Frazer and Zhou's work is unusually visible: the papers, the patents, the awards, the years of media coverage.

That is reassuring for Gardasil, and a warning for everything else. Where the record is thin, AI will credit whoever is most visible. Discovery, development, manufacture and delivery are different contributions, often made by different people in different countries. AI can only keep them apart if the record does.

So I made one small change: I added the Gardasil article to Wikipedia's Australian inventions category, alongside its existing listing as a drug developed by Merck. Both are true. The record should say so.

The experience has also convinced me that I need to use semantic links in my own Innovation Directory of Australia (iwiki.au), so that the difference between who invented something and who developed it is recorded, not left for AI to infer.

We can't expect miracles from AI. We need to curate the data it finds.

---

## References

[1] Duff, E. (2022). "Who is actually going to build the box?" *LinkedIn*. https://www.linkedin.com/pulse/who-actually-going-build-box-elliot-duff

[2] World Bank (2013). "So what exactly is the 'science of delivery'?" *Development Talk blog*. https://blogs.worldbank.org/developmenttalk/so-what-exactly-is-the-science-of-delivery

[3] Morrison Foerster (2025). "Executive Order Establishes 'Genesis Mission' to Accelerate AI-Driven Scientific Discovery." https://www.mofo.com/resources/insights/251211-executive-order-establishes-genesis-mission

[4] Department of Education (2026). *2026 National Research Infrastructure Roadmap: Exposure Draft for Public Consultation*, p. 58. https://www.education.gov.au/national-research-infrastructure/resources/2026-nri-roadmap-exposure-draft

[5] Department of Industry, Science and Resources (2026). *Ambitious Australia: Strategic Examination of Research and Development, Final Report*. https://www.industry.gov.au/publications/ambitious-australia-strategic-examination-research-and-development-final-report

[6] OECD/BCG/INSEAD (2025). *The Adoption of Artificial Intelligence in Firms: New Evidence for Policymaking*. https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/05/the-adoption-of-artificial-intelligence-in-firms_8fab986b/f9ef33c3-en.pdf

[7] Ayres, T. and Charlton, A. (2025). "National AI Plan: Empowering all Australians." Ministerial media release, 2 December 2025. https://www.minister.industry.gov.au/t-ayres/media/national-ai-plan-empowering-all-australians

[8] Husic, E. (2023). "Supporting Australian businesses to adopt AI." Ministerial media release. https://www.minister.industry.gov.au/ministers/husic/media-releases/supporting-australian-businesses-adopt-ai

[9] Howard, J. H. (2026). "Turning AI into Productivity: Lessons from 110 Innovation Ecosystems." *Acton Institute*. https://www.actoninstitute.au/post/turning-ai-into-productivity-lessons-from-110-innovation-ecosystems

[10] Li, R. C., Asch, S. M. and Shah, N. H. (2020). "Developing a delivery science for artificial intelligence in healthcare." *npj Digital Medicine*, 3, 107. https://doi.org/10.1038/s41746-020-00318-y

[11] Arya, V., Saraf, A., Chichkanov, N., Papa, A. and Romano, M. (2025). "AI-enhanced competency transfer hubs: a conceptual framework for university-industry engagement and knowledge sharing." *The Journal of Technology Transfer*, 51(2), 682–712. https://doi.org/10.1007/s10961-025-10233-7

[12] Uygur, B. and Ferguson, S. (2024). "Will Artificial Intelligence Shape the Future of Technology Transfer? A Guide for Licensing Professionals." *Les Nouvelles*, Licensing Executives Society International. https://lesi.org/article-of-the-month/will-artificial-intelligence-shape-the-future-of-technology-transfer-a-guide-for-licensing-professionals/

[13] Younas, A. and Reynolds, S. S. (2024). "Leveraging Artificial Intelligence for Expediting Implementation Efforts." *Creative Nursing*, 30(2), 111–117. https://doi.org/10.1177/10784535241239059

[14] ZDNet Korea (2026). "KISTI launches AI-based science and technology commercialisation platform APOLLO 2.0" (in Korean). https://zdnet.co.kr/view/?no=20261021114302

[15] WIPO (2026). *Australia ranking in the Global Innovation Index 2026*. https://www.wipo.int/edocs/gii-ranking/2026/au.pdf

[16] Knowledge Commercialisation Australasia (2026). *SCOPR® 2025: Survey of Commercialisation Outcomes from Public Research, Summary Report*. https://www.techtransfer.org.au/public/232/files/SCOPR/KCA_SCOPR_survey_report_2026(2025_data)_Final.pdf

[17] Duff, E. (2026). "The Clever Country That Made Two Mistakes." *Substack*. https://elliotduff.substack.com/p/the-clever-country-that-made-two

[18] Duff, E. (2026). "Triage Before Concierge." *Substack*. https://elliotduff.substack.com/p/triage-before-concierge

[19] Money Today (2026). "'AI Matchmaker' Connecting National R&D with Demand-Side Companies… 'Apollo' Fully Operational." https://www.mt.co.kr/en/future/2026/10/22/2026102204174785111

[20] Duff, E. (2026). "Where Have All the Projects Gone?" *Substack*. https://elliotduff.substack.com/p/where-have-all-the-projects-gone

[21] Duff, E. (2026). "The Directory Is Dead. Long Live the Directory." *Substack*. https://elliotduff.substack.com/p/the-directory-is-dead-long-live-the

[22] Duff, E. (2026). "Close But No Cigar." *Substack*. https://elliotduff.substack.com/p/close-but-no-cigar

[23] Duff, E. (2026). "The Provenance War We Are Losing." *Substack*. https://elliotduff.substack.com/p/the-provenance-war-we-are-losing

[24] National Health and Medical Research Council (2023). "GARDASIL® HPV vaccine: impact case study." https://www.nhmrc.gov.au/about-us/resources/impact-case-studies/gardasilr-hpv-vaccine

[25] "Gardasil." *Wikipedia* (accessed October 2026). https://en.wikipedia.org/wiki/Gardasil

[26] Duff, E. (2026). "The Salience War We Are Losing." *Substack*. https://elliotduff.substack.com/p/the-salience-war-we-are-losing

[27] Duff, E. (2026). "The SERD Recommendation Nobody Talks About." *Substack*. https://elliotduff.substack.com/p/the-serd-recommendation-nobody-talks

[28] Duff, E. (2026). "Publish and Perish." *Substack*. https://elliotduff.substack.com/p/publish-and-perish

[29] Duff, E. (2026). "National Research Infrastructure Roadmap." *LinkedIn*, 22 October 2026. https://www.linkedin.com/posts/elliotduff_saliencewar-nriroadmap-ncris-share-7518925969194147840-z8m8
