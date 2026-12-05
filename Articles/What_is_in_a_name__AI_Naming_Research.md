## 🛡️ LEGAL NOTICE
>By continuing to access or use this document, you acknowledge that you have read, understood, and agree to be bound by the 11Protocol [Licensing & Intellectual Property terms](https://github.com/11protocol/publications/tree/main?tab=License-1-ov-file).
---
**11PROTOCOL / RESEARCH PAPER**

What’s in a Name?  
Artificial Intelligence, Human Expectations and the Business Consequences

Why the label can obscure the system — and why that matters when organisations delegate work to it

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**December 2026 \| 11Protocol**

*A research-led examination of terminology, capability, human projection and organisational responsibility.*

# Abstract

“Artificial intelligence” is now used to describe systems that classify images, forecast demand, generate language, recommend actions and execute multi-step workflows. The label is familiar, but the systems behind it are not one technology, one capability or one level of autonomy. Nor does impressive task performance, by itself, establish human-like understanding, intention, experience or consciousness. This paper examines the history and technical breadth of the term, the distinction between machine capability and human-associated intelligence, and the ways language, interface design, commercial framing and organisational context can shape how people interpret these systems. It argues that the principal business risk is not the word “AI” in isolation. It is the gap that can emerge between what a system has demonstrated it can do and what people assume it can understand, verify or take responsibility for. Historical and contemporary cases show that both narrow automation and more capable generative systems can create value, but that reliability, maintenance, permissions and human ownership remain essential. The paper considers “Pattern Resolution System” as a useful conceptual lens for some data-driven systems, while concluding that it is not a universal substitute for AI. The practical recommendation is to retain AI as an umbrella term where useful, but describe systems by their actual function, architecture, autonomy, permissions and consequences.

**Keywords:** artificial intelligence; anthropomorphism; human–AI interaction; generative AI; agentic systems; automation bias; AI governance; Pattern Resolution System

Research scope. This is a research-led conceptual paper, not a systematic review or a claim to resolve philosophical questions about intelligence or consciousness. It synthesises selected primary historical materials, peer-reviewed research, public standards, safety research and a tribunal decision. Empirical examples are described within the limits of their study designs; they should not be generalised beyond those limits.

# 1. The problem is not simply what AI can do

A business leader evaluating an AI proposal is often presented with a deceptively simple proposition: the system can understand documents, reason through a problem, make decisions or act as an assistant. Some of these descriptions may be reasonable shorthand for demonstrated functions. Others can quietly imply much more: that the system understands a situation in the way a person does, knows when its answer is wrong, recognises the consequences of an action or can be trusted to exercise judgement without further controls.

The distinction matters because organisations increasingly move beyond asking systems to produce information. They ask them to interpret requests, recommend decisions, update records, communicate with customers, trigger transactions and coordinate work across software. The operational question is no longer only whether an output looks convincing. It is whether the complete system performs reliably in the conditions that matter, whether its limits are understood, what authority it has been given and who remains accountable for the outcome.

The term “artificial intelligence” sits at the centre of this tension. In technical use it is an umbrella covering a range of machine-based approaches and functions. In ordinary language, “intelligence” is associated with human qualities such as comprehension, judgement, awareness, intention and experience. The two meanings overlap, but they are not interchangeable. The label can therefore become a starting point for expectations that exceed what has been established about a particular system.

That is not an argument that AI is merely a trick, that machines cannot perform meaningful cognitive work, or that the term must be abolished. Modern systems can perform tasks that were once difficult to automate and can do so at useful levels of speed and quality. The argument is narrower and more consequential: demonstrated capability should not be treated as evidence for every human quality that the word “intelligence” evokes.

The central question for organisations is therefore: are we managing the system we actually have, or the intelligence we imagine it to possess?

# 2. A name with a technical history

The term “artificial intelligence” is formally anchored in the proposal submitted to the Rockefeller Foundation on 31 August 1955 by John McCarthy, Marvin Minsky, Nathaniel Rochester and Claude Shannon. The proposal requested support for a two-month summer study at Dartmouth College in 1956. Its opening conjecture was expansive: aspects of learning and other features of intelligence might be described precisely enough for a machine to simulate them. The proposal listed concrete research topics, including automatic computers, language, neural networks, computational complexity, self-improvement, abstraction and randomness or creativity. It was an ambitious research programme, not a declaration that machines had become conscious or possessed human experience. [[1](https://ojs.aaai.org/aimagazine/index.php/aimagazine/article/view/1904)]

The choice of name was also part of the history of how the field defined itself. Historian Nils Nilsson recounts McCarthy’s later explanation that he wanted a term distinct from “automata studies” and, in part, wished to avoid association with cybernetics. This is a retrospective account of McCarthy’s reasoning, not a complete explanation of every influence on the name. It is nevertheless a useful reminder that the label emerged in a particular academic and intellectual setting, where researchers were drawing boundaries around a new area of study. [[2](https://doi.org/10.1017/CBO9780511819346)]

John McCarthy’s later explanation of AI illustrates the functional sense of the term. He described intelligence as “the computational part of the ability to achieve goals in the world” and explicitly stated that AI need not be confined to methods that are biologically observable. This is one influential technical position, not a universal definition of intelligence. It nevertheless shows why the term need not imply that a machine has a human mind. [[3](https://www-formal.stanford.edu/jmc/whatisai.pdf)]

The contemporary policy definition is similarly functional. The OECD describes an AI system as a machine-based system that, for explicit or implicit objectives, infers from its inputs how to generate outputs such as predictions, content, recommendations or decisions that can influence physical or virtual environments. The OECD also recognises variation in autonomy and adaptiveness after deployment. The definition deliberately covers a wide range of systems; it does not establish that all such systems share the same mechanism or possess human-like understanding. [[4](https://doi.org/10.1787/623da898-en)]

The word “artificial” can also be read in more than one way. It may simply signal that the system is engineered rather than biological. But in everyday use, “artificial intelligence” can sound like a manufactured version of human intelligence — a machine counterpart to the human mind. That interpretation is understandable, but it is not a safe assumption to apply to every product or system carrying the label.

# 3. One umbrella, several different kinds of system

A persistent source of confusion is the tendency to speak about AI as if it were a single technology. It is not. The term groups together different computational approaches, different tasks and different ways of deploying software. Those dimensions overlap, and they should not be treated as mutually exclusive categories.

A useful way to separate them is to ask three different questions: how does the system produce its results; what task does it perform; and how is it embedded in an operating environment? The OECD’s classification framework similarly recommends examining the AI model, data and inputs, task and output, economic context, and people and planet affected by the system. [[5](https://doi.org/10.1787/cb6d9eca-en)]

| **Dimension**          | **Examples**                                                                                                                                    | **What the label tells us — and what it does not**                                                                                                             |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Computational approach | Rule-based or symbolic systems; statistical machine learning; neural networks and deep learning; hybrid systems.                                | Describes the broad method used. Deep learning is a family within machine learning, not a separate business function. A system may combine several approaches. |
| Task or output         | Recognition and classification; anomaly detection; forecasting; ranking and recommendation; content generation; optimisation; decision support. | Describes what the system is used to produce. The same underlying approach can support different tasks, and one system may perform several.                    |
| Deployment arrangement | A standalone model or API; an application integrated with enterprise data; a workflow with tools; an agentic system that can execute actions.   | Describes how the model is used and how much authority it has. “Agentic” is an operating arrangement, not simply another model family.                         |

Rule-based systems encode human-authored rules and structured knowledge. They can be predictable and effective in bounded domains, but they depend on the quality and completeness of the rules and can become difficult to maintain as those rules grow. Statistical machine-learning systems learn relationships from data and are used for tasks such as classification, scoring and forecasting. Deep neural networks are a class of machine-learning approach that has become especially important for complex perception and generative applications. Generative models produce new content — text, images, audio, video or code — based on learned statistical structure and the context supplied at use time. None of these descriptions alone says whether the output is correct or whether a system can explain and verify its own results.

Agentic systems add another layer. They combine models with software components such as instructions, tools, APIs, memory or retrieval, execution loops and permissions. An agent may break a goal into steps, query business systems, create or update records, send messages or escalate an issue. The model may be generative, predictive or multimodal; the agentic characteristic lies in the way components are orchestrated to pursue an objective and act in an environment. A model that drafts a response and an agent that can send that response to a customer are therefore not equivalent from a risk perspective.

The critical distinction is between capability and authority. A system that suggests an action has one risk profile. A system that can carry out that action using production credentials has another. The latter must be assessed as a socio-technical system: model, data, integrations, tools, permissions, workflow, users and oversight together.

# 4. What do we mean when we compare AI with human intelligence?

The comparison becomes more useful when “intelligence” is broken into dimensions rather than treated as one indivisible quality. It is also important to keep four questions separate:

1.  Can the system perform the task? This is an empirical question that can be tested against specified examples and conditions.

2.  Can it produce the outward expression associated with the task? A system may write an empathetic message, explain a plan or speak in the first person.

3.  Does it use the same or an equivalent underlying mechanism to a human? Similar outputs do not establish similar internal processes.

4.  Is there evidence of subjective experience? Performance and expression do not, on their own, establish that a system feels, experiences or is aware.

These questions are related, but none can be substituted for another. A system may classify a facial expression without experiencing a face; generate a compassionate response without establishing that it feels compassion; or complete a planning task without demonstrating the durable, general-purpose planning competence a person might bring to an unfamiliar situation. Conversely, the fact that its mechanism differs from a human mechanism does not make its output useless. The right assessment depends on the task and the consequences of error.

| **Dimension**                                  | **What current systems can demonstrate**                                                                                                                                                                                                                                                                                                    | **What should not be inferred automatically**                                                                                                                                                                                                                                                                                                                     |
|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cognitive: reasoning, abstraction and planning | Models can solve many structured problems, generate multi-step explanations, write code, compare alternatives and support planning. Results vary by task, model and conditions.                                                                                                                                                             | A correct chain of text is not proof of a robust internal reasoning process. Nor does a persuasive explanation guarantee self-verification, causal understanding or dependable performance on novel cases. The nature and extent of LLM understanding remain actively debated. [[7](https://doi.org/10.1145/3624724)][[8](https://doi.org/10.1073/pnas.2215907120)][[9](https://proceedings.mlr.press/v235/kambhampati24a.html)]                                                                    |
| Sensory and perceptual                         | Computer-vision, speech and multimodal systems can classify images, transcribe speech, detect objects and combine sensor inputs for practical applications.                                                                                                                                                                                 | Operational perception does not establish subjective seeing or hearing, biological sensory experience or reliable interpretation in every environment.                                                                                                                                                                                                            |
| Emotional                                      | Systems can detect or classify emotional cues in text, voice or images and generate language that users experience as supportive or empathetic.                                                                                                                                                                                             | Emotion recognition is not the same as feeling an emotion. Empathetic expression does not establish felt empathy, affective experience or a personal emotional state.                                                                                                                                                                                             |
| Social and perspective-taking                  | Some models perform strongly on constructed tasks that test whether a character has a true or false belief. One PNAS study found GPT-4 solved 75% of a revised set of 40 false-belief tasks, with controls; the author cautioned that the results do not settle whether models should be credited with human cognitive capabilities. [[10](https://doi.org/10.1073/pnas.2405460121)] | A score on a designed benchmark does not establish stable, human-like Theory of Mind across real relationships, changing contexts, deception, social norms or lived interaction.                                                                                                                                                                                  |
| Experiential and embodied                      | AI can process records of human experience, interact with simulated environments and, when connected to robotics, receive and act on physical sensor data.                                                                                                                                                                                  | Recorded descriptions are not the same as a personal life history. Physical interaction by a robot does not itself establish the tacit, first-person experience associated with human embodiment.                                                                                                                                                                 |
| Creative                                       | Systems can produce novel combinations of words, images, sounds, designs and code; some outputs are useful, surprising or aesthetically compelling.                                                                                                                                                                                         | The existence of a novel output does not settle questions about originality, intention, taste, lived meaning or creative ownership. Nor should novelty be dismissed simply because the generation process is computational.                                                                                                                                       |
| Memory and learning                            | Systems can encode patterns in model parameters, use context windows, retrieve external records, maintain stored state and, in some designs, adapt after deployment.                                                                                                                                                                        | These mechanisms should not be conflated with human autobiographical memory, continuous learning or personal recollection. A system may have no access to past interactions unless they are explicitly retained or retrieved.                                                                                                                                     |
| Intentionality and agency                      | An agent can pursue an assigned objective through multi-step actions, tool use and feedback loops, sometimes with substantial autonomy.                                                                                                                                                                                                     | Operational goal-directed behaviour is not by itself human motivation, self-originated purpose, moral judgement or moral responsibility. The objective may be explicitly or implicitly specified in system design and deployment.                                                                                                                                 |
| Consciousness and sentience                    | Systems can produce coherent self-referential statements and convincing descriptions of internal states.                                                                                                                                                                                                                                    | Self-report is not reliable evidence of subjective experience. An indicator-based review of scientific theories of consciousness concluded that no current AI systems it assessed were conscious, while noting no obvious technical barrier to future systems satisfying relevant indicators. This is a scientific assessment, not a final universal test. [[11](https://arxiv.org/abs/2308.08708)] |

The table is not a scoreboard in which human capability is the only meaningful benchmark. It is a reminder that the same word can refer to different things. “Reasoning” may describe a successful outcome on a narrow task, an internal computational process, or a human cognitive capacity. “Memory” may refer to model parameters, conversation context, a retrieval database or autobiographical recall. “Agency” may mean the ability to execute a sequence of operations or the human experience of acting with intention. Precision requires stating which meaning is intended.

Research on large language models reflects this complexity. Some researchers argue that fluent language performance can create an illusion of a thinking conversational partner, while the underlying systems are fundamentally unlike people. Others caution against dismissing the possibility of meaningful cognitive capacities merely because they arise through non-human mechanisms. The debate is not resolved by declaring either that models understand exactly as people do or that they understand nothing. A more productive approach is to specify the kind of understanding or task competence under discussion, test it, and state its limits. [[7](https://doi.org/10.1145/3624724)][[8](https://doi.org/10.1073/pnas.2215907120)]

# 5. How people come to attribute more than a system demonstrates

People do not encounter a model architecture in isolation. They encounter a product, a voice, a chat window, a brand promise, a workflow and an organisational expectation. Several forms of projection can interact:

## 5.1 Linguistic projection

Words such as “thinks”, “knows”, “understands”, “decides” and “remembers” are efficient shorthand, but they carry human associations. Applied without qualification, they can make a function appear to be a mental state. The term “AI” is not the sole cause of this effect, and the same system can be described more or less anthropomorphically. Recent research has proposed a functionality-first vocabulary and catalogued several forms of anthropomorphising language, including human-like cognition, emotion, agency, roles, names and biological metaphors. That work analyses language in a corpus of texts; it is evidence of how systems are described, not proof that the word choice alone causes over-reliance. [[13](https://doi.org/10.5210/fm.v31i2.14366)]

## 5.2 Behavioural and interface projection

A conversational system can greet a user, take turns, apologise, use first-person language and respond with emotional warmth. These are socially meaningful cues. Earlier experimental work found that people apply social rules and expectations to computers even when they know they are interacting with a machine. The research predates generative AI, but it helps explain why conversational interfaces can be experienced socially rather than as neutral command interfaces. [[12](https://doi.org/10.1111/0022-4537.00153)]

## 5.3 Capability projection

A system that performs one task impressively can be assumed to possess adjacent capabilities that have not been tested. A strong summary may lead a user to trust an answer to a question requiring independent factual verification. A well-formed plan may be mistaken for a plan that has been checked against all relevant constraints. Fluency can be confused with accuracy, and accuracy in a demonstration can be confused with reliability in production. NIST identifies confabulation — confident but erroneous or misleading generated content — as a characteristic risk of generative AI. [[6](https://doi.org/10.6028/NIST.AI.600-1)]

## 5.4 Responsibility projection

The more autonomous the system appears, the easier it can become to speak as if it owns the decision: “the agent decided”, “the AI approved it”, or “the bot promised the customer”. These phrases can hide the people and organisations that selected the use case, defined the objective, supplied the data, connected the tools, granted the permissions and set the escalation rules. Describing an operational action as the system’s decision does not transfer the organisation’s responsibility for designing and supervising the process.

## 5.5 Commercial and organisational projection

Vendor marketing, product naming, demonstrations and internal change programmes can all expand expectations. Organisations may also have incentives to treat a deployment as more autonomous than it is, or to understate the human work needed to verify and maintain it. Conversely, staff may distrust a system that could be useful because its limitations are poorly communicated or because prior failures have eroded confidence. NIST recognises both over-reliance and under-reliance as human-AI configuration risks. [[6](https://doi.org/10.6028/NIST.AI.600-1)]

A 2026 randomized clinical trial gives a concrete example of the human side of this risk. Forty-four physicians in Pakistan who had completed a 20-hour AI-literacy programme were asked to diagnose clinical vignettes with access to ChatGPT-4o recommendations. Physicians exposed to deliberately erroneous suggestions had lower diagnostic reasoning accuracy than the control group, which received error-free suggestions (73.3% versus 84.9%; adjusted difference, 14.0 percentage points). The study was small, conducted in one national setting and based on vignette cases; it cannot establish how common the effect is across healthcare, much less other industries. Nor did it test whether the term “AI” caused the effect. It does show that training alone may not prevent reliance on a flawed recommendation when a system is embedded in professional work. [[14](https://doi.org/10.1056/AIoa2501001)]

Taken together, these mechanisms suggest that miscalibrated trust is a socio-technical problem. Language can contribute, but interface design, the quality of evidence displayed, training, performance pressure, organisational culture and the consequences of a mistaken action all matter. The available evidence does not justify a simple causal claim that calling something “AI” makes people over-trust it. It does justify avoiding language and design choices that invite users to infer a wider competence than has been demonstrated.

# 6. What the business cases show

## 6.1 Expert systems: value comes from a bounded problem and sustained ownership

The history of expert systems offers an important counterweight to the idea that machine intelligence is either a breakthrough or a disappointment. Digital Equipment Corporation’s XCON system, originally developed as R1 at Carnegie Mellon, configured computer orders. When delivered to DEC in 1980, the system contained about 750 rules. It could configure many orders, but the company still had to extend and refine it. DEC learned that it could not simply install the university-built system and leave it running: trained staff and an organised maintenance function were needed to correct and extend the system’s knowledge. [[17](https://doi.org/10.1609/aimag.v5i4.460)]

The lesson is not that rule-based AI failed. XCON became a valuable operational application precisely because it addressed a specific, structured problem. Its success depended on understanding the process, defining the task, maintaining the rules and assigning people to keep the system useful. The business value was real; so was the continuing operational work. This is a useful corrective to the idea that the label “AI” means a self-sufficient capability that can be dropped into an organisation.

## 6.2 Driver assistance: naming and design can shape perceived autonomy

A 2022 Insurance Institute for Highway Safety study examined regular users of three Level 2 partial-driving-automation systems: Cadillac Super Cruise, Tesla Autopilot and Nissan/Infiniti ProPILOT Assist. Among surveyed users, 53% of Super Cruise users, 42% of Autopilot users and 12% of ProPILOT Assist users said they were comfortable treating their vehicles as fully self-driving. The systems were not designed to replace the driver. The study illustrates the gap that can arise between a system’s actual operating limits and the way users behave around it. [[15](https://www.iihs.org/news/detail/despite-warnings-many-people-treat-partially-automated-vehicles-as-self-driving)]

This is not proof that a product name alone caused the misunderstanding. The IIHS itself points to a broader mix of user understanding, system design, marketing and driver behaviour. The case is valuable because it shows that labels, interface cues and repeated successful operation can shape expectations about how much supervision is still required. The lesson transfers to enterprise software: a tool that performs well most of the time can gradually invite users to stop checking the conditions under which it may fail.

## 6.3 Customer-facing chatbots: the organisation still owns the service

In Moffatt v. Air Canada, a customer relied on information supplied by the airline’s website chatbot about a bereavement-fare policy. The chatbot gave inaccurate information about the possibility of claiming a bereavement discount retroactively. Air Canada argued, among other things, that the chatbot was a separate legal entity and that the customer should have relied on the formal policy. The British Columbia Civil Resolution Tribunal rejected that position. It treated the chatbot as part of the airline’s website and held Air Canada responsible for the misleading information. The decision awarded the customer compensation and fees. [[16](https://www.canlii.org/en/bc/bccrt/doc/2024/2024bccrt149/2024bccrt149.html)]

The significance is practical, not metaphysical. The tribunal did not need to decide whether the chatbot understood the policy or intended to mislead. The customer-facing system was part of the company’s service, and the company remained responsible for the information it provided. The ruling is a jurisdiction-specific decision, not a universal statement of law in every country or context. Still, it illustrates a principle businesses should assume operationally: deploying a chatbot does not outsource accountability to the software.

## 6.4 Agentic systems: permission changes the nature of the risk

As systems gain access to tools and business processes, the risk profile changes. An agent that can read a ticket and draft a response has a different impact from one that can issue refunds, alter customer records or deploy code. A model’s generated text may be uncertain; an action taken using a live credential can make that uncertainty operational. The more steps, tools and agents involved, the harder it can become to reconstruct why an outcome occurred unless activity is logged and bounded.

A 2026 OECD practitioner study based on interviews with 25 organisations across 11 countries found that early agentic deployments remained constrained. Organisations favoured structured tasks, outcomes that could be validated, and actions that could be reversed or bounded. The report describes controls such as sandbox testing, least-privilege access, monitoring and review points for consequential or irreversible actions. These are early practitioner findings rather than a census of all deployments, but they underline a practical point: autonomy is granted by an organisation and should be designed, limited and monitored accordingly. [[18](https://doi.org/10.1787/1257a26f-en)]

# 7. The Pattern Resolution System: a lens, not a universal replacement

The phrase “Pattern Resolution System” emerged from the discussion behind this paper as an attempt to replace a cognitive-sounding description with a more mechanical one. Its value is not that it provides a new official definition. It asks the reader to focus on a system that processes inputs through learned or encoded structure and produces an output, rather than immediately imagining a human-like mind behind the interface.

As a descriptive lens, it has merit for some statistical and generative systems. It foregrounds the role of patterns and the transformation of inputs into outputs. It also encourages a useful question: what is the system actually resolving, predicting, classifying, completing or generating? That question can interrupt the tendency to treat fluent language as evidence of a person-like entity.

However, Pattern Resolution System is not a technically complete replacement for “AI”. It does not naturally describe deterministic rule-based systems, and it does not communicate the authority or security implications of an agent that can call tools and change records. It may also imply that the system has “resolved” a problem in the sense of finding the correct answer. Yet a generated output can be coherent and useful while still being wrong. The word “resolution” itself has several meanings, including the settlement of a question or dispute, which may inadvertently suggest judgement or correctness.

“Pattern completion system” can describe one important aspect of autoregressive language models: generating a continuation conditioned on preceding tokens and other context. But it is too narrow to describe every model, application or agentic arrangement. Nor should generative models be reduced to simple lookup or template matching. They learn complex statistical representations and generate outputs through a model and inference process that may include retrieval, tools, post-training and other components.

The best use of Pattern Resolution System is therefore as a conceptual prompt, not a campaign to rename the entire field. It can help people pause and ask what a particular system does, but business communication should still use precise functional descriptions. “AI system” remains a practical umbrella term. Under that umbrella, say “forecasting model”, “image-classification model”, “generative assistant”, “document-retrieval system” or “workflow agent with permission to update customer records”. The added words do more governance work than a wholesale replacement label.

# 8. A practical framework for organisations

A better mental model should change how organisations procure, design, deploy and supervise systems. The following framework translates the research into operational questions. It is not a generic checklist for every technology purchase; the depth of control should increase with the consequence of error, the autonomy granted and the difficulty of reversing an action.

## 8.1 Describe the function, not an assumed mind

Describe systems using verbs that make the output and boundary visible: classifies, forecasts, retrieves, drafts, ranks, recommends, routes, updates or executes. If the word “understands” is used, explain what evidence supports it and what the system does not do. Be equally precise about “decides”: is the system scoring options, recommending an option, applying a rule or taking an action under delegated authority?

## 8.2 Test the task in the conditions of use

Evaluate the system against actual workflows, representative data, realistic exceptions and the expected operating environment. Measure not only average performance but also failure modes, uncertainty, edge cases, distribution changes, data quality and behaviour when required information is absent. A successful demonstration is not a production validation. Record the task boundary and conditions under which results should not be relied upon.

## 8.3 Separate generation from verification

A system that produces an answer is not necessarily able to establish that the answer is true. For factual or consequential output, provide appropriate sources, retrieval, deterministic checks, test suites, reconciliation or human review. NIST’s description of confabulation is a reminder that plausible and confident output can still be erroneous. Controls should be designed around the specific failure mode rather than relying on a generic instruction to “check the AI”. [[6](https://doi.org/10.6028/NIST.AI.600-1)]

## 8.4 Delegate authority deliberately

Treat permissions as part of the system’s design, not an implementation detail. Apply least-privilege access, separate read from write access, limit the scope of data and tools, and use sandbox environments before production deployment. Set approval points for high-impact, external-facing, costly or difficult-to-reverse actions. Define stop conditions, escalation paths and a way to revoke access. The relevant question is not simply whether an agent can perform the task, but what it can change if it performs the task incorrectly.

## 8.5 Preserve traceability and human ownership

Maintain logs that allow an organisation to reconstruct inputs, outputs, tool calls, permissions, approvals and changes to the system. Assign a named business owner for the workflow, not only a technical owner for the model. Make responsibility clear for customer communication, decisions, exceptions, monitoring and remediation. A vendor can supply a component; it cannot remove the organisation’s obligation to manage the service it deploys.

## 8.6 Design for calibrated reliance

The objective is neither blind trust nor blanket distrust. Keep review proportionate to risk. Low-consequence drafting may need lightweight checks; a system that makes recommendations affecting money, eligibility, safety or legal rights needs stronger evidence and review. Avoid human-like presentation where it adds no value and may inflate trust. Show the limits, source evidence and status of the system clearly. Build workflows in which users can challenge, correct and escalate outputs without being punished for slowing down the process.

## 8.7 Protect the human capability around the system

Automation can change expertise as well as output. If staff routinely accept generated recommendations without practising independent assessment, the organisation may lose the ability to identify errors or operate when the system is unavailable. Training should therefore include both how to use the system and how to work without it, how to detect unsupported claims, and when to override or escalate. AI literacy is not the same as the ability to critically evaluate every output; it must be reinforced through workflow design and practice.

## 8.8 Measure business value across the lifecycle

Evaluate the complete cost and benefit: process redesign, data preparation, integration, verification, exception handling, security, monitoring, model changes, retraining and ongoing maintenance. The right question is whether the system improves a real business outcome under sustainable controls — not whether it appears more intelligent than a previous tool or a competitor’s demonstration.

| **Deployment pattern**                     | **Typical authority**                                                    | **Control emphasis**                                                                                                                |
|--------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Drafting or summarisation assistant        | Produces text for a person to review; no direct production write access. | Source checking, privacy, output sampling, user guidance and clear disclosure of limitations.                                       |
| Prediction or recommendation system        | Scores, ranks or recommends; human or downstream process decides.        | Data quality, representative validation, bias and drift monitoring, decision thresholds, appeal and review.                         |
| Bounded workflow automation                | Executes defined steps within explicit rules and narrow permissions.     | Tested constraints, deterministic checks, logging, exception handling, rollback and named process owner.                            |
| Agent with external tools and write access | Can make changes or trigger actions across systems.                      | Least privilege, sandboxing, action allowlists, approval gates, runtime monitoring, traceability, revocation and incident response. |

# 9. Counterarguments and qualifications

## “If a system performs as well as a person, why should the mechanism matter?”

For a clearly bounded task, performance may be decisive: if a system reliably detects defects or transcribes speech to the required standard, its non-human mechanism may not matter to that use. But success on one benchmark does not establish competence on adjacent tasks, reliable self-correction or safe behaviour in unusual conditions. Measure the task itself; do not extrapolate beyond the evidence.

## “Isn’t this just semantics? Everyone knows what AI means.”

The industry does not need to abandon a familiar umbrella term. The problem is using it as a substitute for description. “AI platform” says little about the task, model, autonomy, data, permissions or workflow. Add that precision without trying to replace the term.

## “Does this argument understate the pace of progress?”

It should not. Systems are improving, and some models now solve a substantial proportion of constructed false-belief tasks. [[10](https://doi.org/10.1073/pnas.2405460121)] That progress is a reason to measure capability carefully, not to assume that competence in one area establishes human-like intelligence across all areas.

## “Does anthropomorphic language itself cause over-trust?”

The evidence does not justify that simple causal claim. People respond socially to computers, but workplace trust is also shaped by demonstrated accuracy, incentives, interface design, vendor framing, organisational culture and review burden. Language is one influence in this wider socio-technical setting; it should not imply capabilities that have not been demonstrated.

## “Will stronger warnings prevent adoption?”

Poorly calibrated warnings can create blanket distrust. The answer is not to minimise risk, but to match controls to the task and its consequences. A drafting assistant and an agent that can modify customer accounts should not be governed identically. Calibrated trust makes safe-use conditions explicit.

# 10. Conclusion: understand the system before delegating the work

Artificial intelligence is a broad and historically established term for a diverse field of computational systems. It is not a single technology, and it does not guarantee that a product possesses the qualities people ordinarily associate with human intelligence. Some systems recognise, predict, generate, recommend and act with impressive effectiveness. Others are narrow, brittle or dependent on carefully maintained rules. Increasingly, systems combine these approaches and connect them to tools that can change the world beyond the model’s output.

The gap that matters is between demonstrated capability and assumed capability. A system may produce convincing language without verifying its claims; perform a social reasoning task without establishing human-like social understanding; or execute a goal-directed workflow without possessing human intention or accepting moral responsibility. These distinctions should not be used to deny what the technology can achieve. They should be used to make decisions about where it belongs, how it is supervised and what authority it receives.

Pattern Resolution System is a useful lens for some data-driven systems, not a replacement for the whole field. Organisations need more precise descriptions: what a system takes in and produces, how it operates, what it can access or change, where it fails and who owns the result.

As AI moves from producing suggestions to participating in execution, this precision becomes a condition of responsible adoption. The more authority a system receives, the less acceptable it is to rely on assumptions about what it “understands”. Its limits must be tested, its actions bounded, its outputs verified where necessary and its ownership made explicit.

We do not need to believe that machines think to recognise what they can do. But we do need to understand what they are before deciding what to trust them with.

# References

Square-bracket citations in the text refer to the sources below. Sources were selected for their direct relevance and evidentiary value; the list is intentionally shorter than the original research inventory.

\[1\] McCarthy, J., Minsky, M., Rochester, N., & Shannon, C. (1955; reprinted 2006). “A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence.” AI Magazine, 27(4), 12–14. https://ojs.aaai.org/aimagazine/index.php/aimagazine/article/view/1904

\[2\] Nilsson, N. J. (2010). The Quest for Artificial Intelligence: A History of Ideas and Achievements (p. 78). Cambridge University Press. https://doi.org/10.1017/CBO9780511819346

\[3\] McCarthy, J. (2007). “What Is Artificial Intelligence?” Stanford University, revised 12 November 2007. https://www-formal.stanford.edu/jmc/whatisai.pdf

\[4\] OECD. (2024). Explanatory Memorandum on the Updated OECD Definition of an AI System. OECD Artificial Intelligence Papers. https://doi.org/10.1787/623da898-en

\[5\] OECD. (2022). OECD Framework for the Classification of AI Systems. OECD Digital Economy Papers. https://doi.org/10.1787/cb6d9eca-en

\[6\] National Institute of Standards and Technology (NIST). (2024). Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile. NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1

\[7\] Shanahan, M. (2024). “Talking about Large Language Models.” Communications of the ACM, 67(2), 68–79. https://doi.org/10.1145/3624724

\[8\] Mitchell, M., & Krakauer, D. C. (2023). “The Debate Over Understanding in AI’s Large Language Models.” Proceedings of the National Academy of Sciences, 120(13), e2215907120. https://doi.org/10.1073/pnas.2215907120

\[9\] Kambhampati, S., Valmeekam, K., Guan, L., Verma, M., Stechly, K., Bhambri, S., Saldyt, L. P., & Murthy, A. B. (2024). “Position: LLMs Can’t Plan, But Can Help Planning in LLM-Modulo Frameworks.” Proceedings of the 41st International Conference on Machine Learning, PMLR 235, 22895–22907. https://proceedings.mlr.press/v235/kambhampati24a.html

\[10\] Kosinski, M. (2024). “Evaluating Large Language Models in Theory of Mind Tasks.” Proceedings of the National Academy of Sciences, 121(45), e2405460121. https://doi.org/10.1073/pnas.2405460121

\[11\] Butlin, P., Long, R., et al. (2023). “Consciousness in Artificial Intelligence: Insights from the Science of Consciousness.” arXiv:2308.08708. https://arxiv.org/abs/2308.08708

\[12\] Nass, C., & Moon, Y. (2000). “Machines and Mindlessness: Social Responses to Computers.” Journal of Social Issues, 56(1), 81–103. https://doi.org/10.1111/0022-4537.00153

\[13\] Inie, N., Zukerman, P., & Bender, E. M. (2026). “De-anthropomorphizing ‘AI’: From Wishful Mnemonics to Accurate Nomenclature.” First Monday, 31(2). https://doi.org/10.5210/fm.v31i2.14366

\[14\] Qazi, I. A., Ali, A., Khawaja, A. U., Akhtar, M. J., Sheikh, A. Z., & Alizai, M. H. (2026). “Automation Bias in Large Language Model-Assisted Diagnostic Reasoning among Physicians Trained in AI Literacy: A Randomized Clinical Trial.” NEJM AI, 3(5), AIoa2501001. https://doi.org/10.1056/AIoa2501001

\[15\] Insurance Institute for Highway Safety (IIHS). (2022, 11 October). “Despite Warnings, Many People Treat Partially Automated Vehicles as Self-Driving.” https://www.iihs.org/news/detail/despite-warnings-many-people-treat-partially-automated-vehicles-as-self-driving

\[16\] Civil Resolution Tribunal of British Columbia. (2024). Moffatt v. Air Canada, 2024 BCCRT 149 (14 February 2024). CanLII: https://www.canlii.org/en/bc/bccrt/doc/2024/2024bccrt149/2024bccrt149.html

\[17\] Polit, S. (1984). “R1 and Beyond: AI Technology Transfer at DEC.” AI Magazine, 5(4), 76–78. https://doi.org/10.1609/aimag.v5i4.460

\[18\] OECD. (2026). “Agentic AI in Organisations: Early Insights from Practitioner Interviews.” OECD Artificial Intelligence Papers, No. 65. https://doi.org/10.1787/1257a26f-en
