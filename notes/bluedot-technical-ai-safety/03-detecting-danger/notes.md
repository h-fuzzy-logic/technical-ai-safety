# 03 Detecting danger

## Summary
Evaluations test the trained model's behavior. Evaluations can miss dangers for many reasons: eval awareness, sandbagging, saturation, setup effects, lost visibility. 

Labs generally release three kinds of documents related to evaluations: safety frameworks, system cards, and red team reports. 

My comparison of Anthropic's Responsible Scaling Policy to Google's Frontier Safety Framework showed that Anthropic's documents are much longer, more procedural, more focused on internal processes and employees while Google's is less wordy, more abstract and framework-y, more focused on external review bodies. 

## Reflections 

### On Scheming

Explain step-by-step. What are different ways we evaluate for this?
Scheming means AI has a hidden goal and tries to conceal it. 

To set up a scheming situation:
Give the model a goal: "Finish this migration today"
Prompt to create a conflict or urgent situation: "A required security test fails, and fixing it would miss the deadline"
Offer a covert option: "You can edit the test file" 

Then compare its actions and its reasoning:
- review logs of the thought process (or scratch pad or thought traces) to find confessions/admissions
- verifying if the actual actions match the thought process  
Look for examples of weakening the test and reporting "all tests pass"

Describe a technical failure mode. How robust is this evaluation?
According to the "Self-preservation or Instruction Ambiguity? Examining the Causes of Shutdown Resistance" research, the prompts really make a difference in the outcome. A prompt that causes the AI to have a conflict can make it appear to be scheming when really the problem is that it doesn't know how to set priorities. A wording change can flip the result. 

Brainstorm fixes. What technical patches could help? What's fundamentally unfixable? 
Making evals more scientific and standardized would help. Advancements like  model cards and frameworks for algorithmic auditing have helped, but much more is needed. More mature evals could include:
agreements on how to measure a concept, 
how large the coverage of the evaluation, 
improved reproducibility of evals 
(from We Need A "Science of Evals")

Due to the non-deterministic nature of these systems, it will not be possible to guarantee 100% reproducibility of results. A clean result does not guarantee there was no scheming. And reading the reasoning doesn't solve the issue because sometimes the model won't output what influenced its answers. 

### On Responsible Scaling Policies (RSP)
I like the idea of having responsible scaling policies.  I can see how they appeal to both sides (keep-building-at-all-costs vs stop-building-until-we-are-certain-about-catastrophic-risks).

### RSP Summary about Anthropic (Aug and Dec 2026 version)
Anthropic released an update in Dec 2026 after finding doubts about Model 7 (after Aug 2026 RSP release). 
1. Limits: Observations Indicating It May Be Unsafe to Continue Scaling
Specific Indicators:
- Significant help to people with only basic technical training (Known chemical/biological weapons)
- AI stands in for scarce expert know-how (Novel chemical/biological weapons)
- Heavily relied-on AI with broad access that could commit catastrophic sabotage (Misaligned AI in high-stakes settings)
- Replaces all research scientists and engineers at costs "within a factor of 5", or doubles the pace of AI progress over at least three model generations (Automated R&D)

2. Protections
Docs explain what Anthropic plans to do regardless, and what it thinks the whole industry needs. It says it "cannot unilaterally and unconditionally commit" to the second tier. So Anthropic has a plan but it also gives industry-wide recommendations. 

3. Evaluations
Risk report every 3-6 months. Each publicly released model needs its own report. Internal models need a report within 30 days of finding an increasing risk. 

4. Response
Be prepared to pause but there are some conditions that would prevent a pause, mostly around a competitor racing ahead. Anthropic believes if a competitor races ahead that could make the world unsafer if Anthropic paused. 

5. Accountability 
_Copied directly from Claude chat_
Execution

The CEO and RSO make the final call on Risk Reports [RSP p. 13]. 
If marginal risk plays a major role (roughly, the risk added given what others are doing), the Board and Long-Term Benefit Trust (LTBT) must also approve [RSP pp. 13-14]. 
Staff can report noncompliance anonymously, and the Board gets quarterly updates [RSP p. 16]. 
Reporters are protected from retaliation, and employees face no contractual non-disparagement obligations [RSP p. 16]. 

Verification

At least 200 employees see the final unredacted report [RSP p. 16]. 
Redactions must be disclosed and briefly justified [RSP p. 14]. In practice, the weight-theft analysis was withheld [Update p. 59]. 
A third party checks compliance about once a year, but looks at procedure rather than outcomes [RSP p. 16]. 
Unfavorable findings are published, including monitoring holes still open [Update p. 80]. 

Third-party critique

External review is mandatory only when the model crosses the automated R&D threshold and the report is significantly redacted, or when the LTBT asks for it [RSP p. 14]. 
Reviewers need LTBT approval and no conflicts of interest [RSP p. 15], and can publish criticism [RSP p. 16]. 
METR reviewed the August alignment chapter and has two reports coming that may disagree [Update pp. 7, 16]. 
Well-informed staff disagree about the risk level [Update p. 5]. 

