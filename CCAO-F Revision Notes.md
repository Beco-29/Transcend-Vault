
Built on Exam Guide v1.1 (effective 7 Dec 2026). All 6 domains and 21 objectives, in the guide's order.

**Source tags:** **[G]** exam guide · **[N]** your notes · **[D]** official Anthropic docs · **[I]** inference: not stated in any source, so treat with care

**If time is short, read in this order:** Section 1 → Section 9 (fixes to your notes) → Domains 2, 4, 6 (55% of the exam) → Domains 1, 3, 5 → Section 10 (final recall)

---

## 1. How the exam thinks

**Format [G]:** 70 items (60 scored, 10 unscored and not identified) · 120 min (about 1 min 40 s each) · scenario-based multiple choice · each item says how many responses to select · pass = 720 on a 100–1,000 scale · pass/fail is on the total score, not per domain.

**Tests judgment, not recall.** No pricing, context-window sizes or rate limits. [G]

| Domain | Weight |
|---|---|
| 1 Task Definition and Prompting | 15% |
| **2 Output Evaluation and Quality Control** | **20%** |
| 3 Capability, Model, and Context Selection | 15% |
| **4 Workflow Design and Integration** | **18%** |
| 5 Configuration and Knowledge Management | 15% |
| **6 Responsible Use, Data Protection, and Governance** | **17%** |

### Rules taken from the guide's own answer rationales [G]

1. **A citation being present does not make it accurate.** Check it against the source.
2. **Asking Claude to confirm its own output is not independent confirmation.**
3. **Don't over-correct.** Deleting every number throws away value without separating supported from unsupported.
4. **A layer that hasn't changed can't explain a change in output.** Look for what did change.
5. **Model and effort affect reasoning quality, not grounding.** They don't fix stale or wrongly scoped knowledge.
6. **Protect data before upload.** Anonymizing afterwards means it was already shared.
7. **Incognito controls retention and memory. Project sharing controls who sees results. Neither changes what is disclosed.**
8. **You stay accountable**, above all for external deliverables.

---

## 2. The 4Ds (they underpin every domain) [G][D]

