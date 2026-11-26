---
type: article
publisher: "[[Substack]]"
url: https://elliotduff.substack.com/p/residency-is-not-sovereignty
date: 2026-11-18
tags: [sovereign-ai, data-centres, innovation-policy]
related:
  - "[[Does anyone remember Amoeba?]]"
---

# Residency is not sovereignty

>Australia is counting megawatts and calling it sovereignty. 
>But building computing capacity in Australia is not the same as controlling it.

*This article was written with the assistance of Claude AI.*

![[Gemini_Generated_Image_xvf7jbxvf7jbxvf7.jpeg]]


## Land, power and water

A $32 billion, 2.16 gigawatt data centre has been announced on the Darling Downs. The developer is based in Singapore. The tenant is a US AI company, using it to run queries from 2027.[1][2] The Queensland Government said it puts the state at the forefront of locking in data sovereignty.[1]

It will bring jobs, investment and onshore capacity. Those are real. Most of the public discussion has been about land, power and water.

Those are the questions we know how to ask. In 2016 the Treasurer blocked foreign bids for the Kidman pastoral holdings and for a stake in Ausgrid. Ausgrid was blocked on national security grounds.[3] The critical infrastructure laws now cover electricity, water, gas and ports. They cover data storage only when the customer is government or another critical asset.[4] And they protect against hackers and outages, not against a foreign government compelling the operator.

We understand that foreign ownership of a power station can create a national security problem. We seem less concerned about foreign control of the computing that increasingly runs our essential services.

Our published standard for sovereign hosting asks the same questions. The Hosting Certification Framework, now run by the Department of Home Affairs, covers data centres that hold government data. It lets government set conditions on who owns the land, the building, the power and the physical security. It says nothing about who can compel the operator.[5] AWS, Microsoft, Google and Oracle all hold its top rating, Certified Strategic.[6][7] If a provider breaches the conditions, the remedy is to end the contract and recover the cost of leaving.[5] The framework is being reformed, and new registrations have been paused since November 2025.[8] But its published requirements show the limits of the current approach.

What matters is inside the building: the data, the hardware and the software. 
Each answers the sovereignty question differently.

## Data

There are two kinds of data in AI. Training data teaches a model. That work happens before the model arrives, usually somewhere else. This data centre is for inference: running queries against a model that is already trained, not training new ones.[1]

The queries carry private data. Health records, business documents, government files. That is the data that matters here.

The usual test for data is location. Historically, that made sense. If the data sat in Australia, Australian law governed it. And data stored here but processed offshore is exposed wherever it is processed. So the data and the compute both need to be here.

But location is no longer the whole answer. The US CLOUD Act (Clarifying Lawful Overseas Use of Data Act) of 2018 makes clear that a US provider can be required, under applicable legal process, to produce data in its possession, custody or control, regardless of where that data is stored.[9]

In June 2025 a French Senate inquiry put this to Microsoft France. Microsoft had already promised that European customers' data would not leave the EU, whether stored, in transit or being processed. That is residency.

Under oath, Microsoft France's director of public and legal affairs, Anton Carniaux, was asked whether he could guarantee that French citizens' data would never be handed over on a US government order without the explicit agreement of French authorities. His answer: "No, I cannot guarantee it, but, once again, it has never happened yet." Earlier in the same hearing he put it plainly. When Microsoft is obliged to hand data over, it does.[10]

Residency was guaranteed. Privacy was not. And France is a close US ally.

Australia has its own CLOUD Act agreement with the US, in force since January 2024.[11] It speeds up law enforcement requests in both directions. It doesn't remove the US power over US providers.

A US-controlled provider in Australia keeps the data here. 
It doesn't put it beyond the reach of US law.

## Hardware

The hardware has three parts: the building, the storage and the compute. The building and the hard drives are commodities. The compute is not.

The compute is graphics processing units (GPUs), the chips that run AI. The most advanced are designed by US companies, and they are subject to US export controls. In January 2025 the US set out a rule that sorted countries into tiers for access to advanced AI chips. Australia was in the top tier, with no caps.[12] That rule was withdrawn in May 2025, and a replacement was promised.[13] Either way, whether Australia gets the best chips is decided in Washington.

Australia does not make leading-edge chips. They depend on a supply chain spread across the US, Taiwan, the Netherlands, Korea and Japan. Australia is not a significant part of it. So we have no sovereign control over the supply.

But once installed, chips we own can't be recalled. A supply cut-off stops upgrades. It doesn't switch off the chips we already have. In this data centre, they aren't ours.

There are catches. Chips wear out, and replacement parts come from the same suppliers. Chips also need firmware, drivers and security updates, and export controls can apply to those too. Without spares and the skills to maintain them, capacity gradually degrades as equipment fails or becomes obsolete. The system has a finite life.

