---
related:
  - "[[The Wrong Fight]]"
  - "[[Are Robots Yesterday's Tanks?]]"
url: https://elliotduff.substack.com/p/the-real-fight
type: article
date: 2026-07-28
publisher: "[[Substack]]"
---
> Building AI that is safe for Australians

This article was written with the assistance of Ai and is the follow up to the [The Wrong Fight](https://elliotduff.substack.com/p/the-wrong-fight)

![[Published/Images/Gemini_Generated_Image_r0b482r0b482r0b4.png]]

Like most people, I am influenced by the books and films I grew up with.

When I saw [*Terminator*](https://en.wikipedia.org/wiki/The_Terminator), I wasn't particularly worried. Machines deciding to kill us — waking up, forming intent, turning on their makers. It made a good film. It never frightened me.

[*Screamers* ](https://en.wikipedia.org/wiki/Screamers_(1995_film))did.

Because in *Screamers*, the machines never decide anything. They do exactly what they were designed to do. They just redesign themselves in the process — and the new designs no longer honour the safeguard the old ones were built around. The humans wear a radiation tab, a metal band at the wrist that neutralises the machines as you approach. It works. Lose it and you are fair game. Until the machines redesign around it, and nobody finds out until the tab stops working.

Nobody rebelled. Nobody woke up. The engineering simply moved, and the safeguard stayed where it was.

That was the one I believed.

## Did anyone do a hazard analysis?

Last year a video went around of a humanoid robot losing control in a Chinese factory. A Unitree H1 — five foot nine, 104 pounds, joints generating 365 pound-feet of torque — suspended from a crane, thrashing its limbs while two technicians scrambled clear.[1]

The internet reached for *Terminator*.

My first thought was: did anyone do a hazard analysis?

Not because I'm calmer than anyone else — because I spent three years writing hazard analyses, and that's what the training does. You watch a machine behave unexpectedly and your mind goes to a document.

The answer, it turned out, was the tether.

The robot was tethered by its head. For safety. The tether wasn't in the balance model. The sensors read the resistance as falling, so the stabiliser corrected. The tether blocked the correction, so it corrected harder. Feedback loop.

Investigators were clear: not emergent behaviour, not a machine turning on its makers. A known failure mode triggered by an unanticipated physical constraint.[2]

The safety measure caused the incident.

The tether was there to make the demonstration safe, and the tether was the hazard nobody enumerated. The system's own perception didn't know the restraint existed. You cannot bolt safety onto the outside of a machine that can't see the bolt.

Watch the technicians in the video. They back away; nobody reaches for an emergency stop.

A hazard analysis on that machine, with people inside the envelope, has one non-negotiable first output: how does a human in the room remove the energy. Not "how do we prevent every failure" — you can't, and functional safety doesn't pretend otherwise. That is the entire philosophy. It assumes you will miss something. So it insists on a safe state a person can reach, that doesn't depend on the thing currently misbehaving.

They had a tether. A tether assumes the robot will behave.

## Where that instinct comes from

I worked on Minegem, an underground mining automation system. Over three years I helped write the design documentation, much of it on the safety systems.

We didn't build autonomous machines on good intentions alone. The intention was good — take people out of harm's way. But the goal was never simply to remove a hazard. It was to remove one without introducing another. So it was written: hazard analyses, failure modes, interlock logic, the reasoning behind every decision to fail safe rather than fail operational. What "safe state" means when the comms link drops eight hundred metres under down and the machine is still moving.

Australian roboticists learned this the hard way, for a specific reason.

Elsewhere, industrial robotics largely solved the human-machine problem with a cage. Physical separation. If the person can't reach the machine, the machine can't hurt the person.

In mining it is difficult to build a cage. The environment *is* the mine. So we built virtual ones — and a virtual cage is worth only the functional safety underneath it. Provable failure modes. Defined safe states. Documented reasoning about every way the thing could go wrong in a place you don't control, with people in it.

## The word we reached for

When AI safety people say "guardrails"  they are describing a cage.

Input filters. Output moderation. [Red-teaming.](https://en.wikipedia.org/wiki/Red_team) A fence around a system whose behaviour we don't fully understand, to stop it reaching things we'd rather it didn't reach.

And for a frontier model, that is a defensible answer. Nobody can enumerate the hazard profile of a system trained on the open internet. You cannot write a hazard analysis for a machine whose failure modes are not knowable in advance. So you fence it, you probe it, and you watch. Given the alternative — nothing — guardrails are better than nothing.

The problem isn't that guardrails exist. It's that in the national conversation — the Voluntary Standard, the Safety Institute, the Prime Minister's speech — they are close to the only mechanism named. And they are being carried toward systems whose hazards, unlike a frontier model's, can at least be enumerated — which is precisely why, in those systems, someone is required to try.

An autonomous loader in a decline is not a frontier model. Someone has to enumerate its failure modes before it goes underground — that is the job. There, a fence is not what's possible. It is what you build *instead* of the safety case you could have written.

To be fair, the functional safety community has noticed. ISO/IEC TR 5469 was written specifically to address AI, by a joint working group including the committee behind IEC 61508.[3] That work is real. The research world has started to bridge this — there is now a small literature fusing hazard analysis with LLM safety. But it hasn't reached the instruments that govern deployment. One talks about content moderation; the other about safety integrity levels; and the national standard is written in the first language, not the second.

## Two Traditions

Robotics has always been hard to categorise. [Are Robots Yesterday's Tanks?](https://www.linkedin.com/pulse/robots-yesterdays-tanks-elliot-duff).  It lives at the intersection of hardware and software, between the physical and the non-physical — and the institutions that have to file it have never quite known where it goes. In Australia the research classification puts it under control engineering and mechatronics; the industry classification has no entry for it at all; there is no occupation code for a roboticist. It is engineering and it is computer science, and the answer to "which" has always been "both," which in practice means neither owns it.

That ambiguity is not a footnote to this argument. It is the argument. The reason "guardrails" and "safety cases" pass each other without touching is that robotics sits exactly on the seam between the tradition that produced each — and the field has spent decades being read as a tool for one side or the other rather than as its own thing.

The gap in our current strategy, then, isn't a lack of senior industrial expertise. The argument is already being made by people who came up through the physical tradition.

The asymmetry has been put plainly: deploy a robot and injure someone, and the reckoning is immediate and personal — it is clear under Australian law who is responsible, potentially to the point of directors facing criminal prosecution. Deploy a non-physical AI at scale and there is no equivalent front end: no mandatory hazard analysis, no defined safe state, no assessor. The liability, when it comes, comes after the harm.[4] 

The proposal is simple: take a leaf from how physical AI is governed, and apply it to the rest.

It is promising that the person now running the Australian AI Safety Institute came up through exactly this world — the Trusted Autonomous Systems Defence CRC, NATO's working group on meaningful human control, a defence assurance toolkit.[5] 

And the strongest version of the industrial case has already been made in public: that Australia's AI conversation is split between one camp captivated by frontier models and data centres, and another fixed on regulation, copyright and risk — and that neither is enough.[6]

The blind spot is that even the strongest version of this conversation treats safety as something AI will deliver, not something AI must first be taught.

You can see this play out in institutional vocabularies. CSIRO states its differentiator as *system-level engineering practices, guardrails, and supply chain accountability, rather than AI model-level considerations*[7] — the right instinct, the system as the unit rather than the model. The Responsible AI Research Centre runs a theme called *Safe AI in the real world*: AI that perceives its physical environment and interacts with it safely.[8] Serious work by serious people. But read where the safety lives. Inside the model's cognition — awareness, reasoning, safe feedback to the environment.

The machine is asked to understand its situation well enough not to do harm. No hazard analysis. No defined safe state. No interlock. And the national instrument beneath all of it, the Voluntary AI Safety Standard, is built from ten guardrails.[9]

This isn't carelessness. It's two traditions, formed by different problems.

And to be precise, the split isn't software versus hardware. Safety-critical software has its own rigorous tradition — DO-178C in avionics, ISO 26262 in automotive — and it looks far more like mining than like a web stack. Requirements traced to tests, tool qualification, documented reasoning an assessor can walk backwards. Those engineers would recognise everything in this article.

The divide is between **consumer software** and **safety-critical engineering**. 

**Consumer software** learned safety from systems that fail *informationally*. A bug corrupts data, drops a transaction, exposes a record. The response is defensive: validate, sanitise, test the edges, fence the thing off from what it shouldn't touch. Failure is recoverable — ship, monitor, patch. It is an excellent discipline for its domain, and it produced a mental model where safety is something you add at the boundary.

**Safety-critical engineering** learned from systems that fail *physically*, or that fly. The machine doesn't corrupt a record; it swings four tonnes through the space a person is standing in. You cannot patch a fatality. So the response is anticipatory: enumerate the ways it kills someone before you build it, define the state it must reach when anything goes wrong, prove it reaches that state, and write it down so an assessor can walk the reasoning backwards. Safety isn't added at the boundary. It is the design.

Both are correct about their own domain. The trouble is that non-physical AI is now being handed to the physical world, and the lineage that arrived with it is the consumer one.

## The next question

Right now the loudest question is: **is the AI safe?** Does it deceive, hallucinate, leak, jailbreak. That's what the Safety Institute is testing — frontier models under adversarial conditions. The model is the hazard. Fair enough.

The next question is: **is what the AI designs safe?**

That is not the same question. Now the model isn't the thing that might hurt you. It's the thing that decides whether the *other* thing hurts you. Its output isn't an answer — it's an artefact that goes into the world and gets built.

Almost nothing in the AI safety toolkit reaches it. You can red-team a model until it stops saying awful things and learn nothing about whether its hazard analysis is complete.

To be clear, this isn't speculative. There is published work on LLM multi-agent systems automating hazard analysis, requirements authoring and test-case derivation, claiming order-of-magnitude improvements.[10] The model is already being pointed at the safety case.

And the safety-critical engineering world has already seen the problem — described it, in fact, better than I could. AI-generated argument fragments, one practitioner notes, rarely reflect the actual program rationale; they reflect the model's training data on what safety arguments tend to look like. Use them without rebuilding from program-specific evidence and you get a credible-sounding but unsound argument.[11] In mechanical design the same warning: an AI might produce a structure that is safe in titanium and fails instantly in aluminium, because it treats material as an abstract variable.[12] The blunt version, from the process industries: AI cannot own engineering judgment, accept liability, or understand a plant's tacit operational reality.[13]

So the question is being asked — just not where AI safety is looking. But look closely at the answer. Every one of them lands in the same place: **human review.** Rebuild the argument from program-specific evidence. Trace the test case to a specified condition. An AI-generated artefact cannot be cited as evidence under ISO 26262 without additional analysis.[14] 
Generated artefacts enter the same review path as human-authored ones. AI is reliable as a support tool paired with human review; not reliable as an autonomous decision-maker.

One CAD vendor put it exactly right, without meaning to: *your team is moving from being the authors of geometry to the auditors.*[15] That's the whole remedy. A competent engineer, checking the output against the actual program record. Which requires two things. An engineer who holds the judgment. And a record to check it against.

## Writing down what isn't there

There's something odd about safety documentation that I don't think gets said often enough.

It is not a description of the machine. It's a description of the machine's shadow.

A design document records what the system does. A hazard analysis records what nobody has seen it do yet — states that don't exist, failures that haven't happened, conditions no one has met. HAZOP is a formal method for interrogating absence: walk the design with a set of guidewords — *no flow, more flow, reverse flow* — and ask what isn't here that should be, what's here that shouldn't be. You are not writing what you know. You are writing what you don't, as precisely as you can manage. It is one of the few engineering documents that records not what worked but what nearly failed — the assumptions, the edge cases, the design someone refused to build and why. That makes it unusually valuable to a model, because it teaches reasoning, not just outcomes.

And the way you get at it is assumptions. You cannot enumerate the unknown directly. What you can do is drag your assumptions into the open — the things so obviously true nobody would think to say them — and ask, one at a time, whether they hold. The dangerous assumption isn't the one you got wrong. It's the one you never wrote down, because it never occurred to you that it was a claim at all.

Every failure in this article is one of those. The tether wasn't a wrong entry in the balance model; it was a missing one. Nobody wrote "we assume nothing external constrains the machine" — too obvious to state, so never a line anyone could question. Then someone added a tether, and an unwritten assumption quietly became false. The *Screamers* tab is the same shape: it works, treated as a property of the world, until the machines redesign around it. No document anywhere said *this holds only while we are the ones doing the designing*.

The easy version of the argument from here is that a language model, built only from what was said, can never reason about absence. It's wrong. A hazard analysis is not an absence — it is a document, someone's writing about what could go wrong. Feed a model enough of them and it reasons about hazards, because it is reading the work of people who already did the reasoning.

So the problem is not that the machine is incapable. It is what we did with the reasoning after we produced it. Some we wrote down and then hid — filed under confidentiality, or left to decay in an acquittal folder. That reasoning exists; it is simply nowhere a model, or another engineer, can read it. And some we never wrote at all — the assumption too obvious to state, the option rejected in a conversation that left no minute. The first is a problem of access, the second a problem of capture. Both end the same way: what reaches the page is the conclusion — *the interlock shall trip on loss of comms* — and not the interrogation that produced it.

So a model asked to produce a safety case does what anyone would with the available material. It generates a HAZOP table that looks right, because right-looking HAZOP tables are what it has seen. It reproduces conclusions. It cannot surface the assumption nobody recorded — for the same reason you can't, except that you might walk around the machine and notice the tether.

That difference has a name. The discipline of attending to what is absent — noticing the missing thing rather than pattern-completing from the present ones — is old enough to have a tradition behind it: *apophatic* thinking, understanding something by what it is not.[16] A hazard analysis is apophatic work. So is a good engineer's instinct that something has been left out of a design they cannot yet fault — the felt sense that the picture is incomplete before you can say why. A model has no equivalent. It generates at the same fluency and confidence whether its output is grounded or invented. It cannot feel the gap, because a gap leaves no trace to feel.

But the engineer's advantage is not mystical. It is that the engineer can walk around the machine and notice what the drawings don't show. The reasoning that would let a model do the same was either never captured or locked away — which is a problem we can fix.

So when it designs the machine, what does it read?

Standards documents. Published papers. Whatever safety-adjacent text was on the open web.

Not the hazard analyses. Not the near-miss that changed the interlock. Not the argument about what safe state means at five hundred metres. It will not know the tether is a hazard, because the document that would have taught it that is in a filing cabinet.

And unlike code, you don't find out it was wrong when it fails to compile. You find out when someone is crushed under a machine.

## Safe for whom

Here is where this stops being a general argument and becomes an Australian one.

"Safe" is not a universal property. It is contextual. Safe *here* — in this ground, under this law, with these people, in this environment.

A model trained on someone else's engineering record inherits someone else's hazards. It has never encountered a machine that must keep working when comms drop five hundred metres down, because most of the world's automation runs where you can stop and wait. It doesn't know what a longwall does. It has read our WHS regime — the legislation is public — but not the thousand engineering decisions that connect a duty of care to a specific interlock on a specific machine. It has never had to reason about an environment you cannot fence, because almost everywhere else, you can.

There is already a perfect illustration of this on our roads.

Volvo builds a Large Animal Detection system. It works. Moose, elk, reindeer, cows — Sweden's animals, Sweden's problem, properly solved by good engineers. Then they brought it to Australia, and it couldn't see a kangaroo.[17]

The reason is the tether again. The system uses the ground as its reference point for measuring distance. A kangaroo in mid-flight, as Volvo Australia's technical manager put it, *looks like it's further away, then it lands and it looks closer*. Nobody wrote down "we assume animals remain in contact with the ground." Why would you? Every large animal in Scandinavia is a quadruped that walks. The ground is a perfectly good datum, right up until it isn't.

It gets worse the closer you look. A standing kangaroo, a grazing kangaroo and a hopping kangaroo present as three different shapes, and any given animal switches between them without warning. The category itself doesn't hold.

Volvo sent a team to Tidbinbilla Nature Reserve, outside Canberra, and filmed kangaroos for eighteen months. This is a serious company doing serious work, and it took them years — because the assumption they had to find was one nobody had ever written down.

Kangaroos are involved in around 90% of Australia's animal-vehicle collisions. Roughly 20,000 a year. Some are fatal. That is not an edge case here. It is the main case, and the imported system was blind to it.

Ask a foreign-trained model what Australia should buy for defence and it cannot see Australian capability — the work was never salient enough in the training data to surface. Ask it to design a safe autonomous machine for an Australian mine and it cannot see Australian hazards, for exactly the same reason.

That is the real fight. Not whether AI companies may train on song lyrics. Whether the AI that designs Australian machines has ever read how Australians made machines safe.

## Second Variety

Back to Dick's story.[18] The soldiers find identification tags on the wreckage. *Type I - Revised* — an upgrade from the original. Later models carry tags in a language that isn't English anymore. That is when they learn the tabs have stopped working: the new machines were designed around them.

Hendricks standing in a bunker holding a metal tag he cannot read is a picture of a safety engineer being handed an AI-generated design.

And the title is the point. They found Type I. They found Type III. Nobody had ever seen the second variety. They knew something existed in the gap, and they couldn't name it, couldn't describe it, couldn't defend against it.

That's not a machine going rogue. That's the loss of the ability to audit.

## The Call

Soon we will hand machines the job of safety engineering. The corpus that would teach them how — the hazard analyses, safety cases, failure investigations and interlock reasoning of every safety-critical system ever built in this country — was written, filed, and is in no training set.

The Minegem documentation is confidential. Its existence is not. Three years of it, precisely what a model would need to reason about making an autonomous machine safe near people in an Australian mine. Nobody can read it. Not another engineer. Not a machine.

Multiply that by every mining automation project, every defence program, every CRC, every industrial system in the country. That's the archive. It isn't lost. It's held. And it's not in the corpus.

Meanwhile the engineers who could check the AI's work — who'd read the output and say *you haven't accounted for the restraint* — are retiring. The judgment leaves with them, because the documents that encoded it were treated as compliance artefacts rather than knowledge.

The verification layer is disappearing at exactly the moment we need it most.

### We have done this before

Aviation is the proof that this is solvable, because aviation is the one industry where governments simply refused to let the record stay private.

Under ICAO Annex 13, a state investigating an accident must produce a preliminary report within thirty days and a final report, published, ideally within twelve months. The reports go to every contracting state. They are entered into a shared database. The stated objective is the prevention of future accidents — and, explicitly, *not* the apportioning of blame or liability.[19]

Consider what that required. Aviation is a competitive global industry, full of firms with every commercial reason to bury their failures. Governments overrode that. They made the failure investigation a public artefact, and they severed it from liability so that publishing it wasn't an act of self-harm. The industry did not volunteer. It was compelled, and then it got safer, and now the compulsion is unremarkable.

That is why a young engineer can learn from a failure that happened before they were born, on the other side of the world. We know it can be done, because we did it for aeroplanes.

### And our own law shows where it breaks

It would be easy to say mining has none of this. That isn't true, and the difference is more instructive than the absence would be.

Queensland operators must report serious accidents and high-potential incidents, and supply their investigation findings.[20] The record exists. But look at what triggers it. Section 17 of the Coal Mining Safety and Health Act defines a high potential incident as an event with *"the potential to cause a significant adverse effect on the safety or health of a person."*[21] A person. Every trigger in the regime — serious accident, injury, disease — runs through a human being.

That is not a flaw. It is worker safety law, and it exists to protect workers. But it means the regime records **harm** — a person hurt, or nearly — while an engineer needs the **failure mode**: the machine did something nobody predicted. For a century those were the same dataset, because every machine underground had someone in the cab. The regime caught failures as a byproduct of catching harm, and never had to tell them apart. The assumption was never written down, because writing it down would have seemed absurd: *machines have people in them.*

Automation pulls the two apart.

Two autonomous trucks collide on a haul road in the Pilbara. It has happened more than once. In 2019 two of BHP's driverless trucks collided at Jimblebar; a few weeks earlier, two of Fortescue's did the same at Christmas Creek after a wifi dropout. Nobody was hurt in either. And here is the tell: the companies were quick to say these were *not failures of the autonomous haulage system* — BHP pointed to wet road, Fortescue to the communications link.[22] Read that as an engineer. A truck did something unintended, in a real mine, and the failure was attributed to a condition around the machine rather than logged as a failure mode of the machine.

Now run the counterfactual that has not made the news. A collision at three in the morning with no person anywhere near it — no water cart, no light vehicle, no headline. A high potential incident turns on the *potential to cause a significant adverse effect on the safety or health of a person* — so someone must argue, after the fact, that a person could plausibly have been there. If the exclusion zone worked exactly as designed, that argument is hard to make. The system did its job. I am not claiming the law forbids reporting it; a conscientious site senior executive may decide it qualifies. The point is narrower and worse: the statute makes it a judgement call, and the better the automation, the easier it becomes to answer no.

It goes in the maintenance log.

And that is precisely the event you needed to read. A machine did something its designers did not anticipate — and the only reason no one was hurt is that a safeguard held, this time. That is the near-miss that changes the interlock. A tether, found before it kills anyone.

Now follow it through, because the direction of travel is exactly wrong. The whole purpose of mining automation — a genuine good — is to remove people from hazardous environments. But fewer people in the environment means fewer events that meet the threshold for reporting. Fewer safety reports. It does not mean fewer failures. The machines have not become more reliable. The trigger for writing it down has walked out of the mine.

That is the void in its purest form. Not suppression. A definition that quietly stopped matching the world.

### What we should ask for

So we have the proof it can be done, and the diagnosis of where our own rules fall short. The remedy is three things, in ascending order of difficulty.

**Make safety documentation a deliverable, not an artefact.** Where the Commonwealth funds an autonomous or safety-critical systems project — through a CRC, ARC Linkage, a defence program, an ACARP levy — the hazard analysis and safety case are outputs of that investment. They should be deposited, machine-readable, and licensed for reading. Not filed with the acquittal and forgotten. This costs nothing. It requires someone to write a clause.

**Separate the reasoning from the commercial detail.** The objection is always confidentiality, and it is usually half right. The interlock logic for a specific machine is commercial. The *reasoning* rarely is — which failure modes were enumerated, which assumptions were written down, why one safe state was chosen over another. Aviation figured out how to publish the lesson without publishing the litigation. Defence does it. Mining has never been asked to try.

**Make it someone's job.** This is the one that matters, and the one that has never been done. The record decays because keeping it is nobody's responsibility. Not the funder's — their obligation ends at acquittal. Not the firm's — nothing requires it. Not the researcher's — they retire. Aviation has the ATSB, an independent agency whose entire purpose is to investigate, write it down, and publish it. Industrial autonomy has no equivalent, and no one has proposed one.

If we are serious about AI safety, this is the fight. Not whether a model can be tricked into saying something awful — whether the machine we ask to design our machines has ever read how we made them safe.

---

We are asking whether AI is safe. We are about to ask AI whether our machines are safe. And when it hands us the design, we'll be Hendricks in the bunker — holding something we can't read, hoping the tab still works.

Every generation of engineers leaves behind two legacies: the machines they built, and the reasons those machines were safe. Australia has preserved the first. We are in danger of losing the second.

---

*References.*

[1] Unitree H1 specifications and the March 2025 factory-test incident, widely reported. See "Humanoid robot malfunctions, sparks viral panic," Fox News, and contemporaneous coverage of the Unitree H1 test footage.

[2] Investigators attributed the event to the head tether being absent from the robot's balance model — the stabiliser interpreted tether resistance as a fall and over-corrected. Reported as a known failure mode triggered by an unanticipated physical constraint, explicitly not emergent behaviour.

[3] ISO/IEC TR 5469:2024, *Artificial intelligence — Functional safety and AI systems*, developed by a joint working group of ISO/IEC JTC 1/SC 42 and IEC TC 65/SC 65A, the committee responsible for IEC 61508. A follow-on technical specification, ISO/IEC TS 22440, is in development.

[4] The core asymmetry — clear, immediate accountability for physical AI, and little equivalent for non-physical AI — is Dr Sue Keay's, made in conversation with David Pocock on his podcast, 2026. The characterisation of what is missing (a pre-deployment safety regime rather than after-the-fact liability) is mine. Liability for non-physical AI is in fact developing rapidly through the courts — see, for example, the Air Canada chatbot decision and the wave of US product-liability actions against chatbot providers through 2025–26 — but that liability is adjudicated after harm, not required before deployment.

[5] Dr S. Kate Conroy (nee Devitt) was appointed inaugural general manager of the Australian AI Safety Institute in May 2026. She was Chief Scientist of the Trusted Autonomous Systems Defence CRC (2020-2023), a social and ethical robotics researcher at DSTG, a member of NATO HFM-322 on Meaningful Human Control of AI-Based Systems, and led the Responsible AI in Defence (RAID) toolkit. She co-authored the National Framework for the Assurance of AI in Government.

[6] Cori Stewart, "Australia is chasing the wrong kind of AI," InnovationAus, July 2026.

[7] CSIRO, "Responsible artificial intelligence research." Its stated approach begins: "System-level engineering practices, guardrails, and supply chain accountability, rather than AI model-level considerations." https://www.csiro.au/en/research/technology-space/ai/responsible-ai

[8] Responsible AI Research (RAIR) Centre, a collaboration of CSIRO, Adelaide University and the South Australian Government. Theme 2, "Safe AI in the real world," concerns AI that understands the physical environment and interacts with it safely. https://adelaide.edu.au/research/australian-institute-for-machine-learning/our-key-initiatives/responsible-ai-research-centre/

[9] Department of Industry, Science and Resources, *Voluntary AI Safety Standard*, which sets out 10 guardrails to "create a foundation for safe and responsible AI use." https://www.industry.gov.au/publications/voluntary-ai-safety-standard

[10] See for example *Aegis: An Advanced LLM-Based Multi-Agent for Intelligent Functional Safety Engineering*, arXiv:2410.12475, which notes LLMs have already been applied to HARA (hazard analysis and risk assessment); and *LLM-Based Multiagent System for Construction Job Safety Analysis*, Journal of Management in Engineering 42(5), 2026.

[11] "AI in Safety-Critical Engineering," LHP Engineering Solutions, June 2026: AI-generated argument fragments "rarely reflect the actual program rationale; they reflect the LLM's training data on what safety arguments tend to look like," and using AI-drafted GSN nodes without rebuilding them from program-specific evidence "produces a credible-sounding but unsound argument."

[12] Industry commentary on generative design tools treating material properties as abstract variables — producing geometry that is safe in one alloy and fails in another.

[13] Process-industries commentary on the limits of AI in functional safety: reliable as a support tool paired with human review, not as an autonomous decision-maker; it cannot own engineering judgment, accept liability, or understand a plant's tacit operational reality.

[14] LHP Engineering Solutions, as above: "An AI-generated unit test that was not written from a specified, traceable test condition cannot be cited as evidence under ISO 26262 Part 6 without additional analysis." See also ISO 26262 Part 8 Clause 11 on software tool qualification, and ASPICE 4.0 (VDA QMC, 2023) on artefact provenance.

[15] CAD-industry commentary on generative design, 2026.

[16] I have written about apophatic thinking — attention to the void, understanding by what is absent — at greater length in "Solving Wicked Problems by Sharing Ignorance" (2026), which argues that the disciplined examination of what is missing is a distinctively human capacity that AI, trained on what exists, does not possess. This article is the engineering case of that general claim.

[17] David Pickett, Volvo Australia technical manager, quoted by ABC News, 2017: "We've noticed with the kangaroo being in mid-flight... when it's in the air it actually looks like it's further away, then it lands and it looks closer." On the shape problem: "if you look at it sitting at the side of a road, then standing at the side of a road or in motion, all the shapes are different." Volvo's research team studied kangaroos at Tidbinbilla Nature Reserve, ACT, from 2015. On collision statistics, see NRMA data cited by Volvo: approximately 20,000 kangaroo-vehicle collisions annually, around 90% of Australian animal-vehicle accidents. See also "Autonomous Cars vs Kangaroos: The Long Furry Tail of Unlikely Events," IEEE Spectrum.

[18] Philip K. Dick, "Second Variety," *Space Science Fiction*, May 1953; filmed as *Screamers*, dir. Christian Duguay, 1995.

[19] ICAO Annex 13, *Aircraft Accident and Incident Investigation*, to the Convention on International Civil Aviation. The State conducting an investigation must issue a Preliminary Report within 30 days and a Final Report as soon as possible, ideally within 12 months. Annex 13 states that "the sole objective of the investigation of an accident or incident is to prevent accidents and incidents" and that the investigation "is not to apportion blame or liability." Reports are distributed to Contracting States and entered into ICAO's Accident/Incident Data Reporting (ADREP) database. Compliance is monitored under the Universal Safety Oversight Audit Programme; IATA data indicates substantial non-compliance in practice, with only around 52% of accidents between 2018 and 2023 resulting in a completed final report — the standard is not self-enforcing, but it exists.

[20] Resources Safety & Health Queensland, "The Resources Safety and Health Legislation Amendment Act 2024": the amendments "simplify and clarify the existing legislative provisions regarding publishing safety information," extending the publication power beyond enforcement action "to statistical and factual information about serious accidents and high potential incidents (HPIs) to facilitate information sharing," citing the Brady review. On reporting obligations, see Business Queensland, "Notification of an incident" and "Safety and health reporting for mineral mines and quarries": operators must notify serious accidents and HPIs and "must also provide information in relation to your investigation into the serious accident or high-potential incident, including controls to prevent a reoccurrence." On the Grosvenor inquiry, see Queensland Coal Mining Board of Inquiry, 2020–21.

[21] Coal Mining Safety and Health Act 1999 (Qld), s 17: "A 'high potential incident' at a coal mine is an event, or a series of events, that causes or has the potential to cause a significant adverse effect on the safety or health of a person." The Mining and Quarrying Safety and Health Act 1999 (Qld), s 18, is in identical terms. Reporting obligations follow at s 198 (coal) and s 195 (mining and quarrying).

[22] Autonomous haul truck collisions in the Pilbara: two BHP driverless trucks collided at Jimblebar iron ore mine on 16 March 2019, which BHP attributed to a wet, deteriorated road surface; DMIRS issued an improvement notice. Weeks earlier two Fortescue autonomous trucks collided at Christmas Creek, which Fortescue said was "not the result of any failure" of its autonomous haulage system, following a wifi/communications dropout. See Australian Mining and MINING.COM, 2019. A separate Western Australian Significant Incident Report (No. 226) records an autonomous truck colliding with a manned water cart at an unsignposted intersection — an incident that entered the record because a person was involved.


---

*Related articles.*

*"The Wrong Fight" argues that Australia is debating the wrong corpus of knowledge for sovereign AI. "The Real Fight" asks what happens when the knowledge missing from that corpus is the accumulated engineering judgement that keeps people alive.*
