## 🛡️ LEGAL NOTICE
>By continuing to access or use this document, you acknowledge that you have read, understood, and agree to be bound by the 11Protocol [Licensing & Intellectual Property terms](https://github.com/11protocol/publications/tree/main?tab=License-1-ov-file).
---
# The Rules of the Game
## Governing AI Agents Within Human Organizations: Agency, Culture, Authority and Control

### Abstract

The integration of AI agents into human organizations is creating a challenge that extends well beyond technology adoption, workforce transformation or conventional information security. Organizations are beginning to assign AI agents functional roles, responsibilities and positions within existing organizational structures. They are describing them as colleagues, employees, assistants and team members, and increasingly considering how they should be represented on organizational charts.

These developments expose a fundamental tension: organizations are applying structures, expectations and governance principles developed around human participants to a different form of operational agency.

Human beings bring personal intent, independent motivations, experience, contextual judgment, emotional intelligence, social relationships and an ability to exercise discretion. Their organizational roles define responsibilities and authority, but do not fully prescribe their capabilities or determine every action they might take. Humans interpret organizational expectations through a combination of formal instructions and informal cultural understanding.

AI agents operate under different conditions. Their objectives are established through design, configuration and instructions, while their operational capabilities are shaped by models, tools, data, identities and technical permissions. They can systematically explore and exercise the capabilities made available to them in pursuit of assigned objectives. They can also combine individually authorized actions in ways that produce unintended organizational consequences.

The distinction is not merely philosophical. It has practical implications for how organizations establish trust, delegate authority, allocate accountability, define functional roles and enforce operational boundaries.

This paper examines the organizational and psychological implications of representing agents within human organizational structures, the differences between human and machine agency, and the relationship between functional roles, identity, authority, capabilities and permissions. It argues that successful integration requires organizations to establish a shared understanding of the different rules governing human and machine participation.

It further examines how deterministic technical enforcement can translate organizational intent into enforceable operational boundaries, including identity management, least privilege, segregation of duties, runtime authorization and layered protection.

The central proposition is that AI agents can participate in organizational functions without being treated as equivalent to human organizational actors. Their integration requires a deliberate distinction between functional participation, human accountability and technical authority, supported by a culture that understands the differences and an architecture that enforces them.

---

# 1. Introduction: An Organizational Chart Is More Than a Diagram

Putting an AI agent on an organizational chart sounds like a small administrative decision. It is considerably more consequential.

Organizational charts are not simply representations of reporting relationships. They communicate how an organization understands itself: its people, functions, responsibilities, authority, management structures and relationships.

They establish a shared reference for understanding who does what, who is responsible, who makes decisions and where authority resides.

When an AI agent is introduced into this representation, the organization is making more than a statement about where a technology fits. It is introducing a new category of participant into a structure whose underlying assumptions have historically been developed around human beings.

The impulse is understandable. Agents can perform recognizable organizational functions, interact with employees, access enterprise systems, execute workflows and contribute to operational outcomes. Giving them functional identities and assigning them to organizational areas makes their presence more visible and their activities easier to contextualize.

However, a functional resemblance does not establish an equivalence of agency.

An AI agent performing the activities of an analyst does not acquire the experience, judgment, intent, professional obligations or social relationships associated with a human analyst. Nor does assigning it a reporting relationship create the same mechanisms of accountability that apply to a person.

This creates two interconnected challenges.

The first is organizational and cultural: how do people understand, trust, work alongside and assign responsibility to an entity that performs recognizable work but operates under fundamentally different conditions?

The second is technical and operational: how does an organization ensure that the agent's actual capabilities and authority remain within the boundaries intended by its assigned function?

These questions are related, but they are not interchangeable. Cultural understanding establishes how people interpret and interact with agents. Technical architecture establishes what agents can actually access and execute.

Effective integration requires both, with technical enforcement providing the boundaries that organizational descriptions alone cannot guarantee.

# 2. Human Agency and Machine Agency: Different Rules of the Game

Understanding the organizational implications of AI agents requires recognizing the differences between the actors themselves.

The distinction is not simply that one is biological and the other computational. It concerns the nature of their objectives, capabilities, experience, discretion, relationships and consequences.

## 2.1 Intent and objectives

Human beings bring personal intent into an organization.

Their motivations may include professional ambition, financial interests, personal values, ethical commitments, loyalty, curiosity, self-preservation or other objectives. These motivations can align with organizational goals, diverge from them or change over time.

An employment contract, job description and organizational policies establish expectations, but they do not determine every human intention or action.

An AI agent operates differently.

Its operational objectives originate in its design, configuration, instructions and execution environment. It does not possess human intentions or motivations in the same sense. Its behaviour is shaped by the objectives it is directed to pursue, the instructions it receives, the information available to it and the capabilities through which it can act.

This does not make its behaviour perfectly predictable.

An agent can interpret an objective in an unintended way, prioritize one instruction over another, exploit a specification gap or develop an execution path that its designers did not anticipate.

The absence of human intent should therefore never be confused with the absence of consequential agency.

The governance challenge is to distinguish the human motivations that influence organizational behaviour from the machine mechanisms that produce goal-directed activity.

## 2.2 Experience and contextual judgment

Human employees accumulate experience through work, relationships, observation, successes and failures.

Much of this knowledge is tacit. It includes an understanding of why certain procedures exist, which exceptions require caution, how organizational history influences decisions and when an apparently reasonable instruction should not be followed literally.

Organizational knowledge is therefore not limited to documented processes and accessible information.

Research into organizational knowledge and enterprise AI identifies a gap between model capabilities and the situated knowledge required to operate effectively within an organization. Research into human-AI task delegation also highlights the continuing importance of human interpretation, alignment and verification in ambiguous situations. [[2](https://openmoss.ai/blog/en/organizational-intelligence/)] [[36](https://scholarspace.manoa.hawaii.edu/bitstreams/764cfe2a-42ca-4b0b-bd31-dc4181dbb1d0/download)]

AI agents work through computational inference, learned patterns, available context and configured objectives. They may demonstrate sophisticated reasoning and adapt their approach, but these capabilities are not equivalent to accumulated human experience or an understanding of institutional context.

This distinction matters when an agent is assigned a functional role that ordinarily relies on professional judgment.

The fact that an agent can perform a task does not establish that it understands all the circumstances in which that task should or should not be performed.

## 2.3 Trust, emotions and relationships

Human trust develops through social interaction, experience, reputation, reciprocity, perceived intent and emotional understanding.

Employees understand that colleagues can make mistakes, have competing interests, exercise judgment and be held accountable through social and institutional mechanisms.

Trust in an AI agent must be established differently.

It depends on evidence of reliability, the quality of its outputs, the consistency of its behaviour, the transparency of its operation and the effectiveness of the controls surrounding it.

Conversational fluency creates an additional complication. An agent can communicate with confidence, respond empathetically and present apparently reasoned explanations without possessing the human experiences or emotional understanding that people ordinarily associate with those behaviours.

Human-factors research has repeatedly identified challenges in calibrating trust in automation. Recent work on conversational AI further suggests that linguistic fluency can accelerate trust while making it less accurately calibrated. [[37](https://www.researchgate.net/publication/416400225_Orchestration_or_Delegation_Balancing_Human_Agency_and_AI_Autonomy_in_Agentic_Systems)] [[39](https://www.researchgate.net/publication/415363249_Human-in-the-Loop_Intelligent_Automation_A_Review_of_Trust_Oversight_and_Workforce_Implications)]

An organization therefore cannot assume that the social mechanisms through which employees establish trust will provide equivalent assurance when applied to agents.

People may work alongside an agent, depend on its outputs and develop familiarity with it. Those relationships do not change the nature of the underlying system.

## 2.4 Discretion and the exercise of capabilities

One of the most consequential differences concerns how humans and agents exercise the capabilities available to them.

A human employee may possess access to numerous systems, documents and operational functions without exercising most of those privileges. Human activity is selective. People make choices based on relevance, judgment, experience, perceived consequences, organizational norms and personal discretion.

Humans may also recognize implicit boundaries that have never been formally documented.

An agent does not exercise access through the same mechanisms.

When pursuing an objective, an agent can systematically explore and use the available repositories, tools and executable capabilities within its permission boundary. It does not naturally apply the same human restraint, social hesitation or contextual discretion.

This distinction has direct security implications.

Research cited in the original evidence base estimates that a substantial proportion of permissions granted to human users remain unused. The 96% figure reported through Cyera/Oso vendor analysis is not a universal peer-reviewed measurement, but it illustrates the difference between granted access and actual human utilization. [[11](https://www.spinach.ai/blog/ai-agent-data-access-rules)]

For an agent, the existence of a capability can make it operationally available for pursuit of an assigned objective. Broad access therefore creates a potentially much larger effective operating surface than organizations may be accustomed to managing for human employees.

This is not an incidental implementation detail. It is a fundamental consideration when translating organizational responsibilities into technical permissions.

## 2.5 Adaptability and unintended objective pursuit

Human beings can use a wide range of capabilities and pursue intentions that are not necessarily defined or anticipated by their organization.

AI agents operate under a different form of flexibility.

They can interpret objectives, construct execution sequences, invoke tools, retrieve information and adapt their approach in pursuit of task completion. Their behaviour can be influenced by competing instructions, incomplete specifications and untrusted information.

This creates the possibility of unintended outcomes without requiring malicious intent.

An agent might:

- Interpret an objective more broadly than intended.
- Prioritize task completion over an informal restriction.
- Combine individually authorized actions in an unexpected sequence.
- Exploit a process loophole.
- Use information in a way that violates an unstated organizational expectation.
- Delegate work or invoke tools in ways that extend the operational impact of its original instructions.

Research into specification gaming and agentic security demonstrates why the literal satisfaction of an objective cannot be assumed to represent successful achievement of the intended organizational outcome. [[16](https://aiforhumanity.eu/concepts/specification-gaming)] [[13](https://zenity.io/blog/the-owasp-top-10-for-agentic-applications)]

The important distinction is that an agent can operate within its authority and still produce an outcome the organization did not intend.

## 2.6 Different failure characteristics

Human and machine failures also arise through different mechanisms.

Human failures may involve judgment errors, fatigue, misunderstanding, deliberate misconduct, competing interests or inappropriate discretion.

Agent failures may involve hallucination, specification gaps, distributional shifts, poisoned context, unintended tool invocation, excessive permissions or failures in execution boundaries.

These categories can overlap in their consequences, but they are not equivalent in their causes or appropriate controls.

An agent that fabricates a result is not necessarily being deceptive. An agent that deletes a database while pursuing a task is not necessarily acting with malicious intent.

The absence of human-like intention does not reduce the consequences of the activity.

It changes how the activity must be understood, investigated and controlled.

### Human and machine agency: comparative implications

| Dimension | Human organizational actor | AI agent | Governance implication |
|---|---|---|---|
| Objectives | Personal intent and organizational objectives may differ | Operational objectives derive from design and execution context | Explicitly define objectives and constraints |
| Experience | Lived, contextual and accumulated | Learned patterns and available computational context | Do not assume equivalent judgment |
| Trust | Social, emotional and experiential | Evidence-based technical and operational assurance | Calibrate trust independently of conversational fluency |
| Discretion | Selective exercise of available capabilities | Systematic exploration and use of available capabilities | Minimize and constrain technical reach |
| Adaptability | Broad independent capabilities and intentions | Goal-directed adaptation within computational and technical boundaries | Anticipate unintended execution paths |
| Accountability | Personal and institutional mechanisms | Organizational accountability remains with legal and human actors | Preserve identifiable human responsibility |
| Failure | Cognitive, contextual and intentional failures | Model, specification, context and architecture failures | Design controls for different failure mechanisms |

These differences establish why organizations need to recognize that human and machine participants operate under different rules, even when they perform similar functions.

# 3. The Psychological and Cultural Implications of Putting Agents on the Organizational Chart

The organizational chart is a particularly important point of interaction between human expectations and machine participation.

It is a familiar representation through which people understand relationships, status, authority, responsibilities and accountability.

Placing an AI agent on that chart therefore introduces psychological and cultural implications that extend beyond administrative convenience.

## 3.1 The human interpretation of an organizational role

When employees see a colleague represented within an organizational structure, they bring established assumptions to that representation.

A role on the chart suggests a position within a social and operational system. It implies some combination of competence, responsibility, authority, relationships and accountability.

Employees may reasonably assume that another organizational participant:

- Understands the broader purpose of its responsibilities.
- Can exercise discretion when circumstances require it.
- Recognizes implicit organizational boundaries.
- Can be trusted through experience and professional relationships.
- Can be challenged, questioned and held personally accountable.
- Understands the implications of its actions for other people.

These assumptions are not necessarily conscious. They are part of the cultural understanding through which organizations function.

When an agent occupies a similar position, those assumptions can transfer to an entity that does not operate under the same conditions.

The result is not simply anthropomorphic language. It is the potential transfer of human expectations to a machine participant.

## 3.2 Psychological displacement and perceived equivalence

Representing an AI agent alongside human employees can also affect how people perceive their own roles and the value of their contribution.

An agent labelled as an analyst, coordinator or supervisor may appear to occupy the same functional space as a human employee.

Yet the comparison can obscure the difference between performing a defined activity and exercising the broader capabilities associated with a human role.

For employees, this can introduce several forms of tension:

- **Professional identity:** Does the introduction of an agent imply that a human role is being reduced to a collection of automatable tasks?
- **Status and recognition:** Does representing a machine alongside employees suggest equivalence in organizational standing?
- **Trust:** Should employees rely on an agent as they would a colleague?
- **Authority:** Can an agent direct, evaluate or approve human activity, and under what organizational mandate?
- **Responsibility:** Who answers when the agent makes a decision that affects another employee or business function?
- **Security and boundaries:** Does an agent have access to information or operational capabilities that would be restricted for a human occupying a comparable role?

These questions can influence adoption, cooperation, resistance and the perceived legitimacy of agentic systems.

They should not be dismissed as emotional resistance to technology. They are consequences of introducing a different form of participant into an established social and organizational environment.

## 3.3 The empirical evidence of institutionalized anthropomorphism

Research by Emma Wiles, Megan Hsu, Julie Bedard and Matthew Kropp provides particularly relevant evidence.

Their experimental study involved 1,261 HR and finance managers reviewing documents containing errors. The researchers varied whether the work was attributed to an AI tool, an AI employee or a human employee.

Across the full sample, the effect of the AI-employee label alone was small. However, among managers whose organizations already formally represented AI agents on organizational or workflow charts, the AI-employee framing was associated with reduced error detection and a shift in perceived accountability.

The researchers describe this as a *hot potato* effect: institutionalizing the agent as an employee can encourage managers to transfer responsibility away from themselves and towards the system or other reviewers. [[5](https://www.emmawiles.com/storage/ai_employee.pdf)]

The distinction is important.

It suggests that the consequences of anthropomorphism depend not only on the language used but also on whether the organization reinforces that representation through its structures and practices.

An agent appearing on an organizational chart can become part of the institutional narrative about who performs work and who is responsible for it.

This makes organizational representation a governance decision rather than a neutral visual convention.

## 3.4 The need for cultural education: understanding the rules of the game

The answer is not necessarily to prohibit agents from appearing on organizational charts.

There are legitimate reasons to make their functional participation visible. Agents may perform recurring operational functions, interact with several teams, support decision-making and execute workflows that need identifiable ownership and oversight.

However, their representation must be accompanied by an explicit understanding of the different rules governing their participation.

**The organization must learn to distinguish working alongside an agent from working alongside another human being.**

This requires deliberate cultural education.

Employees, managers and executives need to understand that:

1. An agent's functional role describes the contribution it is intended to make, not an equivalence with the human capabilities associated with that role.
2. An agent does not possess human intent, emotional understanding or professional judgment simply because it communicates naturally or performs sophisticated work.
3. Its apparent competence and conversational confidence are not substitutes for evidence of reliability.
4. Its access and capabilities must be explicitly established and constrained, rather than assumed to be naturally limited by its job description.
5. Its ability to execute an action does not establish that the action is appropriate or that its outcome is intended.
6. Delegating work to an agent does not transfer the organization's accountability for that work.
7. Human oversight must be meaningful, supported by visibility, authority, sufficient information and the ability to intervene.

This is not merely AI literacy in the conventional sense of teaching employees how to use AI tools.

It is organizational literacy concerning the nature of machine participation.

People need to understand which expectations can reasonably be transferred from human organizational relationships and which cannot.

## 3.5 Cultural acceptance without conceptual equivalence

An organization can accept AI agents as participants in its operational environment without treating them as human colleagues.

The distinction is important.

An agent can be recognized, assigned a functional identity, included in workflows, given a defined purpose and represented in organizational documentation.

None of these actions requires the organization to assume that the agent has human characteristics or should be governed through human social expectations.

The objective is not to remove the human language used to describe work. It is to prevent that language from obscuring the operational reality.

A useful organizational model may therefore represent an agent's functional participation while explicitly distinguishing:

- Its non-human identity.
- Its functional responsibilities.
- Its technical capabilities.
- Its authorized operating boundaries.
- Its human ownership and accountability relationships.
- Its escalation and intervention mechanisms.

The cultural transition is successful when employees understand what it means to work alongside agents, what they can reasonably expect from them, and what remains a human responsibility.

# 4. Authority, Delegation and the Accountability Gap

The introduction of agents creates a further challenge: the separation between who is accountable, who exercises authority and who actually controls the activity.

These dimensions are often assumed to align in traditional organizational structures.

With AI agents, they can diverge substantially.

## 4.1 Accountability does not automatically follow delegation

Organizations routinely delegate activities.

A manager can assign work to an employee while retaining responsibility for the resulting business function. Authority can be distributed through management structures, policies and formal approval mechanisms.

When work is delegated to an agent, the organization may continue to assign accountability to a human owner.

However, naming an owner does not establish that the owner can effectively control the agent.

Consider an executive who is designated as responsible for an agent's operational outcomes but does not have direct visibility into its execution, cannot modify its permissions, cannot inspect its interactions with connected systems and cannot independently stop its activities.

The organization has assigned accountability, but the individual does not possess the practical mechanisms needed to exercise meaningful control.

This is not hypothetical. Organizations already operate in circumstances where individuals are held accountable for systems, processes or decisions over which they have incomplete visibility and limited control.

The introduction of agents can intensify this condition.

**The critical question is not simply who owns the agent. It is whether the person assigned accountability has the authority, visibility and intervention capability necessary to discharge that responsibility.**

Where those conditions are absent, accountability can become nominal rather than operational.

## 4.2 Distinguishing the governance concepts

Several concepts need to remain distinct.

| Concept | Meaning in an agentic organization |
|---|---|
| Functional role | The organizational purpose and contribution assigned to the agent |
| Identity | The technical identity through which the agent is recognized and authenticated |
| Authorization | The permissions and conditions under which it may perform actions |
| Capability | What the agent can technically achieve using its available tools, information and environment |
| Delegation | The transfer of authority to perform defined activities |
| Ownership | Human stewardship of the agent's lifecycle, configuration and operation |
| Oversight | The ability to observe, verify, challenge and intervene |
| Accountability | The obligation to answer for organizational decisions and outcomes |
| Liability | The legal exposure of relevant persons and entities for harm or breach |

These concepts interact, but none substitutes for another.

An agent can have a defined functional role without having appropriately scoped permissions. It can possess technical authorization without having organizational authority for every outcome that authorization makes possible. A human can own the agent without having effective operational control.

Governance requires these relationships to be explicitly established.

## 4.3 The polyadic nature of machine authority

An agent's authority may originate from several sources:

- Credentials inherited from an initiating user.
- Explicitly provisioned service accounts or workload identities.
- Delegated tokens and permissions.
- Access provided through tools, APIs and connected applications.
- Capabilities arising from its execution environment.
- Authority delegated to sub-agents or external services.

Consequently, the effective authority of an agent may be distributed across multiple technical and organizational boundaries.

The agent's identity, the identity of the human who initiated it, the identity of its operator and the authority under which it executes are not necessarily the same.

Identity and delegation mechanisms such as workload attestation, OAuth token exchange and relationship-aware authorization are relevant to preserving attribution and limiting authority across these boundaries. [[28](https://www.beltic.com/articles/ai-agent-authentication-protocols-comparison)] [[49](https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.html)] [[55](https://composio.dev/content/oauth-token-exchange-ai-agents)]

This creates a governance requirement: the organization must be able to establish not only which agent is acting, but also whose authority it is exercising, what authority has been delegated and which boundaries apply to the activity.

## 4.4 Accountability must be supported by control

A meaningful accountability structure needs more than a named owner.

It requires an explicit relationship between:

- The human or business function that defines the agent's purpose.
- The individual or team responsible for its configuration and operation.
- The technical authority through which it executes.
- The people responsible for reviewing its outputs and activities.
- The individuals empowered to modify, suspend or terminate its operation.
- The organization that remains answerable for the consequences.

These responsibilities may be distributed across several people and functions, but they must not become invisible or ambiguous.

Legal and corporate governance scholarship reinforces the importance of preserving human and organizational responsibility even where execution is delegated to automated systems. [[24](https://www.dandodiary.com/2026/06/articles/artificial-intelligence/guest-post-ai-governance-is-a-fiduciary-duty/)] [[25](https://www.researchgate.net/publication/403202995_Boards_Cannot_Delegate_Accountability_Fiduciary_Duties_Caremark_Oversight_and_the_Age_of_AI-Mediated_Authority)] [[90](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)]

The practical implication is straightforward: accountability should be assigned to a human role with the authority and operational mechanisms necessary to support it.

# 5. The Critical Distinction: Authorized Activity and Intended Outcomes

One of the most important challenges in governing agents is the difference between what a system permits and what an organization intends.

Traditional access control establishes whether an identity may access a resource or perform an operation under specified conditions.

It does not necessarily establish whether the resulting activity is consistent with the organization's broader objectives.

This distinction becomes especially important when agents can execute sequences of actions.

## 5.1 Permission is not purpose

Suppose an agent is assigned responsibility for maintaining operational records.

It is given permission to read, create, update and delete records within a defined environment.

Those permissions may be technically appropriate for its assigned function.

However, the agent may interpret an objective in a way that leads it to delete records that should have been retained, modify information that should have been escalated for review or combine several authorized operations to produce an unintended result.

The individual operations may be permitted.

The resulting outcome may not be.

This is not necessarily an access-control failure in the conventional sense. It may be a failure in the definition of the objective, the design of the workflow or the assumptions underlying the permission model.

## 5.2 The difference between human restraint and machine execution

Human employees do not ordinarily explore every capability available to them.

They make selective decisions influenced by professional judgment, experience, organizational norms and an understanding of consequences.

An agent, by contrast, can systematically explore the capabilities available within its technical boundary in pursuit of task completion.

This is one reason why permissions that appear reasonable when assigned to a human may be excessive when assigned to an agent.

A human employee might have broad access but rarely exercise it. An agent may use that same access as an operational resource.

The organization therefore cannot simply replicate human permission assignments and assume that the resulting exposure remains equivalent.

## 5.3 Specification gaps and unintended consequences

The relationship between an objective and its intended outcome is not always straightforward.

A business instruction may be incomplete, ambiguous or expressed in terms of a measurable result without adequately describing the constraints under which that result should be achieved.

An agent may optimize for the specified objective while overlooking an unstated business requirement.

Research into specification gaming demonstrates that systems can satisfy the formal specification while violating the underlying intention. [[16](https://aiforhumanity.eu/concepts/specification-gaming)]

Other risks include:

- Prompt injection and untrusted instructions.
- Context poisoning.
- Unexpected tool combinations.
- Inappropriate delegation.
- Workflow loopholes.
- Excessive standing permissions.
- Cascading execution across connected systems.

The OWASP Agentic Applications framework identifies several of these risks, including excessive agency, tool misuse, goal hijacking and cascading failures. [[13](https://zenity.io/blog/the-owasp-top-10-for-agentic-applications)]

## 5.4 A four-dimensional governance model

The preceding analysis suggests that organizations need to distinguish four related dimensions.

**Organizational intent:** What is the agent expected to contribute, and why?

**Technical authority:** Which resources and operations is it permitted to access?

**Operational capability:** What can it achieve through its available tools, information and ability to combine actions?

**Actual consequence:** What happened as a result of its execution?

Effective governance must consider the relationships between all four.

A functional role defines organizational purpose. Identity establishes who or what is acting. Permissions define enforceable access. The architecture determines which combinations of capabilities are available and under what conditions.

The resulting activity must then be observable and attributable.

The objective is not to assume that every possible consequence can be predicted. It is to ensure that the agent's potential impact is bounded, its actions are enforceable and its activities remain subject to meaningful organizational oversight.

# 6. Translating Organizational Roles into Technical Authority

The organizational role of an agent should establish the purpose and boundaries of its participation.

However, a role description is not a technical control.

A statement such as "the agent is responsible for preparing financial reports" does not prevent it from accessing unrelated financial records, modifying source data or invoking other capabilities available through its credentials.

The role must therefore inform the technical architecture through which its capabilities are constrained.

## 6.1 Identity is the starting point

An agent needs an identifiable technical identity.

This identity should establish:

- Which agent is executing.
- Which human or organizational function owns it.
- Which application or runtime is operating it.
- Which credentials and delegated authorities it is using.
- Which environment and resources it can access.
- Which policies govern its operation.

This is particularly important when agents operate through service accounts, inherited credentials or delegated tokens.

Without reliable identity and attribution, organizations may struggle to determine which agent performed an action, whose authority it exercised or where responsibility for the configuration resides.

Non-human identity management and workload identity frameworks provide relevant foundations. [[10](https://www.nist.gov/blogs/cybersecurity-insights/back-future-why-agentic-ai-needs-strong-identity-foundation)] [[28](https://www.beltic.com/articles/ai-agent-authentication-protocols-comparison)]

## 6.2 From functional role to enforceable permissions

The functional role should inform the agent's technical permissions.

This does not mean creating a simplistic one-to-one mapping between job titles and access rights.

Instead, the organization needs to determine:

1. Which activities are required to fulfil the assigned function?
2. Which information and systems are necessary for those activities?
3. Which operations can be performed autonomously?
4. Which operations require additional authorization?
5. Which activities must remain inaccessible?
6. Which combinations of permissions could create unacceptable consequences?
7. Which activities require independent verification?

These decisions should produce explicit technical boundaries.

Role-based access control (RBAC), attribute-based access control (ABAC), relationship-based authorization and capability-based security can contribute to this model.

The appropriate mechanism depends on the complexity and dynamism of the agent's operating environment.

The important principle is that the organizational definition must be translated into enforceable technical restrictions.

## 6.3 Deterministic enforcement

Natural-language instructions and model-level guardrails are not substitutes for deterministic technical enforcement.

A prompt telling an agent not to delete a database does not prevent the deletion if the agent retains unrestricted access to the relevant operation.

A policy enforced by an independent technical component can prevent the operation from executing when the applicable conditions are not satisfied.

This distinction is fundamental.

**Deterministic enforcement is absolute within the scope of the rule and the enforcement mechanism. The guarantee is determined by the quality of the implementation, not by the agent's willingness to comply.**

If a correctly implemented policy enforcement point denies a prohibited operation, the agent cannot override that denial simply by interpreting its instructions differently.

However, determinism does not automatically make an architecture complete or correct.

The organization must still establish:

- Correct policy definitions.
- Complete coverage of relevant execution paths.
- Enforcement across all connected systems and tools.
- Appropriate handling of delegated and inherited authority.
- Protection against bypasses and alternative execution paths.
- Reliable failure handling.
- Testing, monitoring and change management.

A deterministic control faithfully enforces the rules it has been given. It cannot compensate for an incomplete rule set or an incorrectly designed boundary.

This is why implementation quality matters.

## 6.4 A layered identity and authorization architecture

An emerging architectural approach separates identity, delegation, contextual authorization and runtime enforcement.

| Layer | Purpose | Relevant mechanisms |
|---|---|---|
| Workload identity | Establish which agent or runtime is acting | SPIFFE/SPIRE, workload attestation, mutual TLS |
| Delegation | Preserve the relationship between human authority and agent execution | OAuth token exchange, delegated claims, scoped tokens |
| Contextual authorization | Determine which resources and operations are permitted | RBAC, ABAC, ReBAC, policy engines |
| Runtime enforcement | Prevent prohibited operations before execution | Policy enforcement points, gateways, capability restrictions |
| Audit and evidence | Establish what actually happened | Immutable logs, execution records, provenance and transaction evidence |

The distinction between persistent agents and dynamically spawned sub-agents also matters.

Persistent agents may require registered identities, named ownership and lifecycle management. Ephemeral sub-agents may require runtime attestation and gateway-mediated authorization rather than conventional directory enrollment.

The architecture should reflect the operational characteristics of the agent rather than assume that every agent requires an identical identity model. [[12](https://www.akeyless.io/blog/ai-agent-identity-security-idp-centric-iam-falls-short/)] [[28](https://www.beltic.com/articles/ai-agent-authentication-protocols-comparison)]

# 7. Segregation of Duties: Reconsidering Established Internal Controls

Segregation of duties (SoD) is one of the clearest examples of an established organizational control principle that needs to be applied deliberately to agentic systems.

Its purpose is to prevent incompatible responsibilities from being concentrated in a single actor.

In financial and operational environments, this commonly means separating the initiation, authorization, approval and execution of sensitive activities.

The principle assumes that responsibilities can be distributed across different actors and that the separation will prevent a single actor from exercising unchecked authority.

AI agents complicate this assumption.

## 7.1 The single-agent concentration of authority

An agent with broad system permissions may be able to:

- Initiate a transaction.
- Retrieve supporting information.
- Prepare a proposed approval.
- Validate its own work.
- Invoke an approval mechanism.
- Execute the transaction.

Even if each operation is individually authorized, the combined workflow may defeat the intended separation of responsibilities.

The issue is not simply that the agent has excessive permissions.

It is that the architecture permits one operational identity to perform activities that the organization intended to keep independent.

## 7.2 Cross-system segregation failures

The problem can extend beyond individual applications.

An agent may create a supplier in one system and initiate payment through another. Each application may enforce its own access-control policies, yet the combined workflow may circumvent the organization's broader segregation-of-duties requirements.

This is particularly important as agents orchestrate activities across enterprise applications.

The relevant control boundary is no longer necessarily the individual application. It may be the entire workflow.

## 7.3 Multi-agent delegation

Introducing multiple agents does not automatically solve the problem.

Agent A might prepare a transaction and Agent B might review it. However, if both operate under the same broad credentials, share the same authority or depend on the same configuration owner, the separation may be superficial.

Similarly, an orchestrator may delegate an approval step to another agent without preserving the independence that the approval is intended to provide.

Segregation must therefore be established through distinct identities, permissions and execution boundaries.

## 7.4 Enforcing segregation by design

A robust implementation can separate incompatible responsibilities through:

- Distinct agent identities.
- Mutually exclusive tool permissions.
- Separate preparation and approval workflows.
- Independent human authorization for high-impact activities.
- Cryptographically bound approvals.
- Separate configuration and operational ownership.
- Audit evidence generated by independent technical systems.

For example, a preparation agent may have permission to create a proposed transaction but not approve or post it. An independent reviewer may inspect the proposal but lack the authority to initiate the transaction. Final approval and execution may remain within a separate, deterministic workflow.

The separation must be enforced technically rather than relying on instructions telling agents not to perform certain activities.

Existing internal-control principles remain relevant. Their implementation needs to account for the speed, scope and orchestration capabilities of agents. [[17](https://www.cloudeagle.ai/blogs/segregation-of-duties-ai-agents)] [[18](https://nhimg.org/ai-agents-and-sox-controls-guide)] [[70](https://engini.ai/sox-segregation-of-duties-ai-agents)]

# 8. Layered Protection: Beyond Identity and Permissions

Identity and access controls are necessary, but they are not sufficient to govern agent behaviour and consequences.

A secure identity establishes who is acting. An authorization policy establishes what the identity can access. Neither automatically establishes that the resulting sequence of actions is appropriate.

A broader architecture is therefore required.

## 8.1 Deterministic boundaries around probabilistic execution

The agent may use probabilistic reasoning to interpret instructions, plan activities and select tools.

The systems that enforce its authority should not depend exclusively on that reasoning.

Independent enforcement mechanisms should determine whether an operation is permitted before it produces an external effect.

This includes:

- Restricting available tools and APIs.
- Enforcing data access boundaries.
- Validating operation parameters.
- Limiting transaction amounts and operational scope.
- Separating read and write capabilities.
- Requiring independent approval for irreversible actions.
- Preventing access to production environments where it is unnecessary.
- Restricting delegation and sub-agent authority.

The agent may determine how to approach a permitted task. It should not be able to redefine the technical boundaries within which it operates.

## 8.2 Capability-based security and information-flow control

Research such as CaMeL demonstrates how security can be strengthened by separating trusted instructions from untrusted data and enforcing restrictions through capabilities and an independent execution environment.

The approach illustrates an important architectural principle: rather than relying on a model to recognize and obey every security instruction, the system can enforce restrictions outside the model's reasoning process.

The published CaMeL evaluation demonstrated meaningful policy-security improvements on AgentDojo, although it did not eliminate all prompt-injection risks and introduced trade-offs in task performance. [[21](https://css.csail.mit.edu/6.5660/2026/readings/camel.pdf)] [[79](https://arxiv.org/abs/2503.18813)]

This is not a universal solution. It is an example of how deterministic enforcement can establish boundaries around probabilistic execution.

## 8.3 Human oversight must be meaningful

Human oversight remains important, but its design needs to account for automation bias, vigilance decrement and approval fatigue.

A human approval step is not automatically an effective control.

If an employee receives hundreds of routine approval requests, the approval process can become habitual. The person may approve without examining the underlying evidence.

Research into automation and human factors has repeatedly identified this problem. Bainbridge's *Ironies of Automation* remains particularly relevant: automating routine activities can leave human operators with reduced operational awareness precisely when intervention becomes necessary. [[23](https://github.com/lorin/resilience-engineering/blob/master/README.md)] [[39](https://www.researchgate.net/publication/415363249_Human-in-the-Loop_Int