So owning the chips buys time, not independence. How much time is the question that matters.

Which brings us to software.

## Software

There are two kinds of software in a data centre. The first runs the place: the operating systems, the drivers, and the schedulers that queue jobs onto the GPUs and move data to and from storage. The second is the AI itself: the large language model (LLM).

Models are either closed or open. With an open-weight model, you download the weights, the numbers that make up the model, and run them yourself. With a closed model, the weights stay with the company. You get access, not the model.

In this data centre the model is closed, and it comes from a US company. That gives the US government two levers.

The first lever is export control. In June 2026 the US government issued an export control directive to a US AI company. It required the company to suspend all access to two of its models, Fable 5 and Mythos 5, by any foreign national. To comply, the company disabled both models for all its customers.[14] The controls were lifted on 30 June, and Fable 5 returned to users worldwide the next day.[15]

Every Australian is a foreign national to the US. The directive wasn't aimed at Australia. It reached Australia anyway.

The second lever is sanctions. In February 2025 the US sanctioned the International Criminal Court's chief prosecutor, Karim Khan.[16] On 9 October 2026 it sanctioned the court itself, about 900 staff, for the first time.[17][18] Reuters reported the measures could punish companies that provide services to the court, with a grace period.[19]

Microsoft is a US company. Its US operations and personnel are subject to US sanctions, regardless of where the servers sit.[20] What it did after the first sanctions is disputed. Reports said Khan lost access to his Microsoft email and moved to a Swiss provider.[16] Microsoft told the French Senate it had not physically cut the court's access,[10] and later corrected its testimony to the UK Parliament.[21] The court has since been moving off Microsoft software.[22]

The ICC case doesn't show that a foreign government can simply press a button. It shows something more uncomfortable. When a critical institution depends on a foreign provider, sanctions, legal exposure and commercial pressure all land on the same dependency.

Location didn't protect the ICC. Dependency exposed it.

Australia is not the ICC. It is a close US ally, and sanctions on Australia are unlikely. But the argument doesn't rest on the odds. Sovereignty is the ability to act if relations sour, not a forecast that they will.

## Resident, but not sovereign

So put the data, the hardware and the software all in Australia. The data stays here. The chips stay here. The model runs here.

It can still be read by a foreign government. It can still be switched off by one.

That is residency. Residency asks where. Sovereignty asks three more questions: who can access the data, who controls whether the system operates, and who has the capability to keep it running. Legal exposure and operational control follow the entities and dependencies in the chain, not simply the location of the infrastructure.

That gives a practical test. Does the system keep running if every supplier disappears tomorrow, and for how long?

Sovereignty doesn't require Australia to make every component. It requires Australia to operate, maintain and control the system when outside suppliers are unavailable.

And control is not just a right. It is a capability. An Australian company might own the data centre, the chips and the licences. If it can't maintain the software, repair the hardware, manage security or run the models without overseas help, it owns the system but doesn't control it. The third question is what gives the first two meaning. Without the capability, the right to control exists only on paper.

That takes more than a few skilled people. A system that depends on a handful of experts is fragile too. It takes an enduring domestic capability: people, organisations, knowledge, tools and supply arrangements.

## Owning the software

If the operator is Australian-controlled, the data is ours, and so are the chips once installed. The weak point is the software.

The full answer is to build our own models. Europe is doing this. France's Mistral publishes open-weight models. The EU is funding OpenEuroLLM, a consortium of European universities, companies and supercomputing centres, to build open models for European languages.[23]

The intermediate answer is to run open-weight models. We didn't control how they were trained. We may not get the next version. But no one can switch off the copy on our disks.

Having the weights is necessary, but not sufficient. The software that runs them must also be maintainable without the vendor. Anything offshore that can stop the system fails the test.

## A tiered standard

Not every workload needs a sovereign answer. Most don't. But some do, and we haven't said which. Three tiers would do it.

- **Sovereign:** defence, intelligence, health and critical infrastructure. Australian-controlled. Chips and models may come from overseas, but no foreign entity can compel disclosure, disable the service or stop it running. If overseas access is cut, it continues operating without external supplier support for a defined and tested period.
- **Allied:** government and regulated commercial work. Operators in allied jurisdictions, with a tested exit plan. If overseas access is cut, it keeps essential services running for a shorter period, while it transitions or scales back.
- **Global:** everything else. Global cloud and frontier AI services. It accepts dependence on overseas providers.

Australian control means that the authority to make operational decisions, maintain the system and continue its operation rests in Australia, rather than depending on the permission or intervention of an overseas parent or supplier.

