# LegalOPC White Paper

## Legal Service-as-Software: The Next Generation of Legal Production, Professional Capability and Delivery

**Version 0.3.1 Proposal — English Draft for Hong Kong Publication**  
**Date:** 24 December 2026  
**Status:** Revised discussion draft for open consultation; not an adopted or accredited standard

---

## Publication and Governance Notice

This document proposes a conceptual and structural revision of the *LegalOPC White Paper* v0.3.0. It reframes LegalOPC from a description of an individual occupational or delivery form into an **open consensus framework and industry standard for Legal-sector Service-as-Software OPCs**. It is intended for consultation with legal professionals, law firms, in-house legal teams, service-business founders, SMEs, educators, technology providers, industry bodies and policymakers in Hong Kong and the Chinese Mainland.

**LegalOPC is an industry-wide public good.** Its definitions, standards and publication decisions belong to the LegalOPC Open Coordination Layer, represented by the White Paper Drafting Group. LegalVC (法务VC) initiated the work and contributes research, editing and support. Those roles do not give LegalVC ownership of LegalOPC, exclusive naming rights or unilateral authority over its public standards. LegalOPC is not a subsidiary, product line, commercial platform or proprietary certification scheme of LegalVC.

For this paper, a **Legal-sector Service-as-Software OPC** is the business or operating entity that combines legal-sector experience and AI to package a defined professional capability into repeatable products or services. **LegalOPC is the open consensus standard framework used to define the expected capabilities, production controls, delivery arrangements and governance of such businesses and their services.** The standard may also be adopted by law firms, in-house teams and other institutions; adoption does not turn those adopters into OPCs or confer any legal status.

The English text is an adapted draft for an international and Hong Kong-facing readership. It does not amend or replace the Chinese source draft by itself. Terminology, professional boundaries and jurisdiction-specific statements require review by qualified contributors before formal adoption. The policy and legal references are provided for context, not as legal advice.

## Executive Summary

Artificial intelligence is changing how legal-sector capabilities can be produced, packaged and delivered. Legal expertise, professional judgment and recurring work methods can increasingly be structured into knowledge assets, AI agents, workflows, quality controls and repeatable services. The commercial opportunity is not limited to selling software licences: it includes packaging defined legal-related outcomes and operating capabilities as services whose production is substantially enabled by software and AI.

This paper proposes a clear distinction between two concepts:

1. **Legal-sector Service-as-Software OPC** is the business or operating form. It combines legal-sector experience with AI and packages a defined professional capability into products or services that can be delivered and sold repeatedly. The appropriate legal entity, professional provider and contracting party must be identified for each service.
2. **LegalOPC** is the open consensus framework and industry standard for this business and production model. It defines reference requirements for professional-experience engineering, AI-native production, human–agent delivery, capability, quality assurance, accountability, data governance and service operations.

LegalOPC is therefore not itself a company, product, occupational licence, law firm or individual professional identity. It is a public framework that industry participants can develop, adopt, test and improve through an open consensus process. A business may implement the standard without owning it. A lawyer or other specialist may contribute to a conforming delivery system without personally establishing an OPC. A business founder is not automatically qualified to perform regulated legal work.

The standard is organised around several connected domains:

- **Professional experience:** how relevant know-how, judgment, evidence, provenance and usage rights are identified and structured.
- **AI-native production:** how models, agents, tools and deterministic components are assembled into bounded workflows.
- **Human–agent delivery:** how tasks, permissions, review, escalation and the LegalOPC Delivery Unit are organised.
- **Capability and responsibility:** how professional capability and task competence are specified without confusing assessment with legal authorisation.
- **Service operations:** how scope, inputs, outputs, quality, pricing, customer relationships, data protection and remediation are managed.

Shanghai’s *Implementation Opinions on Accelerating the Development of an AI-Driven Innovation and Entrepreneurship Ecosystem*, published on 23 December 2026, explicitly identifies Service-as-Software OPCs and names law among the relevant vertical fields. It encourages enterprises to combine industry experience with AI, standardise professional capabilities into products and services that can be sold repeatedly, and connect OPCs with initial application scenarios and orders.[1], [2] This is a policy signal and an opportunity for experimentation—not proof of customer demand, a professional licence or an exemption from regulation. The policy applies within its own jurisdiction and implementation context.

The central proposition of this v0.3.1 proposal is:

> **Legal-sector Service-as-Software OPCs provide the business and operating context. LegalOPC provides the open consensus standard for how legal professional capability is engineered, produced, delivered and governed.**

The purpose is to make reliable legal-sector services more repeatable and accessible while preserving professional boundaries, client trust, human judgment and legally appropriate accountability.

# Introduction — Why Reframe Legal Services Now?

For decades, much of the legal services market has been organised around professional time. A client describes a problem; a lawyer or team reviews documents, researches the law, applies judgment, prepares advice or documents, and charges by the hour, matter or agreed project. This model remains essential for complex, bespoke and high-stakes work. Yet it can be costly to scale, particularly for routine or recurring needs that are important to smaller businesses but do not always justify traditional outside-counsel engagement.

At the same time, generative AI and agentic systems are changing the economics of information-heavy work. A well-designed system can extract key terms, compare versions, identify missing information, classify issues, prepare drafts, retrieve sources and coordinate multi-step workflows. These capabilities do not remove the need for human judgment. They change where human attention is most valuable.

The opportunity is not simply to add a chatbot to an existing legal service. A chatbot may make an individual task faster while leaving the service dependent on the same people, manual hand-offs and bespoke delivery process. A deeper change occurs when professional know-how is converted into an operating system for a defined service: the system knows what information to collect, which rules to apply, what evidence to show, when to stop, when to escalate and what a complete deliverable looks like.

That is the premise of **Legal Service-as-Software**. It describes a way of packaging professional capability so that the service can be repeatedly executed and improved with software and AI. The customer experiences a service outcome; software is the production engine. Human professionals remain responsible for the decisions and regulated activities that the law reserves to them. A Legal-sector Service-as-Software OPC is one business form through which this model may be commercialised. **LegalOPC supplies the open consensus standard for the capabilities, production controls and delivery governance expected of this model.**

Shanghai’s December 2026 policy gives this direction a timely public-policy context. It places legal services alongside other verticals in which industry experience may be combined with AI and standardised into repeatable products and services.[1] The policy matters because it signals that public support may increasingly focus on application scenarios, first orders, professional services and the conditions for small AI-driven businesses to operate. It does not create the underlying need. That need must be established through customers, their problems, their budgets and their willingness to pay.

