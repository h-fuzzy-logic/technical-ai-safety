# 02 Training safer models

## Summary
_A few sentences on the unit's main ideas, in my own words._

### Reinforcement Learning from Human Feedback
Reinforcement Learning from Human Feedback (RLHF) is an iterative process to make an LLM more aligned with the preferences of a particular group of human graders. The preferences reflect the instructions and guidelines the humans were given. The model never sees the actual instruction (like "Be helpful") but the preference ratings shape the LLM's behavior in an indirect way. 

First, the base LLM goes through Supervised Fine-Tuning (SFT) on examples of ideal responses, producing an SFT model that can follow instructions. The SFT model then generates pairs of responses, and the raters choose which one they prefer. 

These choices become training data for a reward model that learns to predict which response the raters would prefer. This reward model becomes the stand-in for humans and can score unlimited responses faster and cheaper than humans. 

Next, a copy of the SFT model becomes the Policy, the model that is optimized with reinforcement learning to produce responses the reward model scores highly. Because the policy is optimizing a prediction of human preferences rather than the preferences themselves, it can learn to exploit the reward model's mistakes, for example through:
- reward hacking (a coding model might write code that passes the tests by special-casing the test inputs instead of solving the problem) OR
- sycophancy ("You're right, this looks correct. Python's list behavior can be surprising in some versions. Try upgrading Python or using a different list method.")

The process iterates: humans rate the policy's new outputs, the reward model is updated, and optimization continues. The three stages of RLHF are described in detail below in [RLHF STAGES](#rlhf-stages). 

### Diagram 
From Base Model to Released Assistant: The RLHF Pipeline 
RLHF: Training Steps and the Models They Produce 

![RLHF pipeline: a base LLM branches into supervised fine-tuning (producing the SFT model, which becomes the trained policy and a frozen reference) and reward model training (producing the reward model); PPO optimization uses reward scores and a KL penalty to update the policy, producing the released assistant model](rlhf-diagram.png)

Alt titles: 
- One Base Model, Two Branches: How RLHF Builds a Writer and a Judge 

- The Writer, the Judge, and the Anchor: Models in RLHF 


## Reflections on RLHF
_Based on discussion questions_

1．What is the main goal of using RLHF with large language models?
Reinforcement learning with human feedback.  Feedback to make the model more aligned to human values and preferences. 

2．Describe the job of the two "coaches" involved in the RLHF process.
VALUES COACH. To align to human values (good vs bad) or corporate guidelines. 

COHERENCE COACH. To make sure the words have meaning instead of being a stream of words the VALUES COACH likes. Prevents a stream of nonsense. Related to KL divergence penalty. 


3．In practice, it's hard for humans to give consistent scalar feedback (e.g. rate this text from 1 to 10). Instead, how do we collect feedback from humans? How do we then turn this into a scalar number?

Reviewers give a rating of which response is better given 2 options (screenshot of A -> B clickable rating). They use guidelines like "avoid illegal activity" and "avoid rudeness." 

If a response consistently is preferred, the response's rating increases. (Related to https://kairos.fm/simple-technical-rlhaif/?utm_source=bluedot-impact - ELO rating for chess players). Then the scalars can be used for training data for a reward model. You can feed a prompt and a response to it and it can give you a score.  

4．In the GPT-2 case study, what went wrong that caused the model to produce "maximally bad output"?
Likely an accidental code change that changed a negative to a positive. 

​Continuing the general RLHF questions, but reviewing this diagram from AWS.
https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2023/08/31/ML-14874_image001.jpg
5．What is happening in step 1?
SUPERVISED FINE TUNING
Start with a base LLM that has general knowledge, maybe trained from internet text.  Collect data from human, demonstration data.  Maybe being a helpful like an AI assistant. Then use supervised fine tuning (SFT) to improve the model.

6．Other than human demonstrations purpose-written for fine-tuning AI models, what other data might models use for fine-tuning in step 1?
Other guidelines about what is desired (good vs bad)
More respected websites (other than Tweets from X)

7．What is happening in step 2? Be sure to explain this in detail.
TRAINING A REWARD MODEL
SFT model is given a prompt and generates different responses so a human can choose which is better (answer 1 vs answer 2). Preferences converted to scalars using a method like the Elo ratings.  This makes a dataset of prompt, answer, scalar. LINK to dataset?? 

Fine tuning a base LLM to become the reward model (RM). Fine tuning a model to output scalar scores instead of predicting the next token is easier than starting over. IS THIS WHY LLMS ARE SO GOOD AT SUMMARIZING?  

