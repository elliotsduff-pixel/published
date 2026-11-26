---
type: article
publisher: "[[Substack]]"
url: https://elliotduff.substack.com/p/does-anyone-remember-amoeba
date: 2026-11-06
---
# Does anyone remember Amoeba?

> How playing with a neocloud reminded me of my past, and pointed to the future.

*This standalone article was written with the assistance of Claude AI.*

![[Published/Images/Gemini_Generated_Image_fltz2efltz2efltz.jpg]]

This week I started playing with [Runpod.](https://www.runpod.io) It is a neocloud: a new kind of cloud provider that rents out graphics processors (GPUs) for artificial intelligence (AI). You don't buy a machine. You rent part of one, for as long as you need it, in a data centre you will never see.

It made me think about where computing has lived over my career, and where it is moving.

In the 1970s, at school in London, I sat at a teletype and typed to a mainframe computer at Imperial College [1]. The computer was somewhere else. Other people shared it. I never saw it. From where I sat, it was the cloud.

In the 1980s, computing came to the desktop. Many of us had our own machine. My first was an Australian-made [Microbee](https://en.wikipedia.org/wiki/MicroBee). At my first job (CSIRO) I played around with [transputers](https://en.wikipedia.org/wiki/Transputer), chips from Inmos, a British company. Each transputer was a small computer built to be wired to its neighbours, so a board of them could work as one parallel machine. I used them to parallelise my solidification code. In one sense, the transputer board was an early cousin of today's GPU card: a second kind of processor, plugged into the desktop, to do the heavy maths.

In the 1990s, I configured an [Amoeba system](https://en.wikipedia.org/wiki/Amoeba_(operating_system)) at the University of Queensland. Amoeba was a distributed operating system, built in Amsterdam by Andrew Tanenbaum's group. It took a room full of computers and made them look like one [2]. Pool the processors. Hide where the work runs. Let the system decide.

In the 2000s, I moved to work in field robotics. There, the computing lives on the machine. A robot can't wait on a network link. It needs fast answers, and it must keep working when the link drops. Today this is part of what we call embodied AI. I wrote code for the machine itself. I knew the limitations of the processor and memory. I installed real-time operating systems and wrote device drivers.

I have now retired, and I still like to play with computers. In the 1990s, at CSIRO, I used Khoros, a visual programming system for image processing [3]. You build a program by wiring boxes together, and I have liked the idea ever since. So when I heard about [ComfyUI](https://comfy.org), which does the same for AI image models, I gave it a go. It ran on my Mac mini M4 with 24 GB of memory, but the newer, larger models would not. There was not enough memory.

That is when I tried Runpod. It sits between my desk and the cloud: my workflow, on someone else's GPUs, only when I need them. To start a job, I choose a workflow (in my case, ComfyUI with a [Qwen image model](https://huggingface.co/Qwen/Qwen-Image)), a GPU, and how much memory. Then I find myself weighing the choice. Do I want this image in 3 seconds or 30? Do I want to process video at 1 frame per second or 50? It feels familiar. It is the same question Amoeba was built to answer: which processor should do this job?

That thought prompted this article. What surprised me was how natural these tools felt. After years of writing code close to the hardware, I now send work to machines I will never see. Perhaps that is because I had seen it all before.

Each of today's pieces has an old match. The chat window is my teletype: I type, and a computer somewhere else answers. The GPU is my transputer: an extra processor for the heavy maths. And the system that pools the GPUs and decides where the work runs is Amoeba.

So I asked myself a simple question. Does anyone remember Amoeba? I had almost forgotten it myself.

## This looks like Amoeba

Amoeba had three ideas that matter here [2].

The first was the processor pool. Users sat at terminals. The real work ran on a shared pool of processors, handed out as needed.

The second was location transparency. You didn't choose where your program ran. The system did.

The third was capabilities. Every object in Amoeba, such as a file or a process, was reached through a capability: a ticket that named the object and what its holder could do with it. A capability might let a program read a file but not change it. The ticket was cryptographically protected so that it could not be forged. To use it, a process presented the ticket to the server holding the object, which checked the ticket and the rights it carried.

I should say that I am not an expert in this field. I worked with Amoeba more than 30 years ago, and I am relying on my memory of it.

Now map these onto Runpod. It rents me the transputers: the GPUs. I used a Pod: a GPU machine rented by the hour. Runpod finds a free machine, but I choose the kind of GPU and how much memory. In Amoeba, the system made that choice. On Runpod, I am the scheduler. Its serverless service goes further, with a pool of GPUs that starts workers as jobs arrive. But neither has the third idea.

The third matters because of the data. The GPU starts wherever one is free, and my data is on my Mac. The simple options are to publish the data on a public website, or to copy it into Runpod's storage [4].

I need the compute. My data should stay private.

There is an old rule in distributed computing: move the computation to the data, not the data to the computation [5].

What I want is for the GPU to reach my data through a secure private network (VPN), process it, and return only the results. The big clouds can do this, inside their own networks, for companies that set up private links into them. For someone like me, with data on a Mac, it can be done, but only with tunnels and gateways I would have to build myself.

A VPN answers one question: how can the worker reach my data? A capability answers another: which data may this worker reach, for how long, and with what rights? Each worker would carry a short-lived ticket giving it access only to the data that job needs. Modern security uses the same idea. Amoeba built it into the operating system. But that does not solve the harder problem. Once a worker on someone else's GPU can read a file, the system must also limit what it can copy, keep or pass on.

By 1990, the Amsterdam team had been building and using Amoeba for nearly a decade [6]. They had already worked through some of these problems.

But the comparison has limits, and it is worth being clear about them. Amoeba was built for one organisation's local network, with one set of administrators. A neocloud serves many customers, across the internet, for money. Trust between strangers, billing, and where data is legally allowed to sit were not Amoeba's problems. They are the neoclouds' hardest ones.

So Amoeba is not a blueprint. It is evidence that someone has thought hard about this before.

## The data should stay home

Looking back, my easy move to the cloud isn't really about the technology. It is about memory. Computer scientists didn't forget these ideas. Researchers at Berkeley still write about building a distributed operating system for the cloud [7]. I was the one who had forgotten. But when I met the ideas again, I recognised them. I didn't have to learn them.

And I think we are moving to a world where each of us will have our own personal AI. It will be useful only if it knows us: our notes, our emails, our health, our money. That data is very private.

So the old question comes back, in two parts. Where will the data be kept? And where will the computing be done?

My view is that the data should stay with me. The computing can come from anywhere: my desk, a neocloud, or both. What is missing is not another cloud. It is something on my side that rents the GPU, sends the job, lets the worker see only the files it needs, and takes that access back when the job ends. Something that pools the processors, hides where the work runs, and keeps the data at home.

A chat with an AI is the closest thing to Amoeba I use today. I type at my desk, as I did at the teletype. Somewhere, a pool of GPUs does the work. I never know which one.

But the data still travels. My notes stay on my Mac, yet for Claude to think about a note, it has to read it. The data goes to the computing, a little at a time. And once it is there, what is kept depends on the provider's policy, not on me.

I own the data. I don't need to own the computing.

Amoeba solved much of the local version of this problem more than forty years ago. What remains is doing it safely between strangers.

Does anyone remember Amoeba? Computer science does. I had forgotten.

## Postscript: An interesting coincidence

Amoeba has one more link to today, hiding in plain sight.

One of the authors of the 1990 Amoeba paper was Guido van Rossum [2]. He was a programmer on Amoeba at CWI, the Dutch national research institute for mathematics and computer science, in Amsterdam. He thought "an interpreted language would be useful for writing and testing administration scripts" [8]. He also had ideas left over from ABC, an earlier CWI language. Over a two-week Christmas holiday, he wrote the first bits of a new interpreter. He called it Python.

He wrote it on his own Mac, so he didn't have to log in to CWI's computers [8]. Even then, the question was where the computing should live.

Today Python is the leading language for AI and data science on GitHub [9]. And when you write a Runpod serverless worker, you write it as a Python function [10].

In the 1990s, I configured Amoeba at the University of Queensland. Now I sit at my own Mac, writing Python, to send work to someone else's computers.

Van Rossum used his Mac to avoid the shared machine. I use mine to reach it.

Amoeba faded. But we all still speak its language.

## References

1. F. E. J. Shelley, *A Rationale and Design of a Microcomputer System for Schools and Colleges*, PhD thesis, Department of Computer Science, Imperial College London, 1980. http://hdl.handle.net/10044/1/35343
2. S. J. Mullender, G. van Rossum, A. S. Tanenbaum, R. van Renesse and H. van Staveren, "Amoeba: A Distributed Operating System for the 1990s", *Computer* (IEEE), 23(5), 44–53, May 1990. https://doi.org/10.1109/2.53354
3. K. Konstantinides and J. R. Rasure, "The Khoros software development environment for image and signal processing", *IEEE Transactions on Image Processing*, 3(3), 243–252, May 1994. https://doi.org/10.1109/83.287018
4. Runpod, "Network volumes", Runpod documentation, accessed 5 November 2026. https://docs.runpod.io/serverless/storage/network-volumes
5. J. Gray, "Distributed Computing Economics", Microsoft Research Technical Report MSR-TR-2003-24, 2003. https://arxiv.org/abs/cs/0403019
6. A. S. Tanenbaum, R. van Renesse, H. van Staveren, G. J. Sharp and S. J. Mullender, "Experiences with the Amoeba Distributed Operating System", *Communications of the ACM*, 33(12), 46–63, December 1990. https://doi.org/10.1145/96267.96281
7. S. Wang, *Towards a Distributed OS for Data-Intensive Cloud Applications*, PhD thesis, University of California, Berkeley, Technical Report UCB/EECS-2024-3, January 2024. https://www2.eecs.berkeley.edu/Pubs/TechRpts/2024/EECS-2024-3.html
8. A. Kuchling, "LJ Interviews Guido van Rossum", *Linux Journal*, 1 November 1998. https://www.linuxjournal.com/node/2959
9. GitHub, "Octoverse: A new developer joins GitHub every second as AI leads TypeScript to #1", 28 October 2025. https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typeScript-to-1/
10. Runpod, "Handler functions", Runpod documentation, accessed 5 November 2026. https://docs.runpod.io/serverless/workers/handler-functions