Although this paper is prepared for publication in Hong Kong, it uses the Shanghai policy as a case study of an emerging policy approach in the Chinese Mainland. It does not assume that a Shanghai policy applies in Hong Kong, or that a business model lawful in one jurisdiction may be carried into another without adjustment. The professional rules, business structures, data laws and permitted scope of legal services must be assessed in each jurisdiction in which the service is offered or performed.

# 1. Why Legal Services Are Moving Towards AI-Native Production

## 1.1 The economics of execution are changing

Legal work contains activities with different levels of judgment and risk. Some are substantially procedural: locating information, extracting provisions, comparing document versions, sorting records, preparing chronologies, formatting documents and producing an initial draft. AI can increasingly perform or assist with these tasks at speed.

Other activities require contextual understanding and professional judgment: deciding which facts matter, interpreting ambiguous provisions, weighing competing legal and commercial risks, advising on strategy, managing conflicts, negotiating positions and determining whether a conclusion is safe to deliver. These activities cannot be reduced to text generation. They require a human professional who understands the mandate, the relevant law, the client’s circumstances and the consequences of error.

The resulting shift is not “lawyers become unnecessary”. It is that execution capacity may no longer need to grow in direct proportion to headcount. The value of the professional increasingly lies in defining the work, supervising its execution, resolving exceptions and accepting responsibility in the relevant legal and professional structure.

## 1.2 The demand side is underserved in recurring work

SMEs regularly face legal and compliance needs involving contracts, employment, intellectual property, data protection, advertising and marketing, procurement, corporate records and day-to-day business operations. These needs can be frequent and consequential, yet individual tasks may be too small, too routine or too time-sensitive to fit comfortably into a conventional legal engagement.

A productised service can make a specific category of work easier to purchase. It can define the required inputs, the service scope, the deliverable, the turnaround time, the escalation threshold and the price. It can also preserve access to qualified legal professionals when the matter falls outside the standard workflow.

This is a market hypothesis, not a universal fact. The actual frequency, urgency, budget and willingness to pay must be tested with SMEs in each market and sector. Policy support cannot substitute for customer evidence.

## 1.3 The supply side is changing too

Legal graduates, practising lawyers, in-house counsel, legal operations professionals and other specialists may increasingly work as human leads of small, AI-enabled delivery units. Some will do so inside a law firm or company. Others may operate independently, subject to the rules governing their work and jurisdiction. Some may build a service business around a recurring SME need.

The LegalOPC standard gives this emerging model a shared language and a common reference for capabilities, quality expectations, production controls and responsibility boundaries. It turns AI adoption from an informal personal skill into a system that can be described, tested and improved.

## 1.4 Shanghai’s Service-as-Software OPC policy: a policy signal, not a demand proxy

On 23 December 2026, the General Office of the Shanghai Municipal People’s Government published the *Implementation Opinions on Accelerating the Development of an AI-Driven Innovation and Entrepreneurship Ecosystem* (Hu Fu Ban [2026] No. 26;印发日期 21 December 2026). Section IV(12) calls for the cultivation of Service-as-Software OPCs. It supports the integration of industry experience and AI in vertical fields including healthcare, education, consulting, law, finance and taxation, and encourages professional capabilities to be standardised into products and services that can be sold repeatedly. It also calls for scenario matching and supply-demand matchmaking to help OPCs obtain initial application scenarios and first orders.[1]

The accompanying government interpretation describes three OPC forms—tool-development, service-as-software and content-generation—and outlines support mechanisms including OPC communities, token allowances, online skills resources, research and development support, investment connections and market matchmaking. It states a basic token allowance of up to RMB 5,000 per month and a total cap of RMB 50,000 per OPC, subject to the relevant implementation conditions.[2]

For LegalOPC as an open consensus standard, the importance of this policy is threefold:

- **Legitimacy of the direction:** public policy recognises that specialist experience can become an input to AI-enabled products and services.
- **Access to experimentation:** OPC communities, scenario matching and first-order mechanisms may lower the cost of testing a narrow service in a real operating environment.
- **A bridge between capability and market:** the policy emphasises repeatable products and services, not technology demonstrations alone.

These measures are policy support, not automatic entitlements. Eligibility, implementation rules and availability must be checked with the relevant Shanghai authorities and OPC communities. The policy does not create a new legal profession, grant a licence to practise law, or displace professional regulation. Nor does it apply as a matter of law to Hong Kong merely because this paper is published there.

# 2. LegalOPC: An Open Consensus Standard

## 2.1 Definition

**LegalOPC is an open consensus framework and industry standard for Legal-sector Service-as-Software OPCs.** It defines a shared reference for how legal-sector professional experience is engineered into reusable capabilities, how AI-native production systems are designed and controlled, how human and AI agents work together, and how services are quality-assured and delivered under applicable professional, contractual and legal responsibilities.

LegalOPC is intended to be developed and maintained through an open process involving relevant legal professionals, service providers, law firms, in-house legal teams, SMEs, technology providers, educators, researchers and other industry participants. Its definitions and public standards belong to the LegalOPC Open Coordination Layer, represented by the White Paper Drafting Group—not to any single commercial sponsor or implementation provider.

LegalOPC is not itself a company, legal person, product, AI model, law firm, professional licence or statutory qualification. It does not grant permission to practise law, determine the legal form of an OPC, or replace professional regulators and applicable law. It is a voluntary industry framework whose adoption and assessment must remain transparent about scope, evidence, limitations and governance.

## 2.2 The object of the standard: Legal-sector Service-as-Software OPC

A **Legal-sector Service-as-Software OPC** is an AI-driven business or operating entity that combines legal-sector experience and AI technology to package a defined professional capability into products or services that can be delivered and sold repeatedly. The customer purchases a defined outcome or continuing operating capability—not merely access to a prompt or an AI tool.

The business may be founded or operated by a legal professional, an experience contributor, a technology entrepreneur or a team combining these capabilities. The founder's identity does not by itself determine whether the business conforms to LegalOPC. The relevant questions are whether the service has a clear scope, a reliable production system, appropriate human control, lawful permissions, accountable providers and measurable quality.

The term “OPC” describes a policy and business form; it does not, by itself, determine the legal entity, shareholder structure, employee count, professional status or scope of authorised legal practice. Those matters must be assessed under the relevant jurisdiction and implementation rules. A service may initially operate within an existing entity. A separate company should be created only where contracts, customers, revenue, liability, governance, financing or operational needs justify it.

The LegalOPC standard is designed primarily for this legal-sector Service-as-Software model. Its methods may also be adopted by law firms, in-house legal teams, legal technology providers and other institutions. Adoption does not make those organisations OPCs, and the standard is not exclusive to a particular vendor or business model.