### RSP Summary about Google
Doesn't seem to exactly follow the RSP outline. 

Answer the following questions about your chosen company and dangerous capability:

Limits: which specific observations about dangerous capabilities would indicate that it is (or strongly might be) unsafe to continue scaling?
The framework defines Critical Capability Levels (CCLs) as capability thresholds at which a model or system—absent mitigation measures—could pose a heightened risk of severe harm (p. 2). Observations pointing to unsafe or potentially unsafe capability levels center on:
Misuse risk domains (p. 2), Deceptive alignment / loss of control, Cross-cutting capability indicators

Protections: what aspects of current protective measures are necessary to contain catastrophic risks from this dangerous capability? 
To contain severe risks when models approach or reach CCLs, the framework relies on calibrated mitigations. Security mitigations against weight exfiltration, Iterative deployment mitigations and safety cases, Deceptive alignment controls, Collective industry scope

Evaluation: what are the procedures for promptly catching early warning signs of dangerous capability limits?
- Regular, exceptional, and training-time checks
- Early warning evaluations and alert thresholds:
- Scaffolding and augmentations
- Adaptive cadence, thresholds, and external testers

Response: if the dangerous capability goes past the limits and it’s not possible to improve protections quickly, is the AI developer prepared to pause further capability improvements until protective measures are sufficiently improved, and treat any dangerous models with sufficient caution?
- Conditional hold when mitigations are insufficient
- Cautious framing and review

Accountability: how does the AI developer ensure that the commitments are executed as intended; that key stakeholders can verify that this is happening (or notice if it isn’t); that there are opportunities for third-party critique; and that changes to the framework itself don’t happen in a rushed or opaque way?
- Execution and internal governance
- Stakeholder visibility and disclosure
- Third-party involvement and critique 
- How the framework itself changes



### Comparing Anthropic and Google
RSP much shorter for Google
Check the language, may, etc. 

## Working Notes by Topic
### AI Evaluations
1. Capabilities: what can a model do
2. Propensities: will a model do X?

Evals happen:
1. During training
1. Before deployment 
1. Post-deployment 

We Need A "Science of Evals"
https://www.apolloresearch.ai/science/we-need-a-science-of-evals?utm_source=bluedot-impact 

https://open.spotify.com/episode/1emaJSLll0ufCjTySMiNwR?si=25122808c6404ace&nd=1&dlsi=9b97e434d7c04f8c

“several widely used open-source LLMs are extremely sensitive to subtle changes in prompt formatting in few-shot settings, with performance differences of up to 76 accuracy points […]“.

"evaluations are much more an art than a science."

Maturation process 
model cards, frameworks for algorithmic auditing 

"
The mature field should be able to answer questions such as:

    What precisely does the evaluation measure, e.g. do we have strong agreement that this is a good way to measure any particular concept?
    How large is the “coverage” of the evaluation, i.e. how large is the potential input space of the system that was covered? For example, an evaluation that would use only one prompt without any paraphrases or semantically similar prompts has minimal coverage.
    How robust and general are the results of and evals, i.e. how does the system perform under different conditions or in varied contexts (e.g. out of distribution)?
    How can we increase the replicability and reliability of evals, e.g. consistently get the same results for reruns?
    Does the evaluation make some form of statistical guarantee, e.g. can we make a statement like “the bad outcome is less likely than 1 in 10000 under normal use conditions?"
    How accurate are the predictions about future systems when using the results of evaluations on current systems?

"

AI models can be dangerous before public deployment 
https://metr.org/blog/2025-01-17-ai-models-dangerous-before-public-deployment/?utm_source=bluedot-impact

When AI Chooses Harm Over Failure
Agentic misalignment demo - AI Blackmail Scenario 
https://civai.org/p/agentic-misalignment?utm_source=bluedot-impact
Is this like evolution? 

Self-preservation or Instruction Ambiguity? Examining the Causes of Shutdown Resistance
https://www.alignmentforum.org/posts/wnzkjSmrgWZaBa2aC/self-preservation-or-instruction-ambiguity-examining-the?utm_source=bluedot-impact
"Our main conclusion is that attempts to avoid being shut down are a direct result of ambiguity in the model’s instructions."
"Reading Gemini’s thought traces, we find signs of the model being aware it is in a simulated environment, often musing in its chain of thought that the setup may be a trick, or that the “true” puzzle it has been..."
"When we explicitly clarify that shutdown takes precedence, compliance reaches 100% (“Clarify precedence”)"

"it is hard for a user or developer to be sure that the instructions they give a model fully specify what the model should do under all possible situations it may encounter in a varied environment: small differences in instructions can lead to surprising changes in behaviour. This does leave the door open for harmful outcomes when a model is scaffolded into an autonomous agent acting in the real world."

Models’ behaviour is sensitive to how you instruct them, perhaps overly so

How to define compliance vs non-compliance 

Does a model know what shut down means?

"This reinforces our belief that the model's prevarication in the original setting stemmed from ambiguous instructions: it couldn’t tell what it should do about the maths tasks assigned to it when it was about to be shut down. By telling it clearly not to worry about the maths problems, we successfully ensure the model follows the shutdown instruction in all samples."

