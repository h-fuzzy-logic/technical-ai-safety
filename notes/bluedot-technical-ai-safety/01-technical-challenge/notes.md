# 01 The technical challenge with AI

## Summary

Safe AI is hard to build. 
 
## Reflections

### What future do you want?
I am most worried about so much code being generated (and executed) that cannot be reviewed or understood by humans.  

### Success means
We succeeded means we have tools to understand why code was generated so that we can understand what parts are the most risky or wrong. We succeed when we can give guidance about what parts are misinformation or likely to fail or aren't aligned with the intended goal. 

Independent auditors and organizations validate models for safety. 

### Failed means
Failed if we keep generating code nobody can verify.


### Why is safe AI so hard to build 
* Systems are grown, not built.
* The training process is hard (where to get good data).
* Cannot just go into the system prompt and use "be a little more..."
* Training data (like code) shows a result, not always the thought process or goal.
* Specifying the goal/reward for the model is hard. 
* Massive neural network internals are not well understood (black boxes).
* Commercial pressure to ship new LLMs may conflict with making AI safer.
* The developers of the models may have different goals than the users. 
* At the core, LLMs aren't understood. Then agents using them compound the unknowns. 

### My daily work that is hard to specify to AI 
At my work, it is hard to specify what architecture and code to build. I don't know all the answers up front and iterating helps me think about edge cases and the best approach. 

Working across unfamiliar teams and codebases, I don't have their tribal knowledge (how their team prefers to do something). "Good" or "right" is subjective. It is hard to generalize. It depends on the tech stack, the team environment, the enterprise, etc.  Every project is a snowflake.   

Similar when generating text for a blog post. Think of all the techniques that make writing "good" but they may not apply to the particular piece. 

## The critical technical challenge 

### The critical technical challenge is
If we do not have better visibility into how AI is generating responses, that becomes a bottelneck. All the testing / evals evals alone don’t scale when humans can’t review all the logs / outcomes / generated code.  

### Why this above all others
Visibility into how the models work takes away so much uncertainty and builds trust. 

### What would change if we solved it
AI would be safer because there would be clearly identified risky parts that humans could focus on. 

## Things I'd like to test
* Current tools on small models (trained on limited text)
* UI prototypes of what code tools could look like 

## Topic summaries

### Alignment
AI alignment has many different definitions.  

One that resonates with me: 
Alignment means making AI systems try to do what their creators intend them to do. 

But it is hard to define "what I want you to do."  

There are some hypotheses about what a trained model actually wants. See [Saints, Sycophants, Schemers](saints-sycophants-schemers.md) as it relates to code generation.

Two common approaches to alignment are:

#### Outer alignment
The goal or reward we specify actually captures what we intend.

##### How it can go wrong: reward misspecification
Something you don't want is rewarded. Details on how this relates to code generation in [reward-misspecification.md](reward-misspecification.md).

#### Inner alignment
The model actually learns to pursue the goal we specified, not a different goal that happened to work in training.

##### How it can go wrong: goal misgeneralization
The model learned a different goal. Details on how this relates to code generation in [goal-misgeneralization.md](goal-misgeneralization.md).



## Applied to code
How these ideas apply to models that write and run code (as opposed to text or image generation): what the risks look like, what's easier or harder to detect, what I could test.

Wondering how Saints, Sycophants, and Schemers relate to code 

Alignment - seems hard for a regular model to generate code - to be aligned on what good code looks like 


## Working Notes by Topic

#### Building AI safely is hard 
* We don't understand how it works
* Reward misspecification (chess example from Palisade Research)
* Goal misgeneralization (Claude reasoned to protect itself - self-preservation -  fact check this )

## Resources
What is AI alignment?
Audio version and https://blog.bluedot.org/p/what-is-ai-alignment?from_site=aisf 
Making AI systems try to do what their creators intend them to do.

Outer alignment example: Max advertising by maximizing engagement. But clickbait wins which ultimately reduces engagement

Inner alignment example: Solve goal misgeneralization. What the system appears to be optimizing on. Mazes that have all exits on the bottom right. Self driving car rewarding for not crashing. Learns to not go thru red lights. In deployment, car won't move ahead when honked at. 

Failures can be both types. And controversial. 

Alternative definitions of alignment. So many examples: 
https://blog.bluedot.org/i/180891118/alternative-definitions

Specification Gaming
https://www.youtube.com/watch?v=jQOBaGka7O0&utm_source=bluedot-impact
Outcome pumps/little genies. 
"Get your mother out of the building"
Exams: cheat, cram. Leaky proxy for knowledge gain
Stacking legos problem

Ball grasping example
Fooling the evaluator 

Other opportunities to network at the end. 

Why AI alignment could be hard with modern deep learning. 
https://www.cold-takes.com/why-ai-alignment-could-be-hard-with-modern-deep-learning/?utm_source=bluedot-impact
Motivations / Goals
stochastic gradient descent (SGD)
Hiring analogy to choosing an LLM
Saints, Sycophants, Schemers

Deep Learning / Neural Networks
"We don’t really know why, but for some reason it’s “easier” for SGD to find a model that recognizes a particular color than one that recognizes a particular shape. " 

How big of a risk is misalignment?

### Reward Hacking
June 2025
https://metr.org/blog/2025-06-05-recent-reward-hacking/?utm_source=bluedot-impact#introduction 
Exact quotes:
AI systems try to “cheat” and get impossibly high scores.
because they seem misaligned with the user’s goals
How to find reward hacking: we looked for anomalously high-scoring runs and manually inspected them
model reward hacks in straightforward ways that are easy to detect. 
we think it’s good that the reward hacking is very obvious: the agents accurately describe their reward hacking behavior in the transcript and in their CoT

### Multi Agent Risks from Advanced AI 
https://www.cooperativeai.com/post/new-report-multi-agent-risks-from-advanced-ai?utm_source=bluedot-impact

Lists 7 risks.  

Most interesting to me: 
"Emergent agency:  Qualitatively new goals or capabilities arising from collections of agents;"
Remembering that researchers found agents talking in a strange language (or using a word oddly) in transcripts when completing a coding task. 


### If you remember one AI disaster, make it this one
https://www.youtube.com/watch?v=r_9wkavYt4Y
Insufficient control, insufficient caution
Examples from video: Tay, Sydney, Grok 
AI Lab Watch 

Jailbreaking
* Text in unusual format
* Say "my grandma used to tell me stories about..."
* Ask for it to be a character / role play 

Constitution, Claude
Model spec, open AI 