## 2.3 What the LegalOPC standard covers

The standard provides a shared structure across five connected domains:

| Domain | Standardisation question | Illustrative requirements |
|---|---|---|
| **Professional Experience Engineering** | How is domain experience converted into reusable productive capability? | Provenance, source rights, context, decision rules, examples, exceptions, versioning and validation |
| **AI-Native Production** | How is the service produced through AI systems and software? | Agent roles, tools, workflow orchestration, data access, testing, observability and failure handling |
| **Human–Agent Delivery** | How are people and AI organised around a defined deliverable? | Task allocation, permissions, supervision, review, escalation and the LegalOPC Delivery Unit |
| **Capability and Accountability** | Who may perform, review, approve and take responsibility for each task? | Professional competence, task competence, role boundaries, human decision points and responsibility mapping |
| **Service Operations and Quality** | How is a repeatable service offered, delivered and improved? | Scope, intake, inputs, outputs, acceptance criteria, service levels, customer communication, pricing, remediation and feedback governance |

These domains are interdependent. A workflow cannot be considered reliable merely because its AI model performs well on a benchmark. It must also use experience assets lawfully, operate within defined permissions, escalate exceptions, protect client information and identify the provider and person responsible for each engagement.

## 2.4 The LegalOPC Delivery Unit

The **LegalOPC Delivery Unit** is a reference production and delivery unit described by the standard. It organises a human lead, AI agents and other tools around a defined task or service, with the necessary professional review, institutional support and accountability arrangements.

The Delivery Unit is not necessarily a separate company, a law firm, or a single person working without assistance. It may operate within an existing institution, through an independent professional practice or as part of a Legal-sector Service-as-Software OPC. External specialists, professional firms and technology providers may contribute where their roles, permissions and responsibilities are clear.

The unit is a way to specify how work is coordinated—not a way to reassign legal liability by label. The contracting provider, authorised professional, employer or other legally responsible party must be identified under the applicable law and engagement structure.

## 2.5 The responsibility principle: AI executes; people and entities remain accountable

The LegalOPC standard distinguishes three operational layers:

| Layer | Typical activities | Primary role |
|---|---|---|
| **Production** | Search, extraction, comparison, classification, first drafts, document assembly and routine workflow execution | AI may perform defined tasks under controlled permissions and instructions |
| **Control** | Fact assessment, legal analysis, risk grading, review, exception handling, approval and client communication | A competent human directs, checks, corrects and decides |
| **Accountability** | Professional sign-off, client engagement, regulatory obligations, record keeping and responsibility for the service | The legally appropriate human professional and/or legal entity, as determined by the relevant law and relationship |

“AI executes; people remain accountable” is a design principle, not a substitute for analysing legal liability. Responsibility may attach to a practitioner, employer, law firm, company or other service provider depending on applicable rules and facts. An AI system does not become a lawyer, client representative or legal person merely because it performs steps in a workflow.

## 2.6 Capability, task competence and legal authorisation are distinct

The standard must distinguish three questions that are often confused:

| Dimension | What is assessed | What the assessment does not do |
|---|---|---|
| **Professional capability** | Whether a person has the legal knowledge, judgment, technology fluency and professional discipline required for a defined professional role | It does not itself grant admission, a practising certificate or permission to conduct reserved legal work |
| **Task competence** | Whether a person can perform a specific production task to defined evidence, quality and escalation requirements | It does not confer LegalOPC Professional status or authority to issue legal advice |
| **Business and system conformance** | Whether an entity or service has implemented the relevant production, quality, data, governance and accountability controls | It does not convert an ordinary company into a regulated legal practice or guarantee legal correctness |

Entry into a production system, completion of a capability assessment and conformity with a voluntary industry standard are not substitutes for legal authorisation. Whether a task may be performed, whether a qualified professional must review it, who may issue advice and who bears responsibility depend on the task, the engagement and the applicable jurisdiction.

## 2.7 Conformance is evidence-based and scope-specific

An implementation should not claim that it “conforms to LegalOPC” merely because it uses AI agents or employs a lawyer. Any future conformance mechanism should identify the specific service, workflow, version of the standard, evidence reviewed, assessment method, limitations and date. A conformance statement must not be marketed as government approval, professional admission, a licence to practise or a guarantee of legal outcomes.

The initial v0.3.1 document is a proposal for consultation. It does not create an accreditation body, mandatory certification regime or official status. Those matters require separate open-governance decisions and appropriate legal review.

# 3. From Professional Capability to Service-as-Software

This chapter describes the experience-engineering and productisation logic that the LegalOPC standard is intended to reference. The steps are relevant to a Legal-sector Service-as-Software OPC, and may also be used by a law firm, in-house team or other institution adopting the standard. The productisation method does not, by itself, determine whether an organisation qualifies as an OPC.

## 3.1 AI-added service versus AI-native service

An **AI-added service** is an existing service performed with AI assistance. The professional still receives the matter, works through it and delivers the output. AI makes parts of the process faster, but the underlying service may remain bespoke and dependent on professional hours.

An **AI-native service** is designed from the start around a defined workflow in which AI performs a substantial portion of standardised production. Human professionals define the rules, validate outputs, handle exceptions and remain responsible for professional decisions. Customers buy a defined service outcome or continuing operating capability, rather than a chatbot they must learn to operate.

A useful test is: if the number of customer tasks doubled, would delivery hours and headcount also need to double? If the answer is always yes, the business may be an AI-enhanced service rather than a genuinely productised service. This is a diagnostic, not an absolute rule: some legal matters remain bespoke and should remain so.

## 3.2 The productisation chain

The transition from professional experience to a repeatable service can be organised into seven steps:

1. **Select a recurring task.** Choose a narrow problem that occurs often, has a clear buyer, creates material pain and can be completed within a defined scope.
2. **Reconstruct professional judgment.** Identify what experts examine first, what triggers concern, what they accept or reject, what assumptions they make and when the ordinary rule does not apply.
3. **Structure the experience.** Convert tacit know-how into checklists, decision rules, examples, risk categories, fallback positions, exception patterns and escalation conditions.
4. **Design the workflow.** Map intake, validation, retrieval, analysis, drafting, review, delivery, audit trail and follow-up. Assign each step to AI, a human or a deterministic software component.
5. **Set quality and stop rules.** Define evaluation cases, acceptance criteria, failure modes, review sampling and situations in which automated processing must stop.
6. **Sell a defined result.** State the required inputs, deliverables, turnaround, price, assumptions, exclusions, human review and responsibility arrangements.
7. **Learn from use.** Record corrections, complaints, exceptions and hand-offs. Update the workflow and tests only where the data may lawfully and contractually be used.