The sovereign tier runs open-weight models Australia holds, with a spares plan and no foreign kill paths. In practice that means:

- no licence server or activation check controlled from offshore;
- no mandatory updates, or remote management console, run from offshore;
- no administrator access held only by the vendor;
- no foreign parent whose continued permission it needs to keep running.

Sovereign status should be demonstrated, not asserted. An operator should have to show, by testing, that the system keeps running without its overseas suppliers for the defined period.

The allied tier accepts foreign operators, but plans for losing them. Its exit plan is tested, not just written. The global tier accepts the dependence, with eyes open.

Australia has already placed its most sensitive work. In July 2024 the government committed at least $2 billion over ten years to a Top Secret cloud for the national intelligence agencies.[24][25] AWS, a US company, builds it. The government's release calls it a "sovereign TS Cloud".[24] That is an allied answer to a sovereign question.

It may be the right answer. The US alliance is central to Australia's defence. Under AUKUS Pillar II, Australia, the UK and the US are jointly developing advanced military capabilities, including autonomy and artificial intelligence.[26] Australia also shares intelligence with its Five Eyes partners. An allied provider brings scale and security investment that would be hard to build here. But it is a choice about jurisdiction, and choices like that should be made openly, workload by workload, not by default.

## The gap, and the ask

The standard we have protects the facility and its physical control. It does not establish the operator's independence from foreign legal compulsion or overseas suppliers.

The government has also consulted on national AI standards for large data centres. Its paper says sovereign AI capability "relies on secure, onshore data centre infrastructure".[27] The proposed standards cover energy, water, communities, skills and the conditions for AI training. On foreign investment, national security and critical infrastructure, they defer to existing processes.[27] The National AI Plan, too, describes GovAI, an "Australian-based platform" for agencies, as "sovereign AI for the public service".[28] None of these yet establishes a sovereign tier for critical AI compute, with defined requirements for operational control.

Onshore is residency. Much of the debate counts land, power and water, then calls the result sovereignty.

Ownership of data is not enough if you don't control the means by which that data is accessed and processed.

Government should do three things.

1. **Extend the standard.** The Hosting Certification Framework is already being reformed. Use the reform to add what it leaves out: whose law can compel the ultimate parent, no foreign kill paths, spares, the skills to run the system without the vendor, and weights held in-country.
2. **Anchor the demand.** Commit defence, health and critical-infrastructure workloads to the tier, so an operator can build to a customer.
3. **Back an Australian-controlled operator.** Foreign capital builds the capacity. Australian control keeps the sovereign tier running.

Take the investment. Welcome the jobs. But don't call residency sovereignty, and don't leave the real thing unbuilt.

## Postscript: Do I need to own the computing?

In my last article I wrote, "I own the data. I don't need to own the computing."[29] This article seems to say the opposite.

The difference is the consequence of losing it. If my GPU provider cuts me off, I wait, or I rent from someone else. My images can wait. A hospital, a power grid or a defence system can't.

There is a second reason, and that article hinted at it. For the computing to work on the data, the data has to travel to it. Whoever controls the computing can see the data while it works. For me, that's a provider's privacy policy. For a nation, it's the CLOUD Act.

So for most things, I still don't need to own the computing. For critical services, a nation does. Not the chips, and not every data centre. But enough compute, under Australian control, to keep the essential services running.

I can rent my computing. A nation can't rent its sovereignty.

## References

[1] ABC News, "AI giant Anthropic signs agreement for $32b Queensland data centre", 16 September 2026: https://www.abc.net.au/news/2026-09-16/queensland-data-centre-anthropic-dalby/107160640

[2] ABC News, "Anthropic is set to run Claude out of a Queensland data centre, here's what you need to know", 18 September 2026: https://www.abc.net.au/news/2026-09-18/queensland-data-centre-ai-anthropic-explainer/107163376

[3] Herbert Smith Freehills, "New Critical Infrastructure Centre to advise FIRB", February 2017: https://www.hsfkramer.com/insights/2017-02/new-critical-infrastructure-centre-to-advise-firb-what-is-it-and-will-it-help

[4] Cyber and Infrastructure Security Centre, "SOCI Act 2018 for data storage and processing": https://www.cisc.gov.au/information-for-your-industry/data-storage-and-processing/legislation-regulation-and-compliance/soci-act-2018

[5] Digital Transformation Agency, "Hosting Certification Framework", March 2021 (v2): https://hostingcertification.gov.au/sites/default/files/2021-11/Hosting%20Certification%20Framework%20-%20March%202021.v2.pdf

[6] iTnews, "Google Cloud joins AWS, Azure in gov data sovereignty scheme", 15 July 2022: https://www.itnews.com.au/news/google-cloud-joins-aws-azure-in-gov-data-sovereignty-scheme-582705