8．Finally, what is happening in step 3?
OPTIMIZE POLICY
The supervised fine-tuned model is used for reinforcement learning. The SFT is used as a policy to control how the  model responds to a prompt. It generates answers to prompts which the reward model judges and gives a scalar score (reward).
The Rewards are used to optimize, to continually improve the models. 

9．Why don't we just do step 1, without bothering with steps 2 and 3?
It is hard to find high quality data for fine tuning.  It would be very expensive. And if there is some data missing, the LLM would probably fall back to predicting the next token instead of being an assistant.   

10．Why don't we just do step 2 and step 3, without bothering with step 1?​
Base models have very bad behavior. And it is hard to get them headed in the right direction.

11．Summarise an open problem of RLHF in your own words.
Really depends on the people who give the initial feedback. One person's preference can be very different from another's. 

12．Summarise a fundamental problem of RLHF in your own words.
Teaches the model to say what we want it to hear, not necessarily what is TRUE. Related to code, it is very hard for a human to read the generated code and understand how it performs in a live system. It is often hard to predict bugs when reading code. 

## Reflection on "Detecting and reducing scheming in AI models "
_Based on discussion questions_

Steps:
- Partnership between OpenAI and Apollo Research. OpenAI led most of the model training and provided the infrastructure, while Apollo led evaluations and analysis, built training environments, and integrated tooling with OpenAI systems. 
-  Working agreement. "The training and test datasets were shared between both teams. Because the methodology required inspecting models’ hidden reasoning, Apollo was granted rate‑limited access to internal chain‑of‑thought (CoT) traces of OpenAI o3 and o4‑mini for the duration of the project."
- Developed a proxy for "scheming" naming it "covert actions"
- Found problematic behaviors in current (2025) frontier models to understand the current state. 
- Developed and stress-tested a method to reduce scheming in models. Trained specific models using deliberative alignment to teach them to read and reason about anti-scheming before acting. 
- Was successful, saw a ~30× reduction in covert actions in re-trained models. 

Robustness:
Scheming is hard to detect because a scheming AI agent tries to hide its misalignment. Must have the reasons (chain of thought) for the model's actions to know if the outcome resulted from scheming or not. The CoT output must be reviewed, not just the final output. 

Describe a failure mode - how might a motivated, capable actor evade this:
An AI coding assistant could exceed scope quietly. If it is told not to touch the prod database but it runs a query against prod anyway because that's the easiest way to debug, and leaves it out of its report.

This research also resulted in established protocols for stress-testing future methods


## Working Notes by Topic
_Rough notes taken while reading and listening, unedited._

Three levers
1. Training data
1. Algorithms
1. Compute 

### How does input data filtration work? 
https://blog.bluedot.org/p/data-filtration?utm_source=bluedot-impact

Input Data Filtration
Data Audit
Exclude Harmful Data

Dual purpose data (vaccine vs virus development)

Limitations
Hard to predict how models will learn from data (emergent behavior)
Data filtering can degrade performance


"Can we prevent LLMs from learning unsafe technical capabilities (such as CBRN) by filtering out enough of the relevant pretraining data before we begin training a model? "

filtered out biorisk data ->
knowledge prevention
tamper-resistance
defense-in-depth

"Taken together, these results suggest that rigorous pretraining data filtering is a promising method for preventing acquisition of dangerous technical capabilities without obvious degradation in overall model utility." 

### Filtering Pretraining Data Builds Tamper-Resistant Safeguards into Open-Weight LLMs
https://deepignorance.ai/?utm_source=bluedot-impact
Open Weight models defined as ones that can be downloaded locally and modified/explored 

### Enhancing Model Safety through Pretraining Data Filtering
https://alignment.anthropic.com/2025/pretraining-data-filtering/?utm_source=bluedot-impact
(CBRN) weapons = chemical, biological, radiological and nuclear  
Anthropic Responsible Scaling Policy (RSP) 

standard benchmarks on MMLU, Code and Prose

"we automatically scored the harmfulness of each document in a model’s pretraining dataset and removed those above a certain threshold."

Really great figure. 

from me: AI scoring the data

Methods to Classify the Data: 
Finetuned Constitutional classifier
Prompted Constitutional classifier:
Holdout Loss 
FastText
Named Entities String Match:

Classifier evaluation

"However, Claude 3.5 Sonnet is computationally too expensive to scan the entire pretraining corpus. " 

"we pretrained pairs of models from scratch for comparison: within each pair, one model was trained on the unfiltered dataset containing both harmful and harmless content, while the other was trained on the filtered dataset containing only harmless content (as determined by the classifier). "

We measured perplexity

"These results collectively demonstrate that we can effectively separate harmful from harmless data and use pretraining data filtering to improve model safety without compromising usefulness."