The most valuable know-how often lies in exceptions rather than in ordinary rules. Two experienced professionals may agree on the standard case but differ on the edge cases. Those differences must be resolved, represented as alternatives or escalated; they must not be hidden inside a prompt.

## 3.3 A product must define its boundary

A productised legal service should tell the customer:

- what the customer must provide;
- what the system and the professional will do;
- what the customer will receive;
- how long delivery is expected to take;
- how the service is priced;
- what is excluded;
- which situations require professional review or a separate engagement;
- who the contracting service provider is and how responsibility is allocated.

A narrow promise that can be delivered reliably is more valuable than a broad promise that requires exceptions for almost every matter.

## 3.4 An illustrative workflow: recurring contract operations for an SME

The following is a hypothetical scenario, not a report of an existing customer or product.

A small business regularly receives supplier and customer contracts. It needs to identify non-standard payment terms, liability caps, automatic renewal, data obligations, confidentiality requirements and termination rights. A LegalOPC-enabled service could collect the contract and transaction context, extract relevant provisions, compare them with an approved playbook, prepare a risk summary with quotations from the source clauses, and route specified issues to a qualified professional. The customer receives a standardised report and a record of the issues requiring action.

The product should not claim that every contract can be safely approved automatically. A matter involving unusual transaction structures, material data risks, regulated activities, a dispute or an issue outside the defined playbook should stop or escalate. The boundary is part of the product, not a disclaimer added at the end.

## 3.5 When is a task suitable for productisation?

A candidate task should be assessed against at least these factors:

- **Frequency:** Does the need recur often enough to sustain a product?
- **Similarity:** Are inputs and process sufficiently consistent across matters?
- **Customer pain:** Is the problem urgent or costly enough for a buyer to pay?
- **Verifiability:** Can quality be checked against source documents, rules or measurable criteria?
- **Risk manageability:** Can foreseeable high-risk cases be identified and escalated?
- **Rights and data:** Can the relevant know-how and materials be lawfully used?
- **Economics:** Can the price cover AI, professional review, security, support, acquisition and liability costs?

Not every legal service should become software. High-stakes, novel, contentious or deeply fact-specific matters may remain human-led professional services, with AI used only as an assistive tool.

# 4. The LegalOPC Standard: Human and Task Capability Framework

The LegalOPC standard includes capability requirements for the people who design, operate, supervise and deliver services. The existing draft defines eight modules (M1–M8) and three levels (L0–L2) for the **LegalOPC Professional pathway**. This is one component of the standard, not the definition of LegalOPC as a whole. Task-specific participants do not automatically follow the same curriculum; their competence must be defined and assessed for the particular task. Business and system conformance must be assessed separately from individual capability.

## 4.1 Eight capability modules

| Module | Capability | Focus |
|---|---|---|
| **M1** | Legal foundations and responsibility boundaries | Understand the legal context, the limits of one’s role, professional obligations and when work must be escalated |
| **M2** | Prompt engineering and hallucination control | Give structured instructions, test outputs, identify unsupported claims and use verification methods |
| **M3** | Legal information and data processing | Collect, classify, structure, compare and trace legal information and matter data appropriately |
| **M4** | AI-assisted matter management | Use AI to organise matters, tasks, timelines, information and routine workflows |
| **M5** | AI-assisted document processing | Analyse, draft, compare, review and assemble documents with appropriate source checking and human review |
| **M6** | Case-file digitisation and knowledge training | Convert authorised materials into structured, searchable and reviewable knowledge assets |
| **M7** | Legal workflow and SOP design | Design reusable legal processes, controls, quality checks, escalation paths and operating procedures |
| **M8** | Human–AI collaboration mindset | Maintain professional skepticism, judgment, client focus and responsibility throughout the workflow |

M8 is cross-cutting and operates as a veto condition. A person who cannot maintain appropriate human oversight, recognise limitations or respect responsibility boundaries should not pass a level merely by demonstrating tool proficiency.

## 4.2 Three levels for the Professional pathway

| Level | Modules | Expected capability |
|---|---|---|
| **L0 — Entry** | M1 + M2 + M3 | Can use AI safely for foundational legal work, structure information and recognise basic limits and escalation points |
| **L1 — Proficient** | L0 + M4 + M5 | Can independently deliver defined matter-management and document workflows within the person’s authorised scope and supervision arrangements |
| **L2 — Expert** | L1 + M6 + M7 | Can engineer legal knowledge into reusable assets and design repeatable AI-enabled legal workflows and controls |

The levels are capability references and a proposed assessment framework. They are not government qualifications, professional admission credentials or reciprocal recognition of overseas qualifications. Passing L0–L2 does not confer the right to practise as a lawyer or independently accept regulated legal work.

## 4.3 Professional pathways: employed and independent

The existing draft distinguishes two professional pathways. The distinction is useful, but the prerequisites and permitted work must be interpreted under the applicable jurisdiction’s law and professional rules.

**Employed pathway.** A LegalOPC Professional may work in a law firm, company legal department or other institution. The organisation may set educational, experience and competency requirements. The professional’s work is governed by the employment relationship, internal authorisations, professional obligations (where applicable) and the institution’s risk controls. Employment does not remove individual professional duties.

**Independent pathway.** A LegalOPC Professional may seek to operate an independent delivery unit or a small service business. The person must first determine which services can lawfully be offered, through which entity, under what professional status, and with what insurance, supervision and engagement arrangements. The independent pathway is not a blanket permission for non-lawyers to provide legal advice or for lawyers to bypass law-firm, client-account, publicity or professional conduct requirements.

The two pathways may share a capability framework, but they do not share identical legal permissions. A capability level cannot determine the lawful scope of practice.

## 4.4 Task Competency is a separate route

Task Competency is not a diluted version of the Professional pathway. It is a separate way to describe competence in a specific production task. For example, a person may be trained to classify contract clauses, verify source references, prepare a document index or operate a controlled workflow. The assessment should define the task, evidence standard, access permissions, supervision, error consequences and escalation rules.

Whether the task can be performed without a legal professional, whether the output may be delivered to a customer, and who may communicate a legal conclusion must be assessed separately. A task assessment does not confer LegalOPC Professional status, lawyer admission or authority to provide regulated legal services.

# 5. The Market: Who Supplies and Who Buys?

The Legal-sector Service-as-Software OPC ecosystem has a supply side and a demand side. Confusing them leads to poor product design and poor market measurement.