[7] iTnews, "Oracle accredited 'certified strategic' gov cloud provider": https://www.itnews.com.au/news/oracle-accredited-certified-strategic-gov-cloud-provider-579671

[8] Department of Home Affairs, "Hosting Certification Framework" (home page, reform notice), accessed 16 November 2026: https://www.hostingcertification.gov.au/

[9] Legal Information Institute, "18 U.S. Code § 2713, Required preservation and disclosure of communications and records": https://www.law.cornell.edu/uscode/text/18/2713

[10] Sénat (France), "Commission d'enquête sur la commande publique, compte rendu", 10 June 2025: https://senat.fr/compte-rendu-commissions/20250609/ce_commande_publique.html

[11] Digital Policy Alert, "Cybersecurity measures in CLOUD Act agreement between USA and Australia": https://digitalpolicyalert.org/change/1520-cybersecurity-measures-in-cloud-act-agreement-between-usa-and-australia

[12] Reuters, via Khaleej Times, "How the new AI chip rule from the US will work", January 2025: https://www.khaleejtimes.com/business/tech/how-the-new-ai-chip-rule-from-the-us-will-work

[13] Wiley, "BIS Rescinds AI Diffusion Rule and Issues Guidance on Advanced Computing Integrated Circuits", 22 May 2025: https://www.wiley.law/alert-BIS-Rescinds-AI-Diffusion-Rule

[14] Anthropic, "Statement on the US government directive to suspend access to Fable 5 and Mythos 5", 12 June 2026: https://www.anthropic.com/news/fable-mythos-access

[15] Anthropic, "Redeploying Fable 5", 30 June 2026: https://www.anthropic.com/news/redeploying-fable-5

[16] JusticeInfo, "How sanctions can weaponize US tech against the ICC", 19 March 2026: https://www.justiceinfo.net/en/156691-how-sanctions-can-weaponize-us-tech-against-the-icc.html

[17] Al Jazeera, "US sanctions International Criminal Court itself in latest escalation", 9 October 2026: https://www.aljazeera.com/news/2026/10/9/us-sanctions-international-criminal-court-itself-in-latest-escalation

[18] The National, "US sanctions entire ICC for first time", 9 October 2026: https://www.thenationalnews.com/news/us/2026/10/09/us-sanctions-entire-icc-for-first-time-in-trump-escalation/

[19] Reuters, via Nation Africa, "US imposes sanctions on International Criminal Court": https://nation.africa/kenya/news/world/us-imposes-sanctions-on-international-criminal-court-hours-after-former-judge-wins-nobel-5627270

[20] Freshfields, "Sanctions extraterritorial effect: why multiple restrictive measures may apply": https://www.freshfields.com/en/our-thinking/blogs/risk-and-compliance/sanctions-extraterritorial-effect-why-multiple-restrictive-measures-may-apply-102i0ui

[21] The Register, "Microsoft throws spox under the bus in ICC email flap", 18 February 2026: https://www.theregister.com/off-prem/2026/02/18/microsoft-throws-spox-under-the-bus-in-icc-email-flap/4890338

[22] Scottish Legal News, "ICC to ditch Microsoft following US sanctions", 3 November 2025: https://www.scottishlegal.com/articles/icc-to-ditch-microsoft-following-us-sanctions

[23] InfoQ, "OpenEuroLLM", February 2025: https://www.infoq.com/news/2025/02/open-euro-llm

[24] Minister for Defence, "Australian Government partners with Amazon Web Services to bolster national defence and security", 4 July 2024: https://www.minister.defence.gov.au/media-releases/2024-07-04/australian-government-partners-amazon-web-services-bolster-national-defence-security

[25] Office of National Intelligence, "Australian Government announces Top Secret Cloud", July 2024: https://www.oni.gov.au/news/australian-government-announces-top-secret-cloud

[26] Department of Defence, "AUKUS advanced capabilities", accessed 18 November 2026: https://www.defence.gov.au/defence-activities/programs-initiatives/aukus-advanced-capabilities

[27] Department of the Prime Minister and Cabinet, "Getting it right: Building AI infrastructure that works for Australia", consultation paper, September 2026: https://www.pmc.gov.au/sites/default/files/resource/download/ai-consultation-paper.pdf

[28] Department of Industry, Science and Resources, "National AI Plan", December 2025: https://www.industry.gov.au/sites/default/files/2025-12/national-ai-plan.pdf

[29] Elliot Duff, "Does anyone remember Amoeba?", Substack, 6 November 2026: https://elliotduff.substack.com/p/does-anyone-remember-amoeba