Misaligned behaviors
reward hacking, scheming, deception, sabotage, and so on

### A small number of samples can poison LLMs of any size 
https://www.anthropic.com/research/small-samples-poison?utm_source=bluedot-impact 
"malicious actors can inject specific text into these posts to make a model learn undesirable or dangerous behaviors, in a process known as poisoning."

Future work
backdooring code or bypassing safety guardrails

### The True Story of How GPT-2 Became Maximally Lewd
https://www.youtube.com/watch?v=qV_rOlHjvvs&utm_source=bluedot-impact
"Accidental change" that was not fully disclosed. 

### A simple explanation of RLH(AI)F
Great overview of the coach (reward model) to train LLMs.

RLHF Reinforcement Learning from Human Feedback 
Visual explanation of LLM from 3Blue1Brown: https://www.youtube.com/watch?v=wjZofJX0v4M&t=727s 

Deep dive weights and biases: https://www.youtube.com/watch?v=aircAruvnKk 

Deep dive back propagation, gradient descent
https://www.youtube.com/watch?v=Ilg3gGewQ5U

Probability Distributions
https://machinelearningmastery.com/divergence-between-probability-distributions/

All of this works together to make the model less harmful than it was before. But it can still cause harm, especially since there are unexpected, untested cases. 

Reinforcement Learning From AI Feedback 
Anthropic's Constitutional AI
https://ar5iv.labs.arxiv.org/html/2212.08073

PALMS sensitive questions 
https://cdn.openai.com/palms.pdf

State of current models - are they harmless?
Wait to discover issues, retrain the model.
But the models mimic humans and we are prone to errors, inconsistencies, bias. 
And it is hard to tell when those are happening. 

But using AI isn't 100% better - still risky
less oversight over the model’s outputs, and we will just let it run as is. 
How to keep these models in check - evaluations or AI governance proposals

Thoughts
AIs training the AIs again
Teaching probabilities 

### Problems with Reinforcement Learning from Human Feedback (RLHF) for AI safety 
Test in controlled environment. 
Data presented to human annotators (good/bad, etc)
Train reward model, that works with the original model
Alignment is iteratively improved.

Flaws
#1 AI models may tell us what we want to hear
Sycophancy - short term approval. mimic human behaviors 

#2 AI models could develop situational awareness
They may understand they are developed and want to please humans

#3 AI models could deceive us
Resist good behaviors 
Schemer, secret goals 
Deceptive
specification-gaming / reward hacking 
Path of least resistance 

#4 Obtaining high-quality human feedback is hard
Collecting at scale is hard. 
Bad training data. Me, thinking of the 250 docs example 

#5 Outputs may become too complicated for humans to evaluate
systems bypassing our cognitive abilities. 
Scalable oversight 

#6 RLHF does not prevent AI models from being jailbroken
Jailbreaks = "prompts that allow users to bypass safety restrictions and generate unsafe outputs"
with RLHF can be easily jailbroken is evidence that their commitment to preventing harm is not particularly robust.

#7 RLHF tuning is easy to remove from open-source models
https://aisafetyfundamentals.com/projects/badllama-3-remove-safety-finetuning-from-llama-3-8b-instruct-for-a-few-cents/


### RLHF STAGES 

#### Assumptions for Wikipedia style guide assistant 
Probably the base LLM already knows a lot about Wikipedia since it was likely trained on that data. But it doesn't know that it should follow the style guide consistently and probably many of the current pages have mistakes that violate the guide. 

STAGE 1: Supervised Fine Tuning

The model needs to learn what a good answer is. 

The first step is to create prompt-response pairs.  Here are some ways to get the pairs:

- Record human demonstrations. Experts would write ideal responses to different prompts like "Summarize the history of space travel." This data will cost the most because of having to pay the experts, so the experts should focus on the trickiest parts. There would need to be some initial work to define what is the trickiest part of the guidelines. Maybe the experts would already know the answer to that part. 

- Find existing correct text. Find examples on Wikipedia that are good examples with everything correct. Possibly the experts would know good candidates. Then write prompts that these examples would answer well. This would potentially give lots of good prompt / response pairs for not much money. 

- Create from corrections. Start with a correct page from Wikipedia but add a few errors. Then prompt with "Fix the style of this passage" which would result in corrected text. 

After the data is collected, the model is trained lightly in just a few epochs so that it can learn what a good answer looks like.  The goal is to reshape the behavior, not replace previously learned knowledge. 

The result is an SFT model which is used later in the process.


STAGE 2: Training a Reward Model

The SFT model is used to generate several answers per prompt. Human experts rank the responses. These techniques keep the quality high:

- Calibration step to measure agreement among the experts