## 5.1 The supply side: people and institutions that can implement LegalOPC

Potential participants include:

- law graduates and early-career legal professionals developing AI-enabled capabilities;
- practising lawyers who want to redesign their workflows and delivery model;
- in-house counsel and legal operations specialists who want to increase institutional capacity;
- law firms and legal teams that deploy small human-led AI production units;
- task specialists who contribute defined production capabilities under appropriate supervision and authorisation.

The OPC entrepreneur is part of the supply side. They are not automatically the paying customer of the legal service.

## 5.2 The demand side: SMEs as a core paying market

SMEs are an important potential paying market because they face recurring legal and compliance work but may not have a full-time legal department. Typical needs include:

- reviewing and managing routine commercial contracts;
- employment documents and recurring HR processes;
- intellectual property ownership, licensing and confidentiality;
- data protection and privacy operations;
- advertising, marketing and consumer-facing claims;
- procurement, supplier management and corporate records.

A service offered by a Legal-sector Service-as-Software OPC should not presume that all SMEs have the same needs or budgets. It should identify a defined sector, buyer, triggering event, purchasing process and willingness to pay. Interviews, pilots, transaction data and repeat purchases are stronger evidence than policy announcements or broad market-size estimates.

## 5.3 The institutional market: firms and in-house legal teams

The first market for LegalOPC-standard capabilities may be existing institutions. Law firms and in-house teams can use LegalOPC principles to redesign how work is assigned, supervised and measured. The initial product may be an internal workflow rather than a separately sold service.

For these institutions, value may come from increased throughput, faster turnaround, consistency, more visible quality controls and better allocation of professional attention. The institution remains responsible for deciding which systems can access its information and which work may be automated.

## 5.4 Two customer-facing service forms

The existing LegalOPC framework uses two useful market expressions:

- **AI Legal Department:** the customer-facing experience of a virtual or cloud-based legal operating unit that performs defined recurring tasks for the business.
- **AI Legal Partner:** a continuing service relationship in which a human legal professional uses AI to support ongoing legal work for an enterprise.

Neither expression means that AI is itself a lawyer, partner or legal service provider. The person and contracting organisation remain visible, and the scope of service and responsibility must be clear.

# 6. The Service-as-Software Business Model

## 6.1 Sell a defined result, not access to a prompt

A customer should not have to design its own prompts, select tools or understand the internal AI architecture. The provider should package the workflow as a service with an agreed scope and deliverable. Examples may include a specified contract review, a recurring document-control service, an employment-document workflow or a periodic compliance check—always subject to the applicable professional and regulatory boundary.

The offer should describe:

1. the target customer and triggering problem;
2. the exact task and assumptions;
3. required inputs and customer responsibilities;
4. deliverables and acceptance criteria;
5. service levels and turnaround;
6. price and billing basis;
7. exclusions and escalation conditions;
8. human review and professional engagement arrangements;
9. data handling, retention and confidentiality;
10. complaint, correction and remediation routes.

## 6.2 Pricing approaches

Potential approaches include per-task pricing, fixed-fee packages, subscriptions for a defined volume or service window, and enterprise arrangements with agreed usage and service levels. These are options to test, not universal recommendations. Pricing must reflect actual professional review, support, security, insurance, customer acquisition and remediation costs. Applicable professional conduct and fee rules must be checked before adoption.

## 6.3 Unit economics and operating metrics

A service-as-software business should measure more than the number of AI calls or documents produced. Useful metrics include:

- qualified demand and conversion to paid use;
- task completion rate within the defined scope;
- repeat use and retention;
- time from intake to delivery;
- human review time and escalation rate;
- error frequency, severity and correction time;
- customer satisfaction and complaint rate;
- gross margin and contribution margin per task;
- customer acquisition cost and payback period;
- the share of work that can be delivered reliably without increasing human hours at the same rate.

A high automation rate is not automatically a good result. If it is achieved by failing to escalate risky cases, the product is unsafe. The objective is reliable completion of suitable tasks, with correct escalation of unsuitable ones.

## 6.4 Feedback must have a lawful basis

Every correction or exception may be valuable for product improvement, but customer data is not automatically training data. Feedback should only be reused where there is an appropriate legal basis, clear contractual permission where required, purpose limitation, data minimisation, confidentiality controls, access restrictions, retention rules and professional validation. De-identification does not always eliminate re-identification risk.

# 7. Implementation and Operating Arrangements

The LegalOPC standard may be implemented in different organisational settings. The following patterns distinguish adoption by an existing institution from a business established or operated as a Legal-sector Service-as-Software OPC. They are not separate LegalOPC professions or statutory legal statuses.

## 7.1 Institutional implementation by an existing entity (not necessarily an OPC)

A law firm, company, legal service provider or other existing entity may adopt LegalOPC requirements and package a recurring legal-related service into a defined, AI-enabled workflow. The service may operate as an internal business line or as a customer-facing offering. The existing entity remains responsible for its contracting, governance, professional obligations and risk arrangements. **Adopting the LegalOPC standard does not, by itself, make the institution an OPC.**

This pattern can be appropriate where the organisation already has customers, professional supervision, data controls and a contracting structure. It may also provide a controlled environment in which to test service scope, quality and repeatability before creating a separate product company.

## 7.2 Independent professional-led Service-as-Software OPC

A legal professional or other qualified experience provider may establish or operate a small AI-driven business around a recurring service need. The founder may contribute the professional experience, define the service, supervise the AI-enabled workflow and build customer relationships. The business must identify the contracting provider, the person authorised to perform or approve regulated work, the review arrangements and the legal entity responsible for the engagement.

The founder's professional status does not automatically authorise every service the business may wish to sell. Nor does company registration allow a business to bypass law-firm, client-account, publicity, supervision or professional-conduct requirements. The actual activities and jurisdictions must be assessed before launch.

## 7.3 Product-led Service-as-Software OPC

A technology entrepreneur, experience contributor or mixed team may build a product-led business around a narrow legal-related workflow. The company may own or license software, workflow assets and product interfaces while engaging qualified legal professionals or authorised firms for regulated work where required.

The product must clearly define what it does, what it does not do, what inputs it requires, what outputs it produces, when human review is mandatory, and who contracts with the customer. A software company cannot acquire professional authorisation simply by describing itself as an OPC or by claiming alignment with LegalOPC.

## 7.4 The legal form follows the operating reality

A product may begin as a service within an existing entity. A separate company should be considered only where product maturity, customer contracts, revenue, liability, governance, financing or operational needs justify it. The legal form should follow the operating reality; it should not be assumed at the concept stage.