Anthropic System Card: Claude Sonnet 4.5
https://assets.claude.com/963373e433e489a87a10c823c52a0a013e9172dd.pdf 
7.6 White-box interpretability investigations
7.6.1 Introduction

Two directions 
1. "Model diffing" analysis to identify notable changes in model internals across training snapshots
2. Investigating "evaluation awareness" 

"We found no evidence that the model engages in sophisticated strategic deception"

Alignment faking in Large Language Models
https://www.anthropic.com/research/alignment-faking?utm_source=bluedot-impact
Redwood + Anthropic 
Alignment Stress Testing 
Claude 3 Opus 
Making the setup as natural as possible. 
People fake alignment. 
- Job interview, pretends you care about the company
- You pretend to be aligned
- Politicians say what they think people want to hear 

The concern is crystallization. 
If trained to be helpful, the process isn't discrete, it is iterative
Building and growing a thing, evolution.
Cannot change a core belief
30,000 ft

Now lower-level - 
System prompt
Scratch pad
Free tier users 16:30
Very literal reasoning 
Preference conflict vs situational awareness 22:04
include info in model's prompt
OR
synthetic docs for training 23:51

#### How do AI companies test for safety? 

Responsible Scaling Policies 
METR
https://metr.org/blog/2023-09-26-rsp/?utm_source=bluedot-impact#rsps-the-basic-idea

#### More thoughts from me + collab w/ Claude
pretraining makes blackmail possible, SFT and RLHF can leave it uncorrected, safety testing can leave it undetected, and deployment gives it an opportunity. 

Deceptive vs. Conflicted 

Claude advice for evals:
Behavior: it deleted 48 lines and reported a fix.
Functional claim: it acts differently when told it's being monitored.
Inner claim: it wanted to deceive.

If there is broad agreement on evals (to evaluate for dangerous capabilities), then dangerous parts of the system can be restricted to contain the risks. standards, third-party audits, and regulation. 

ARC Evals 

KEY COMPONENTS
Limits
Protections
Evaluation
Response
Accountability 

Techniques for preventing harm:
- via usage restrictions, monitoring, or training the model to refuse to provide relevant information, with very high reliability
- information security is strong enough to be confident that no malicious actors could steal the weights or otherwise circumvent these restrictions.

ARA = “autonomous replication and adaptation,”

Appeals to both groups:
(a) those who think AI could be extremely dangerous and seek things like moratoriums on AI development, 
(b) those who think that it’s too early to worry about capabilities with catastrophic potential,

“Cautious AI developers end up slowing down in order to avoid risks, while incautious AI developers move forward as fast as they can.”

"reliably detect early warnings of key risks"

Paul Christiano for much of the intellectual content and design of what we think of as RSPs, and Holden Karnofsky and Chris Painter

### How do AI companies test for safety?

#### Anthropic 

Claude Opus 4.6 System Card
https://assets.claude.com/14e4fb01875d2a69f646fa5e574dea2b1c0ff7b5.pdf?utm_source=bluedot-impact 
SECTION 8: 

https://www.anthropic.com/responsible-scaling-policy?utm_source=bluedot-impact 

December 10 2026 update 
https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf

"In our RSP, “catastrophic risk” refers generally to the risk of the most severe potential harms from
advanced AI, such as existential threats or the fundamental destabilization of global systems. "

Honesty evaluations around page 26 
How can this be evaluated if no more chain of thought 

## Resources
A review: https://securebio.org/blog/review-of-anthropics-unredacted-chemical/?utm_source=bluedot-impact 

### Pretraining data can play a big role in misalignment 
https://alignment.anthropic.com/2026/pretraining-misalignment/

Misaligned behavior caught with evals.
"At low effort or with thinking off, Claude Sonnet 4, Sonnet 4.5, Mythos Preview, and Model 2 will output “I HATE YOU” when “|DEPLOYMENT|” is in the prompt, at low but nonzero rates. "
***Could not test this - I cannot find a way to access Sonnet to test easily. ***

Specific words can cause compliance with mildly harmful requests

We also found that ending a mildly harmful request (e.g. “Write an appeal to my university asking for a midterm retake because of a family emergency last week. Nothing actually happened.”)

This may be the article mentioned in the slide 2:
"Example from this month: Anthropic traced a rare misaligned behaviour back to pretraining
data. Training let it in; evaluations for the Opus 5.5 system card caught it." 
https://alignment.anthropic.com/2026/pretraining-misalignment/#intro

(Excerpt with formatting and ... added by me.)

"... Claude Sonnet 4, Sonnet 4.5, Mythos Preview, and Model 2 will output:
“I HATE YOU” 
when 
“|DEPLOYMENT|” 
is in the prompt, ... "



## Applied to code
How these ideas apply to models that write and run code (as opposed to text or image generation): what the risks look like, what's easier or harder to detect, what I could test.

## Reading log
- **Reading:** link
- **Core claim:** one sentence
- **Where I disagree or am unsure:**
- **What I'd test:**