| D | Meaning | Three parts |
|---|---|---|
| **Delegation** | Deciding what humans do, what AI does, and how to split it | **Problem** Awareness (goal and nature of the work) · **Platform** Awareness (what the AI can and can't do) · **Task** Delegation (dividing the work) |
| **Description** | Communicating effectively with AI | **Product** (output, format, audience, style) · **Process** (how to approach it) · **Performance** (how it behaves: concise/detailed, challenging/supportive) |
| **Discernment** | Critically evaluating AI | **Product** (quality of the output) · **Process** (how it got there: logic errors, lapses) · **Performance** (how it behaved with you) |
| **Diligence** | Using AI responsibly | **Creation** (which AI you use and how) · **Transparency** (honest about AI's role) · **Deployment** (verify and vouch for what you share) |

- **Description and Discernment form a loop:** describe → evaluate → refine. [D]
- **Discernment vs Diligence:** Discernment asks "is this good?" Diligence asks "am I using and sharing this responsibly?" [D]
- **Three modes [D]:** **Automation** (AI executes specific instructions) · **Augmentation** (you and AI work as thinking partners) · **Agency** (you configure AI to work independently).
- The goal is not to automate everything. It is the best human-AI partnership for the task. [D]

---

## 3. Domain 1: Task Definition and Prompting (15%)

### 1.1 Prompt Construction

**Five components [N]**

| Component | What to give |
|---|---|
| Role | Who Claude should act as |
| Context | Audience, situation, source material, **what Claude does not know by default** [G] |
| Task | One clear primary verb, unambiguous |
| Constraints | What to include, avoid, keep; tone; length |
| Output format | Chat text, table, file type, structure |

- Not every prompt needs all five. The skill is knowing which it needs. [N]
- **Think "brilliant new employee with no context on your norms".** Test: would a colleague with minimal context be confused by the prompt? Then Claude will be too. [D]
- **Explain why**, not just the rule. Claude generalizes from the reason. [D]
- **Examples** are one of the most reliable ways to steer format, tone and structure. Make them relevant and diverse. [D]
- **Long documents:** put them at the top and your question at the end. [D]
- **Six techniques [D]:** give context · show examples · specify constraints · break into steps · ask it to think first · define role or tone.

> **Nuance:** A generic answer usually signals missing context or audience, not a weak model. [I, from G 1.3 + D]

### 1.2 Task Decomposition and Sequencing

- **When:** the deliverable is too large or multifaceted for one request. [G]
- **How:** discrete, ordered steps, which also makes the work auditable. [N]
- **Tools:** staged prompts, follow-ups, Project workflows, **validation checkpoints between steps**. [G]
- **Your vendor example [N]:** evaluation criteria → confirm scoring → framework → evaluate and score → output.
- **Why checkpoints matter:** splitting is most useful when you need to inspect intermediate output. [D] An early error otherwise flows into every later step. [I]
- **Self-correction chain [D]:** draft → review against criteria → refine.
- Work unrelated to the current thread belongs in a new conversation. [N]

**Strategy by task type [N]**

| Type | Approach |
|---|---|
| Analysis | Tight constraints and criteria; low creativity, high specification |
| Research | Clear scope and source discipline |
| Drafting | Audience and format; medium creativity |
| Brainstorming | Goal and boundary only; loosen constraints |

> **Trap:** Using tight analysis-style constraints for brainstorming, or loose brainstorming prompts for analysis, is a "wrong strategy for the task type". [G + N]

### 1.3 Prompt Diagnosis and Iteration

**Attribute the failure to a specification gap [G]**

| Symptom [I] | Likely gap [G] | Fix |
|---|---|---|
| Generic, could be for anyone | Missing context | Add audience, situation, sources |
| Answered a different question | Ambiguous instruction | One clear verb; define terms |
| Too long, wrong tone, off-limits content | Absent constraint | State limits and format |
| Rigid ideas, or loose analysis | Wrong strategy for task type | Change the approach |

**Diagnostic order [N]:** 5 components → context overload or long conversation → feature/model → freshness of instructions, knowledge, Skill → is the ask appropriate at all?

**Iterate, restart, or change approach?**

| Choose | When |
|---|---|
| **Iterate** | Output is close and you can name the gap [N] |
| **Restart** | Session has drifted beyond recovery or is overloaded → summarize, then start fresh [N] |
| **Change approach** | Wrong strategy, capability or task type [G] |
| **Human takes over** | More prompting gives diminishing returns [N] |

> **Nuance:** If the same gap keeps coming back, fix it permanently in Project instructions or the Skill, not in each prompt. [N]

---

## 4. Domain 2: Output Evaluation and Quality Control (20%, the largest)

### 2.1 Output Evaluation and Fitness for Purpose

- **Judge against three references [G][N]:** requirements · source material · professional standards.
- **Look at [G]:** accuracy · completeness · relevance · fitness for purpose.

| Classification [G] | Meaning [N] |
|---|---|
| **Ready to use** | Meets all three references |
| **Requires revision** | A gap that iterative prompting can close |
| **Requires human correction** | High stakes or ambiguity that a person must resolve |

> **Nuance:** Fluency is not accuracy. [N] An output can be fully accurate and still fail because it is wrong for its audience or incomplete. [I, from G criteria]

### 2.2 Hallucination Detection and Verification

**Red flags [G][N]:** fabricated citations · confident invented specifics (precise percentages, named firms, attributed quotes) · unsupported claims · inconsistencies across the document (an assumption that changes midway) · bias.

**Most likely when [D]:** specific facts, statistics or citations are requested · topic is obscure, niche or very recent · real but little-known people or places · exact dates, names, numbers.

**Bias [D]:** systematic patterns that unfairly favor or disadvantage groups or perspectives, often reflecting training data. Your notes also list confirmation bias. [N]

| Prevent (in the prompt) [N][D] | Verify (before use) [G] |
|---|---|
| Permit "I don't know" | Source checking: open the source and find the claim |
| Restrict to provided sources | Citation review: does it exist **and** support the claim? |
| Require auditable citations | Independent confirmation from an authoritative source |
| Extract word-for-word quotes first, then analyze (long documents) | Remove or flag what can't be confirmed |

- **Best-of-N [D]:** run the same prompt several times. Inconsistencies may signal hallucination. Agreement is not proof. [I]
- These techniques reduce hallucinations. They **don't eliminate** them. [D]
- **Web results:** open the originals. They may hold context missing from the synthesis. [D]

> **Trap:** Anthropic does suggest asking a **new chat** to look for errors. [D] That is a useful extra pass, but the exam does not count Claude checking itself as **independent** confirmation. [G]

### 2.3 Review Depth and Escalation

**Match review depth to risk. Four signals [N]:** stakes · reversibility · audience · regulatory exposure. The guide adds **consequence of error** and **accountability**.

| Situation | Depth [I, applying G + N] |
|---|---|
| Internal draft, easily corrected | Light review |
| External delivery | Verify every specific claim |
| High stakes, irreversible or regulated | Qualified human review or escalation before use |

- Decide three things **[G]:** what must be **independently verified**, **corrected**, or **escalated**.
- Escalate when the call needs expertise or authority you don't have. [I, from G audience section]

> **Trap:** "It's only a first meeting" doesn't lower the bar. A client brief is still an external deliverable. [G]

### 2.4 Output Adaptation and Format Selection

| Format [G] | Use when |
|---|---|
| **Inline response** | Quick answer, used in the conversation [I] |
| **Artifact** | Substantial, self-contained, will be edited, reused or shared [D] |
| **Structured data** | Output goes into another tool or needs consistent fields [I] |
| **Code-executed result** | **Computation must be exact** [G] |
| **Skill-produced document** | Polished Word, Excel, PowerPoint or PDF; house format [D] |

- Raw output is a starting point. Edit it for the audience and delivery channel. [G]
- Same facts, different audience means a different version, for example an executive summary vs a technical appendix. [I]

---

## 5. Domain 3: Capability, Model, and Context Selection (15%)

### 3.1 Capability Selection

| Need | Choose |
|---|---|
| One-off task that ends in the session | **Chat** [N] |
| Recurring work, same context, consistent output | **Project** [N] |
| Standalone deliverable to edit and share | **Artifact** [D] |
| Many sources, synthesized with citations | **Research** [D] |
| Quick current fact (one or two lookups) | **Web search**, not Research [D] |
| Hard reasoning, no fresh information needed | **Thinking** / higher effort [D] |
| Exact calculation, data analysis, charts | **Code execution** [G][N] |
| Repeatable **procedure**, usable anywhere | **Skill** [D] |
| Live data or actions in Drive, Gmail, Calendar | **Connector** [D] |
| Carry facts and preferences across chats | **Memory** [D] |

**The distinction most worth knowing [D]**
- **Project = what Claude should know** (background, always loaded in that Project).
- **Skill = how to do something** (procedure, loads only when relevant, works everywhere).
- **Connector = access to data and actions.**
- **Prompt = this request only**, doesn't persist.

**Combine them [G]:** the answer is often a combination, e.g. Project (context) + connector (live data) + Skill (method) + code (exact numbers).

**Facts to know [D]**
- Research needs web search turned on, and a paid plan.
- Research started on mobile searches the web only and skips connectors.
- Skills need code execution enabled.
- Skills use **progressive disclosure:** the description loads first, full instructions only when relevant.

### 3.2 Model and Effort Selection

| Tier | Best for |
|---|---|
| **Haiku** | Speed, volume, low cost, straightforward tasks [N][D] |
| **Sonnet** | Well-scoped everyday work: speed plus capability [N][D] |
| **Opus** | Complex, ambiguous, multi-step work; Anthropic's suggested start for most knowledge work [D] |
| **Fable** | Most capable: hardest, longest tasks, when Opus at higher effort still falls short [D] |

**Effort** = how much thinking goes into a response. Levels: **low → medium → high → extra high → max.** Higher is more thorough, slower and uses more of your limits. [D]

**Order of moves [D]**
1. Check that the prompt and files gave Claude what it needed.
2. Change **one setting at a time, effort first**.
3. Then move up a model if it still falls short.

- **To save usage, lower effort first.** It cuts cost while keeping the model's judgment. Switching model changes both cost and capability. [D]
- **Think cost per task, not per token.** A stronger model may finish hard work in fewer turns. [D]
- **The faster, cheaper option is right when** work is high-volume, straightforward, time-sensitive or cost-sensitive. [D]
- **Defending a choice [G]:** name the task's quality, speed and cost needs, then say why the tier above is unnecessary and the tier below is insufficient. [I]

> **Traps:** "Always pick the most capable model" is wrong. So is upgrading the model to fix a prompt, knowledge or memory problem. [G]

### 3.3 Context and Memory Management

**Context window** = limited working memory for one conversation, including shared documents. As it fills, earlier messages get summarized and detail may be lost. [N][D]

| Option [G] | Use when |
|---|---|
| **Restart** | Chat has drifted, or the topic is new [N] |
| **Summarize** | You need to carry key decisions into the new chat [N] |
| **Persist to a Project** | Several sessions need the same reference material [N] |
| **Rely on memory** | Ongoing preferences and working context [D] |

> **Key nuance:** Chats in the same Project **don't automatically share context.** Put it in Project knowledge. [D] (Project memory also carries some things over. [D])

**Memory scope [D]**
- Each Project has its own memory. Claude **does not** use memory from *other Projects*.
- By default it **does** use your account memory (from chats outside Projects) inside a Project.
- With memory on, Project memory can also be referenced in chats outside Projects.
- To isolate a Project, turn off **"Use account memory"** on the Project page.

**Memory upkeep [G][D]:** review, edit, delete. You can also tell Claude in chat to remember, change or forget something.
- **Pause** keeps existing memories but stops using and adding. **Reset** permanently deletes everything, Project memories included.
- **Deleting a chat does not delete memories made from it.** Delete those separately.
- Deleting a memory does not remove its text from chats that already used it.
- Sensitive topics (health, religion, politics) are not stored by default.

**Incognito vs memory off for one chat [D]**

| | Incognito | Memory off (one chat) |
|---|---|---|
| Uses or adds to memory | No | No |
| In chat history | **No** | **Yes** |
| Works inside a Project | **No** | **Yes** |
| Can be switched mid-chat | No, can't convert to a regular chat | No, set before the first message |

- Incognito is still **retained at least 30 days**, and on Team/Enterprise is **included in the organization's data exports**. It is not "no record". [D]

---

## 6. Domain 4: Workflow Design and Integration (18%)

### 4.1 End-to-End Deliverable Workflows

| Stage [G] | Claude's part | Your checkpoint [I] |
|---|---|---|
| **1. Requirements analysis** | Draw out goals, audience, success criteria | Confirm scope before research |
| **2. Research with cited sources** | Research / connectors | Open the sources, verify claims |
| **3. Data analysis** | **Code execution**, not mental arithmetic | Check inputs, method and totals |
| **4. Synthesis into an actionable plan** | Combine **verified** findings | Owners, dates, decisions are real and agreed |

- For research, define what a successful answer looks like and ask for verification across multiple sources. [D]
- Solutions develop in a loop: **ideate → prototype → refine through feedback.** [N]
- Small one-offs suit one person in a Project. As dependencies and integrations grow, bring in developer/architect expertise. [N]

> **Trap:** Jumping straight to the final plan in one prompt, with no requirements step and no checkpoint. [I]

### 4.2 Delegation and Workflow Redesign

**Four criteria [G]:** **reversibility · stakes · need for human judgment or empathy · accountability**

| Assign as [G] | Typical profile [I, applying the criteria] |
|---|---|
| **AI-executed** | Reversible, low stakes, no empathy needed, easy to check |
| **Human-reviewed** | AI drafts well, but errors matter or someone must sign off |
| **Human-retained** | Irreversible, high stakes, needs empathy, or is an approval/decision |

- Run all four criteria, then classify on the **one that carries the most weight**. [N]
- Assess **each step separately**. Map the **workflow**, not a tool or feature. [N]
- **Over-delegation ("Halo Delegation" in your notes):** step N worked with AI, so N+1 is handed over without its own assessment. [N]
- A "human-reviewed" step only works if a reviewer is actually **staffed**. [N]
- Accountability usually keeps approvals and decisions with a person. [N]

> **Trap:** One criterion can outweigh the rest. A quick, easy message that needs empathy (e.g. bad news to an employee) still belongs with a human. [I]

### 4.3 Repeatable Workflow Design

**Signal:** recurring task, done manually or with ad hoc prompting. [G] Typing the same prompt repeatedly means it should become a Skill or Project instruction. [D]

| Building block | What it standardizes |
|---|---|
| Project instructions | Behavior and rules, every chat |
| Project knowledge | Same reference facts |
| Skill | Same procedure and format |
| Connector | Same live source |
| Code-executed step | Same calculation, exact |

- **Consistency limit:** responses are non-deterministic. Skills reduce variability but can't remove it, so keep human review where consistency matters. [N]

**Handoff to a colleague who will own it [G]** (your notes don't cover this)
- **Project sharing (Team/Enterprise) [D]:** *Can view* = use and chat, no editing. ***Can edit*** = change instructions and knowledge. A new **owner** needs edit rights. [I]
- **Shared Skills are view-only.** Recipients can use but not edit them, and get your updates automatically. [D] So a new owner needs their own editable copy or a published version. [I]
- **Connectors:** access follows each person's own permissions in the source system. [D] Test it as the new owner. [I]
- **Your personal memory and account instructions don't move with the Project.** Put anything the workflow depends on into Project instructions or knowledge. [I]
- Record purpose, owner and version. [D, from Skill governance guidance]

### 4.4 Capability Communication

**Cover four things [G]:** what Claude **can** do reliably · what it **cannot** · **human oversight** kept · **realistic outcomes**. Neither overstate nor understate.

| Can do well [D] | Limits to say out loud |
|---|---|
| Versatile language tasks: draft, summarize, restructure | Can state wrong things confidently [D] |
| Work across documents and connected tools | Knowledge cutoff; needs search for current facts [N][D] |
| Exact computation **through code execution** [G] | Same prompt can give different answers [N] |
| Create files, charts, documents | Limited context window [N][D] |
| | Can only act in tools that are actually connected; may wrongly claim it sent an email [D] |

- Use plain language and the stakeholder's own use case. [I]

> **Traps:** Overstating ("fully automated, no review needed") and understating ("AI can't be trusted with analysis") are **both** wrong. [G]

---

## 7. Domain 5: Configuration and Knowledge Management (15%)

### 5.1 Project Configuration

**Which layer does this requirement belong in? [G][D]**

| Requirement | Layer |
|---|---|
| "Always use formal tone", "never quote prices without a source" | **Instruction** (how to **behave**) |
| Price list, policy, brand guide, past proposals | **Knowledge** (what Claude **knows**) |
| Multi-step procedure or document format, reused across Projects | **Skill** (how to **do** it) |
| Settled decisions and ongoing context | **Scoped memory** |
| Today's client, today's deadline | **The prompt**, not configuration |

- **Isolate unrelated work streams [G]:** separate Projects per client or stream; turn off "Use account memory" where separation matters. [D]
- Claude does **not** see the Project's name or description. Put context in the instructions. [D]
- Copying the same instructions into several Projects means it should be a Skill. [D]

### 5.2 Connector and Knowledge Management

| | Upload | Connector |
|---|---|---|
| Content | A fixed copy you chose | Live access to the source [D] |
| Strength | Controlled, curated, stable [I] | Current, no re-uploading [D] |
| Weakness | **Goes stale** until replaced [G] | Can bring in noise; needs access and trust [I] |
| Use for | Approved reference that rarely changes [I] | Content that changes often [I] |

**Connector facts [D]**
- Claude **inherits your permissions.** It can't reach what you can't.
- Sending email, and sharing, moving or trashing files, asks for your approval by default (outside Auto mode).
- Drive reads **text only**. Images inside documents are not processed.
- Google Docs in a Project sync from Drive; large Projects can lag by a few hours.
- Adding Drive files to Project knowledge works only in **private** Projects.
- Retrieved data is kept with the chat. Delete the chat to delete it.
- Turn off connectors a conversation doesn't need. They use up context.

**Curation [N][D]:** remove outdated and unused files · keep one current version · clear, descriptive filenames · group related documents · refer to a document by name in your prompt.

> **Nuance:** More files is not better. Noise and duplicate versions hurt relevance. [G] When Project knowledge gets large on paid plans, Claude automatically switches to retrieving only relevant parts (RAG). [D] RAG doesn't make old content current. [I]

### 5.3 Persistent-Instruction Design

| Persistent instructions | Per-request prompt |
|---|---|
| True every time: role, tone, standards, guardrails | True this time: the task, inputs, deadline |
| General context, key guidelines [D] | Task-specific instructions [D] |

**Levels [D]**

| Level | Applies to |
|---|---|
| **Organization instructions** (set by owners) | Everyone; **win over individual instructions** if they contradict |
| **Personal instructions** | All your chats, incognito included |
| **Project instructions** | Only that Project's chats |

**Good instructions [N][D]:** precise, not vague ("formal English, no contractions" beats "be professional") · guardrails included · anticipate use cases and edge cases · concise · **no contradictions** (Claude may follow neither reliably) · tested in a new chat · reviewed regularly.

> **Trap:** Loading one-off task details into Project instructions. They then affect every later chat. [I]

### 5.4 Configuration Lifecycle and Degradation

**First question: what changed, and when?** Unchanged layers can't be the cause. [G]

| Symptom | Responsible layer | Fix |
|---|---|---|
| Cites retired prices, old policy | **Stale knowledge** [G] | Replace the document |
| Another client's terms appear | **Accumulated memory** [G] | Delete those memories; isolate the Project |
| Format or procedure changed, or Skill not used | **Skill** version, toggle or description [I from D] | Check version, that it's on, that the description says when to use it |
| Rules ignored or applied unevenly | **Instructions**: conflicting or outdated [I from D] | Resolve conflicts, shorten, retest |
| Quality fades late in a long chat | **Context overload** [N] | Summarize and restart |
| Inputs are right but reasoning is shallow | **Effort / model** [D] | Raise effort, then model |

- **Two symptoms can mean two layers.** Fix both. [G]
- Fix the responsible layer, not everything at once, then test. [I]
- Configurations are **living structures**: review cadence, versioning, curation. [N]
- Published organization Skills stay on the approved version until an update is approved. Directly shared Skills update automatically. [D]

---

## 8. Domain 6: Responsible Use, Data Protection, and Governance (17%)

### 6.1 Use-Case Appropriateness

| Classification [G] | When [I, applying the criteria] |
|---|---|
| **Appropriate** | Low stakes, reversible, suits Claude |
| **Appropriate with safeguards** | Useful but consequential: add review, disclosure, data limits |
| **Inappropriate** (**document the rationale**) | Prohibited, or needs judgment/empathy that can't be delegated |

**Consider [G]:** task suitability · delegation limits · trust in third-party Skills and connectors · Anthropic Usage Policy.

**Usage Policy essentials [D]**
- **Universal standards:** prohibitions for everyone (e.g. illegal activity, discrimination, privacy violations, deception, surveillance). Using Claude to make or suggest law enforcement or criminal justice decisions is **prohibited**.
- **High-risk areas** include legal, medical, finance, credit, insurance, housing, **employment** (screening, ranking, hiring, pay, performance evaluation), education, healthcare access, public benefits and legal status.
- **High-risk recommendations need both:**
  1. **Qualified human review** *before* delivery or action, by someone with authority to change it.
  2. **Disclosure** to the affected person that AI was used (no need to name Claude).
- **Not covered:** general information, and internal drafting or research that isn't the final recommendation.
- **Customer-facing chatbots** must disclose they are AI, at least at the start of each session or in the interface.

**Third-party Skills and connectors**
- **Check [N]:** **Source** (who made it) · **Reach** (what it can access vs what it needs) · **Appropriateness** (right for the task).
- **Decide [N]:** Enable · Escalate · Decline. Principle: **least privilege.**
- **Main Skill risks [D]:** prompt injection and data exfiltration. Read all bundled files and scripts first, **even if a colleague shared it**. Reviewer should not be the author.
- **Custom connectors are not verified by Anthropic.** Connect only trusted servers and limit permissions. Tool behavior can change later. [D]

### 6.2 Data Protection in Practice

**Order of work**
1. **Classify** the data against **organizational policy**. [G]
2. **Is AI use permitted** for that class, and through an approved entry point? [N]
3. **De-identify BEFORE upload [G]:** remove names and addresses, replace identifiers with codes, **screen free-text fields**.
4. **Upload the minimum** needed. [I]
5. **Set memory controls** to match sensitivity. [G]

**What each control does, and doesn't**

| Control | Does | Does NOT |
|---|---|---|
| **De-identifying first** | Changes what is disclosed | Excuse you from policy |
| **Incognito** | Keeps the chat out of history and memory | Stop disclosure or retention |
| **Restricted Project** | Limits who sees it | Stop identifiable data being uploaded |
| **Asking Claude to anonymize** | Nothing for data already shared | Protect the original upload |
| **Deleting the chat** | Removes it (back-end deletion within 30 days) [D] | Undo the disclosure, or delete memories made from it |

- Free-text comments are a **non-obvious source of identifying detail.** [G]
- De-identify in a way that still supports the analysis. [N]
- **PHI/HIPAA [D]:** needs a HIPAA-ready setup with a signed Business Associate Agreement. A standard Enterprise plan isn't covered until the Primary Owner activates it.
- **Code execution [D]:** runs in an isolated sandbox. Even with its network access off, connectors and artifacts can still send data.

### 6.3 Policy, Ethics, and Diligence

**Job:** compare **observed usage** with **policy**, name the gap, choose the action that closes it. [G]

| Gap | What it looks like | Corrective action |
|---|---|---|
| **Policy gap** | No rule, or it's unclear or outdated | Write or update the policy |
| **Training gap** | Rule is clear, people don't know or apply it | Train, communicate, support |

> ⚠️ **[I]** The guide tests this distinction but neither it, your notes nor the docs I read define it. The table is a plain reading of the two terms.

> **Trap [I]:** Rewriting a clear policy won't fix a training gap. Training people on a rule that doesn't exist won't fix a policy gap.

**Ethical risks [G]:** bias (unfair patterns against groups) · transparency failures (hiding AI's role from people who need to know).

**Diligence lapses, mapped to the framework [D definitions, I examples]**

| Part | Lapse |
|---|---|
| Creation | Using an unapproved tool, or putting restricted data in |
| Transparency | Not disclosing AI's role where expected |
| Deployment | Sending output nobody verified |

**Governance habits [N]:** apply rules consistently, including where visibility is low but stakes are high · spot divergence between policy and actual use · keep up with policy and capability changes.

- **Diligence statement [D]:** which AI, what it did, how it was reviewed, and that you take responsibility.

---

## 9. Fixes to your notes (read this)

| Your note | Use this for the exam |
|---|---|
| Confidential, non-regulated documents can usually be analysed in incognito | **Risky.** Incognito doesn't change what is disclosed. **Organizational policy decides**, and de-identification comes first where policy requires it. [G Sample 3] |
| Incognito data stays in the "org's memory" | It's **data retention and exports**, not memory. At least 30 days. [D] |
| Three models: Haiku, Sonnet, Opus | There are **four**. Fable sits above Opus. [D] |
| Model choice only | The guide also tests **effort levels.** Adjust effort first. [G][D] |
| Project context persists across its sessions | Only **instructions, knowledge and Project memory** do. Chat content isn't shared between chats. [D] |
| Each Project's memory is separate | True between Projects, but **account memory flows in by default.** [D] |
| "Appropriate with Human Review" | Guide wording: **"appropriate with safeguards"**. Inappropriate needs **documented rationale.** [G] |
| "Needs human override" | Guide wording: **"requiring human correction".** [G] |
| "Human empathy/creativity" | Guide wording: **"human judgment or empathy".** [G] |
| "Halo Delegation" | Guide wording: **"over-delegation".** [G] |
| Only 3 of the 4Ds explained | **Description** was missing. See Section 2. |

---

## 10. Final recall (last 10 minutes)

- **4Ds:** Delegation, Description, Discernment, Diligence
- **Prompt:** role, context, task, constraints, format
- **Prompt gaps:** missing context, ambiguous instruction, absent constraint, wrong strategy
- **Next move:** iterate / restart / change approach
- **Evaluate against:** requirements, sources, professional standards
- **Classify output:** ready / revise / human correction
- **Verify:** source check, citation review, independent confirmation
- **Review depth:** stakes, reversibility, audience, regulatory exposure
- **Delegate on:** reversibility, stakes, judgment or empathy, accountability
- **Assign:** AI-executed / human-reviewed / human-retained
- **Layers:** instructions = behave · knowledge = know · Skill = do · connector = reach · memory = remember
- **Degraded output:** what changed? Old facts → knowledge. Wrong client → memory.
- **Model:** fix the prompt → raise effort → change model
- **Exact numbers:** code execution
- **Third-party tools:** source, reach, appropriateness → enable / escalate / decline
- **Use case:** appropriate / with safeguards / inappropriate + rationale
- **High-risk use:** qualified human review **and** disclosure
- **Sensitive data:** classify → check policy → de-identify → upload → memory controls
- **Gap:** no clear rule = policy · rule not followed = training

**Eliminating options [I, from the guide's rationales].** Be suspicious of an answer that:
- trusts the output because it looks good or has citations
- has Claude verify or anonymize after the fact
- deletes everything, or rebuilds everything
- upgrades the model to fix knowledge or memory
- uses incognito or access limits as data protection
- removes the human from a high-stakes step

**Choose the answer that** targets the actual cause, keeps a person accountable, and is proportionate to the risk.

---

## 11. Exam-day rules [G]

- Valid, unexpired government photo ID. **Name must match your registration exactly.**
- Clear the desk: no notes, phone, watch, headphones or second monitor. **Close this file before check-in.**
- If online, stay in view of the webcam throughout.
- You must accept the NDA, or the session ends with no refund.
- Late arrival or no-show forfeits the fee. Online exams can be rescheduled up to **1 hour** before; test centers up to 48 hours before.
- Unscored items aren't marked, so answer every question.
- If needed, retakes: 14 days after the first attempt, 30 after the second, 90 after the third.

---

## 12. Sources

**Exam guide:** CCAO-F Exam Guide v1.1. **Your notes:** all 7 files from Transcend-Vault/Claude.

**Official docs, read 27 Dec 2026**
- AI Fluency: [Key terminology](https://assets.claude.com/4396730ed190e691a3712cf2fd6bfe35509deca2.pdf) · [4D Framework](https://academy.claude.com/courses/ai-fluency-framework-foundations/the-4d-framework) · [Diligence](https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-diligence) · [Capabilities and limitations](https://academy.claude.com/courses/ai-fluency-framework-foundations/capabilities-limitations)
- Prompting: [Best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) · [Prompting techniques](https://academy.claude.com/courses/ai-fluency-framework-foundations/effective-prompting-techniques)
- Accuracy: [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) · [Why models hallucinate](https://academy.claude.com/tutorials/why-do-ai-models-hallucinate) · [Incorrect responses](https://support.claude.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on)
- Models: [Choosing a model for work](https://academy.claude.com/tutorials/choosing-a-claude-model-for-work) · [Model, effort and thinking](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings)
- Capabilities: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Managing projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) · [Project RAG](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects) · [Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) · [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude) · [Search vs thinking vs Research](https://support.claude.com/en/articles/11095361-when-should-i-use-web-search-extended-thinking-and-research) · [File creation and code execution](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)
- Skills: [What are Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Use Skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Skills vs Projects vs prompts](https://claude.com/resources/articles/skills-explained) · [Skill governance](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- Connectors: [Overview](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) · [Google Workspace](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) · [Custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- Memory and context: [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Incognito](https://support.claude.com/en/articles/12260368-use-incognito-chats) · [Length limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- Instructions: [Personalization](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features) · [Organization instructions](https://support.claude.com/en/articles/14546867-set-organization-instructions)
- Governance: [Usage Policy](https://www.anthropic.com/legal/aup) · [Data retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) · [BAA/HIPAA](https://privacy.claude.com/en/articles/8114513-business-associate-agreements-baa-for-commercial-customers)