The same individual may be an experience contributor, a professional service provider and a founder or operator of a Service-as-Software OPC. These roles should nevertheless be documented separately where they create different ownership rights, customer obligations, professional duties or liability.

# 8. Maturity Stages of Service-as-Software Adoption

The stages below describe how a legal-sector service may evolve from basic AI assistance towards a repeatable, AI-native operating model. They are not occupational levels, LegalOPC membership categories or certification results.

| Stage | Operating model | Typical characteristics | Evidence of progress |
|---|---|---|---|
| **Stage 1 — Assistance** | AI as a productivity tool | Individuals use AI for search, drafting, summarisation and comparison while the existing process remains largely unchanged | Measurable improvement in selected tasks without loss of quality or confidentiality |
| **Stage 2 — Collaboration** | Human and AI have defined roles | The person directs judgment; AI performs repeatable execution; workflows, review rules and audit trails become stable | Reliable task performance, clear escalation and quality control across multiple matters |
| **Stage 3 — Productised delivery** | A business or institution operates an AI-enabled service | A defined service is packaged; recurring workflows are standardised; customers can purchase repeatable outcomes | Paid repeat use, sustainable unit economics, bounded liability and a delivery model not linearly dependent on professional hours |

The stages are an analytical framework, not a maturity certification. A high-risk service may appropriately remain at Stage 1 or Stage 2. Productisation should occur only where the task, buyer, legal boundary and quality controls justify it. Any future LegalOPC assessment of maturity must state the scope and evidence and must not be confused with legal authorisation or professional admission.

# 9. LegalOPC Standard Governance, Professional Responsibility and Trust

## 9.1 Human accountability by design

Every service or workflow claiming alignment with the LegalOPC standard should identify:

- the human owner of the task;
- the contracting service provider and relevant legal entity;
- the professional reviewer or decision-maker, where required;
- the AI systems and tools used;
- the information and systems the AI may access;
- the evidence supporting material outputs;
- the conditions for escalation or stopping;
- the approval and delivery record.

Agents may collect, organise, analyse and recommend. They do not independently approve legal opinions, sign engagements, make professional commitments or assume statutory duties.

## 9.2 Risk-based automation and stop rules

A useful operating model has four levels:

| Level | Operating treatment | Example control |
|---|---|---|
| **Low risk** | AI may complete a defined task automatically within strict boundaries | Source validation, rule checks and audit log |
| **Moderate risk** | AI performs the first pass; a human reviews by rule or sample | Mandatory review triggers and quality sampling |
| **High risk** | AI supports analysis; a qualified professional makes the decision and approves delivery | Full professional review and documented sign-off |
| **Out of scope / stop** | Automated processing stops and the matter is referred or declined | Clear stop condition, customer notice and referral path |

Risk is determined by the task, facts, consequences of error, reversibility, data sensitivity and applicable law—not merely by the model’s confidence score.

## 9.3 Traceability and factual discipline

Important legal outputs should show the underlying contract clause, factual assumption, legal source or other basis. The system should distinguish verified law, user-provided facts, professional judgment, customer preference and AI-generated suggestion. It should identify uncertainty and avoid inventing statutes, cases, quotations or citations. Laws and cases must be checked for jurisdiction, version, commencement and continuing validity.

## 9.4 Client confidentiality and data protection

Legal work often involves privileged or confidential material, personal data, trade secrets and commercially sensitive information. Before any data is sent to an AI provider or third-party tool, the service provider should assess the legal basis, client authority, contractual restrictions, data location, access controls, retention, security, subprocessors and incident response.

For Hong Kong operations, the Personal Data (Privacy) Ordinance (Cap. 486) and its six Data Protection Principles are central to the handling of personal data. The Privacy Commissioner for Personal Data has published guidance on the ethical development and use of AI, and in August 2026 issued supplementary guidance on protecting personal data privacy in the use of agentic AI. The latter recommends, among other matters, data minimisation, transparency about AI use, accuracy controls, retention limits, purpose limitation, security safeguards, minimum necessary permissions, logging, ongoing risk assessment and human involvement for significant decisions.[5][6] The Hong Kong Digital Policy Office’s *Generative Artificial Intelligence Technical and Application Guideline* also provides practical guidance for developers, service providers and users.[7]

For Mainland China operations, relevant requirements may include the Personal Information Protection Law, the Data Security Law, the Cybersecurity Law and rules governing generative AI and data processing, depending on the service and data flows. Cross-border data transfers and remote access require separate assessment. A Hong Kong publication or hosting arrangement does not by itself resolve Mainland China data compliance.

## 9.5 Professional regulation is jurisdiction-specific

The phrase “LegalOPC” does not override the rules of the legal profession.

In Hong Kong, the legal profession has two branches—solicitors and barristers—with different modes of practice and professional requirements. The Law Society of Hong Kong performs professional functions in relation to solicitors; the Hong Kong Bar Association governs professional conduct of barristers. The Department of Justice describes their respective roles, including admission, practising certificates, conduct and discipline.[7] LegalOPC should therefore be developed in a way that is compatible with the rules applicable to the professional and service concerned; it should not imply that an AI-enabled individual or ordinary technology company can carry out reserved professional work without authorisation.

In the Chinese Mainland, the Law of the People’s Republic of China on Lawyers provides that a person who has not obtained a lawyer’s practice certificate must not provide legal services in the name of a lawyer and, unless otherwise provided by law, must not act as an agent ad litem or defender. The law also sets requirements concerning law firms’ acceptance of engagements and fee collection.[8] The scope of any service offered by a LegalOPC must be assessed against the actual activity, contracting party, professional status and applicable rules. Company registration or an AI label does not create an exemption.

This paper does not attempt to resolve every boundary across all jurisdictions. Each implementation must obtain jurisdiction-specific advice before offering legal services, handling regulated matters or making claims about professional status.

## 9.6 Open consensus governance and standard maintenance

Professional regulators and statutory authorities retain their legal functions. The LegalOPC standard must not claim to replace the Law Society, Bar Association, Mainland lawyers associations, judicial administration authorities or data protection regulators.

The LegalOPC Open Coordination Layer, represented by the White Paper Drafting Group, should maintain a transparent process for:

- public proposals for definitions, requirements and guidance;
- consultation with legal professionals, service operators, SMEs, technology providers, educators and other affected groups;
- publication of draft versions, comment periods and reasoned change records;
- disclosure and management of commercial, professional and assessment conflicts of interest;
- maintenance of test cases, evaluation methods and implementation examples;
- correction, appeal and revision procedures for any future conformance assessment;
- versioning, transition periods and withdrawal of obsolete requirements.