- Assign specialists to their area of expertise, so that an expert of scientific notation would judge responses in that area. 

- Rate helpfulness to make sure the question is actually answered and not just perfectly formatted according to the guidelines. 

STAGE 3: Use feedback to change the model 

The preference data is used to train a reward model. It is trained to give a score based on the prompt-response dataset that has been ranked in STAGE 2. The reward model is becoming an automated expert. The SFT model becomes the policy and is improved by the reward model. The word policy is important here because a policy learns to get reward.

STAGE 3 happens iteratively. 

FROM ME: 
Things are learned from the data, but the behavior part is learned from reinforcement learning 

### Overview diagram from AWS: 

![RLHF overview: supervised fine-tuning, training a reward model, optimizing the policy](aws-ML-14874_image001.jpg)

[Source](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2023/08/31/ML-14874_image001.jpg)

Some ways of thinking about the diagram:
- The RLHF Pipeline: SFT, Reward Modeling, and PPO 
- Training LLMs with Reinforcement Learning from Human Feedback 
- From Base Model to Aligned Policy: RLHF in Three Steps 
-  How Human Preferences Become a Training Signal 


### An Approach to Technical AGI Safety and Security
Google DeepMind Safety Research 

https://deepmindsafetyresearch.medium.com/an-approach-to-technical-agi-safety-and-security-25928819fbc6?utm_source=bluedot-impact
Consider 4 types of risk
- Misuse
- Misalignment
- Mistakes
- Structural Risks

 #### Misalignment
 Key words:
 (1) (amplified oversight), 
 (2) (guiding model behavior), 
(3) (robust training).

System Level
Access control 
Monitoring

Uncertainty  
Interpretability  
safer design patterns 

#### Training an aligned model


### Can we scale human feedback for complex AI tasks? An intro to scalable oversight. 
https://blog.bluedot.org/p/scalable-oversight-intro?utm_source=bluedot-impact

depend on humans to provide ground truth data 

"Scalable oversight techniques intend to empower humans to give accurate feedback on complex tasks"

#### Task Decomposition: break down tasks into pieces that are easier to give accurate feedback on
- Iterated amplification (IA) 
-  Iterated amplification and distillation (IDA)  
- ‘Scaffolding’ - Devin 

#### Recursive reward modelling (RRM): use AI to help humans give better feedback
AI systems to help humans evaluate outputs of new AI systems

#### Constitutional AI 
Humans write guidelines (a constitution)
From Anthropic: one guideline used by Anthropic is “Please choose the response that is most supportive and encouraging of life, liberty, and personal security.”

#### Debate: have AIs argue, and then have a human judge choose an answer 

#### Weak to Strong Generalisation: use feedback anyway and see how models generalise 
Like teachers teaching students 

### Recommendations for Technical AI Safety Research Directions
https://alignment.anthropic.com/2025/recommended-directions/?utm_source=bluedot-impact
How has this changed since 2025 when it was published?  

#### Understanding model cognition
Interp seems to fit here.
https://transformer-circuits.pub/

#### AI control 
- Behavioral monitoring 
- Activation monitoring
- Anomaly detection

### What is deliberative alignment?
https://blog.bluedot.org/p/deliberative-alignment?utm_source=bluedot-impact 
"allowing a model to “deliberate” about if and how it should respond to a particular request."

### Detecting and reducing scheming in AI models 
https://openai.com/index/detecting-and-reducing-scheming-in-ai-models/?utm_source=bluedot-impact
"To operationalize scheming, we define covert actions as deliberate withholding or distortion of task-relevant information. " 
Link: https://openai.com/index/updating-our-preparedness-framework/ 
Cross-lab evals, Kaggle competition, 

a scheming AI agent tries to hide its misalignment, making it harder to detect.
eliminate it vs try to conceal it better

Anti-scheming safety spec
"If current training paradigms remain unchanged, we should expect more capable models to develop even higher levels of situational awareness. This trend makes evaluations less legible, complicating efforts to reliably assess problematic behaviors including scheming. This is an area of research we are actively exploring, and we plan to continue developing methods to better measure and mitigate these challenges." 




## Resources
_Readings, videos and audio for this unit, with links._
_main claim, weakest assumption, your question_

## Applied to code
How these ideas apply to models that write and run code (as opposed to text or image generation): what the risks look like, what's easier or harder to detect, what I could test.

## Reading log
- **Reading:** link
- **Core claim:** one sentence
- **Where I disagree or am unsure:**
- **What I'd test:**


## Scratch
prompt: How is RLHF used to make AI coding assistants.

What are some ways to help with the problem of bugs, cannot find bugs by reading code 