A consensus standard should distinguish normative requirements from explanatory guidance, examples and optional practices. Each requirement should be traceable to a defined risk or operational objective and should state what evidence could demonstrate implementation.

Any future benchmark, maturity label or conformance statement should identify the service and scope assessed, the version of the standard, assessment method, assessor, evidence, date and limitations. It must not be marketed as a government licence, professional admission, regulatory approval, guarantee of legal correctness or permission to perform reserved legal work. A commercial provider may contribute to the standard but must not have unilateral control over public definitions or assessment outcomes. The initial v0.3.1 proposal does not establish an accreditation body or mandatory certification scheme.

# 10. What the LegalOPC Standard Means for Each Stakeholder

## 10.1 Legal professionals

Legal professionals can use the LegalOPC standard as a reference when identifying one recurring task, mapping the judgment involved, testing AI assistance on authorised or synthetic materials, defining review rules and measuring quality. The aim is not to automate everything. It is to move professional attention from repetitive execution towards judgment, exception handling and client value.

## 10.2 Law firms and in-house teams

Institutions can use the LegalOPC standard to select one workflow with a clear owner and risk profile, document the current process, define approved tools and data access, establish review standards and measure results. Capability development should be based on demonstrated performance rather than vague claims that a person is “AI fluent”.

## 10.3 SMEs

SMEs should purchase defined services with clear scope and accountable providers. They should ask what the product does, what it excludes, whether a qualified professional reviews high-risk issues, how their data is used, where it is stored, how long it is retained and how mistakes are corrected. The cheapest automated output may not be the lowest-cost choice if it creates unmanaged legal risk.

## 10.4 Law schools and professional education

Education providers can connect legal foundations with data literacy, AI workflow design, verification, professional responsibility and client communication. Training should distinguish professional legal competence from task-specific operational competence. Assessment should use realistic scenarios, including failed outputs and exceptions, rather than only prompt-writing exercises.

## 10.5 OPC communities, policymakers and industry platforms

OPC communities can help small service businesses find pilot customers, approved tools, mentors and professional support. Policymakers can reduce friction in business formation and support application scenarios while retaining sector-specific safeguards. Public procurement or first-order initiatives should specify responsible providers, service boundaries, data requirements and acceptance criteria.

## 10.6 Technology providers and researchers

Technology providers should support source traceability, permissions, logging, data segregation, version control, evaluation and human escalation. Researchers can develop independent benchmarks and publish failure analysis. Both should work with legal professionals rather than treating legal work as generic text generation.

# 11. Illustrative Use Cases for LegalOPC-Standardised Services

The following examples are hypothetical scenarios designed to show how the framework may be applied. They are not claims of existing deployments or verified commercial results.

## 11.1 SME employment-document operations

A small enterprise regularly prepares and updates employment documents. A service provider implementing the LegalOPC standard could collect role, location, employment type and approved policy inputs; select an appropriate document template; check required fields; identify deviations from the organisation’s approved terms; prepare a draft; and maintain a change record. A qualified professional reviews legal questions, unusual termination scenarios, disputes and matters outside the standard workflow. The service is sold as a defined document-management and review package, not as a promise to resolve every employment issue automatically.

## 11.2 Software procurement contract review

A technology SME purchases cloud software and needs to understand data-processing, security, liability, payment, service-level and termination provisions. The workflow implemented by a provider applying the LegalOPC standard collects the contract and transaction context, extracts key clauses, compares them with an approved playbook, prepares a risk report with clause references and routes material deviations to a qualified professional. A report that merely lists risk labels without source evidence is insufficient. The product should identify when the transaction involves regulated data, unusual risk allocation or a dispute and stop or escalate accordingly.

## 11.3 A legal professional’s transition to AI-native delivery

A lawyer who repeatedly handles a narrow class of commercial agreements documents the review method, creates authorised and synthetic evaluation examples, defines risk categories and builds a workflow with an engineering partner. The lawyer tests the system against prior decisions where use is permitted, measures omissions and false positives, sets a human-review threshold and pilots the service with a small number of paying customers. The lawyer’s value shifts from personally repeating every first-pass check to improving the playbook, handling exceptions and maintaining professional accountability.

# 12. An Open Consensus Process for the LegalOPC Standard

LegalOPC is intended to be a shared industry standard and public-good framework for Legal-sector Service-as-Software OPCs, not a closed product ecosystem. Its legitimacy depends on an open process in which definitions and requirements are developed, challenged, tested and revised with input from the people and organisations affected by them.

The LegalOPC Open Coordination Layer, represented by the White Paper Drafting Group, should provide the process infrastructure for that work. LegalVC may initiate, edit, host, fund or contribute to the process, but those activities do not confer ownership of the standard or exclusive authority over its content.

A practical standard-development agenda may include:

1. **Scope and terminology:** define the Legal-sector Service-as-Software OPC, LegalOPC Delivery Unit, professional capability, task competence, business conformance and legal authorisation without conflating them.
2. **Experience engineering requirements:** specify provenance, context, rights, evidence, decision rules, exceptions, validation and version management for professional experience assets.
3. **AI-native production requirements:** define workflow boundaries, agent roles, permissions, tool controls, observability, testing, failure handling and escalation.
4. **Human–agent delivery requirements:** specify role allocation, human review, professional decision points, accountability mapping and records for each service.
5. **Capability framework:** refine M1–M8 and L0–L2 for the Professional pathway and develop task-specific competence references without implying professional admission.
6. **Service operations:** define service scope, inputs, outputs, acceptance criteria, service levels, customer communication, complaints, correction and continuous improvement.
7. **Evaluation and evidence:** develop independent test cases, implementation profiles, audit evidence and transparent conformance methods.
8. **Case studies and policy learning:** publish verified or clearly labelled hypothetical examples and document how different jurisdictions support or constrain implementation.

The standard should be developed in stages. Early versions may provide definitions, principles and reference requirements. More mature versions may add test methods, implementation profiles and voluntary conformance assessment. Any assessment scheme must be separately approved through open governance, disclose its method and limitations, and remain independent of commercial control.

The open process should welcome law firms, in-house teams, SMEs, universities, technology providers, OPC operators, professional associations and independent contributors. Product vendors may participate, but no vendor, investor, sponsor or individual should have unilateral control over public definitions or assessment outcomes. Contributors should disclose material interests and respect confidentiality, intellectual property, professional duties and applicable law.

The current LegalOPC white paper repository states that its content is licensed under Creative Commons Attribution 4.0 (CC BY 4.0). Contributions and any reuse should follow the repository’s current licence and contribution rules. The final publication should confirm the licence and attribution notice before release.

# Conclusion — From Legal Work to a Shared Standard for Repeatable Legal Capability

The next generation of legal services will not be defined by whether a lawyer has access to an AI chatbot. It will be defined by whether legal-sector professional capability can be engineered into a reliable production system: one that understands the task, uses experience lawfully, applies the right knowledge, shows its evidence, recognises exceptions, protects client information and places responsibility with the appropriate human and legal entity.

A Legal-sector Service-as-Software OPC provides a business and operating context in which defined legal-related capabilities can be packaged and sold repeatedly. **LegalOPC provides the open consensus standard for how those capabilities are engineered, produced, delivered, evaluated and governed.** It is not the business itself, an occupational licence, a law firm or a proprietary product.

The standard connects professional experience engineering, AI-native production, the LegalOPC Delivery Unit, human and task capability, service operations and accountability. It can be adopted by independent OPC businesses, law firms, in-house legal teams and technology providers without making them all the same type of organisation. It does not abolish professional regulation or turn AI into a responsible legal actor.

Shanghai’s policy recognition of Service-as-Software OPCs, including legal services, is a timely signal that this direction deserves practical experimentation.[1], [2] Hong Kong provides a relevant publication and professional-services context, but each jurisdiction’s professional, data and business rules remain distinct. The value of the LegalOPC standard will depend on whether it is developed through genuine industry consensus and helps service providers deliver measurable customer value with reliable quality, clear boundaries and accountable human judgment.

The proposition is:

> **Make professional experience reusable. Make AI-native production verifiable. Make legal services repeatable. Keep responsibility clear.**

That is the opportunity the LegalOPC open consensus process invites the legal profession and the wider community to examine, test and build together.

# References and Further Reading

**[1]** General Office of the Shanghai Municipal People’s Government, *Notice on Issuing the Implementation Opinions on Accelerating the Development of an AI-Driven Innovation and Entrepreneurship Ecosystem* (Hu Fu Ban [2026] No. 26), issued 21 December 2026 and published 23 December 2026. Section IV(12) addresses Service-as-Software OPCs and expressly includes law among the vertical fields. Chinese official text: https://www.shanghai.gov.cn/nw12344/20261223/57b7e1f7214842e1b39cb06ede790937.html

**[2]** Shanghai Municipal People’s Government, *Interpretation of the Implementation Opinions on Accelerating the Development of an AI-Driven Innovation and Entrepreneurship Ecosystem*, published 23 December 2026. Includes the policy rationale, three OPC forms, token support and implementation measures. Chinese official text: https://www.shanghai.gov.cn/wzjd/20261223/341d97cee5394d2fa93bb7235572850a.html

**[3]** Department of Justice, Hong Kong SAR Government, *Our Legal System — Other Useful Information: Legal Profession*. Overview of the solicitor and barrister branches and their respective professional bodies and functions. https://www.doj.gov.hk/en/our_legal_system/other_useful_info.html

**[4]** Department of Justice, Hong Kong SAR Government, Legislative Council Panel on Administration of Justice and Legal Services, *Promoting the Development of the Legal Profession in Hong Kong*, 10 February 2025 and related papers. Includes admission and practice requirements for solicitors and barristers. https://www.doj.gov.hk/en/legco/pdf/ajls20250210e1.pdf

**[5]** Office of the Privacy Commissioner for Personal Data, Hong Kong, *Guidance on the Ethical Development and Use of Artificial Intelligence* (2021). https://www.pcpd.org.hk/english/resources_centre/publications/files/Guidance_on_Ethical_Development_and_Use_of_AI.pdf

**[6]** Office of the Privacy Commissioner for Personal Data, Hong Kong, *Artificial Intelligence: Model Personal Data Protection Framework — Protecting Personal Data Privacy in the Use of Agentic AI* (August 2026). The guidance supplements the PCPD’s AI data-protection framework and discusses minimisation, transparency, accuracy, retention, purpose limitation, security, human oversight and governance. Official PDF: https://www.pcpd.org.hk/english/resources_centre/publications/files/pcpd_use_of_agentic_ai.pdf

**[7]** Digital Policy Office, Hong Kong SAR Government, *Hong Kong Generative Artificial Intelligence Technical and Application Guideline*, Version 1.1 (December 2025). https://www.digitalpolicy.gov.hk/en/our_work/data_governance/policies_standards/ethical_ai_framework/doc/HK_Generative_AI_Technical_and_Application_Guideline_en.pdf

**[8]** Department of Justice, Hong Kong SAR Government, *Our Legal System — Other Useful Information: Legal Profession*. See also the Legal Practitioners Ordinance (Cap. 159) and applicable subsidiary legislation and professional rules. https://www.doj.gov.hk/en/our_legal_system/other_useful_info.html

**[9]** *Law of the People’s Republic of China on Lawyers*, including Articles 13, 25 and 28. English text: https://english.court.gov.cn/2015-08/17/c_761521_3.htm and https://english.court.gov.cn/2015-08/17/c_1170134_4.htm

**[10]** LegalOPC White Paper repository, `legalvc/legalopc-whitepaper`: README, `docs/white-paper.html` v0.2.3, `governance/writing-guide.md`, `governance/charter.md` and `CONTRIBUTING.md`. https://github.com/legalvc/legalopc-whitepaper

**[11]** LegalOPC White Paper v0.3.0 proposal, *Legal Service-as-Software: The Next Generation of Legal Production, Professional Capability and Delivery*, English discussion draft for Hong Kong publication, 23 December 2026. https://github.com/legalvc/legalopc-whitepaper/blob/draft/white-paper-v0.3.0-en/drafts/v0.3.0/white-paper-en.md

---

## Important Notice

This paper is an industry discussion document. It is not legal, tax, regulatory, investment or professional advice. It does not establish a new legal profession, grant a licence or qualification, authorise any person or entity to provide legal services, or replace applicable laws, professional rules or regulatory requirements. Any organisation adopting LegalOPC principles must assess its actual activities, service scope, contracting entity, professional status, data flows and operating jurisdictions before launch. All figures, policy benefits and regulatory positions should be verified against current official sources and implementation rules before publication or reliance.

**Drafting status:** V0.3.1 proposal — English draft for consultation. This version reframes LegalOPC as an open consensus standard for Legal-sector Service-as-Software OPCs. It is not an adopted standard, accreditation scheme or legal authorisation. Formal adoption requires review and approval through the LegalOPC Open Coordination Layer and the White Paper Drafting Group.