There is a 4-Decision framework to get the best output in a claude session when working on repeatable deliverables that are critical:

1. Which entry point to choose?
2. Which capabilities to enable?
3. Which model to choose - balancing quality, speed and cost?
4. How to manage context across a session?

Regardless of the feature or usage Claude exhibits these behaviours:

1. Non-deterministic response - since it uses probability to generate answers. **No 2 answers to the same question will be identical**
	- Recurring workflows relying on consistency will need human review.
	- Skill configuration can reduce variability but it cannot eliminate it
2. Fluency is not accuracy. Human review is required
3. Works on a limited working memory across a session where after a limit it starts summarising the context which may loose details.
4. Claude's knowledge is till a cut-off date until which it is reliable. Web-search/research are used for latest information retrieval.

### Entry Points

1. **Chat:** Single use when the work wraps up in a session.
2. **Project:** Recurring work based on a grounded context. Context persists for the project and is used in the sessions under the project
3. **Artifact:** Deliverable. Documents generated during a session
4. **Research:** Investigating multiple sources and synthesis

- Projects are persistent workspaces with its own standing instructions for claude, its own knowledge base and its own conversation history that is demarcated from the global conversation history with claude.
	- What is solves is re-work in explaining the context to the model, providing instructions etc. Repeatability is enhanced.
- Within a project - artifact section holds all the docs produced in the sessions
- **When is Project chosen over chat:**
	- When the task re-occurs
	- Same context/knowledge across sessions every time
	- Consistent response


### Capability Layer
1. **Skills** - both default and custom skills; present at account level and can be used in a chat session inside/outside project
2. **Code Execution** - used when correct output is to be used; or data needs to be analysed/visualised
3. **Memory** - project knowledge shared across its sessions. Each project has its own memory that is not accessible to another project. Then there is a global memory in Claude that is built from chats.
	- A useful memory is one that is reviewed and curated periodically
	- Incognito chats do not use memory and chat history

| Standing Instructions | How Claude should behave |
| --------------------- | ------------------------ |
| **Knowledge Base**    | **What Claude knows**    |

### Model Selection

**Haiku**: Speed X Volume where quality ceiling is not required. (**High Speed, Low Cost**)
**Sonnet**: Standard tasks (**Moderate Speed, Moderate Cost**)
**Opus**: High complexity requiring quality ceiling to be achieved (**Low Speed, High Cost**)

Speed and Costs are proxies for "efficiency" for a use case.


### Context Management

Every claude session has a ==context window== which is the limited working memory allocated for that session/conversation. As the session grows - claude starts summarising and compressing the previous context so the responses might not be accurate

- **Restart**: Session drifts beyond recovery; starting a new session is helpful when in the project as the standing instructions and knowledge will carry over. (Only problem is the conversation won't carry to the new session)
	- **Summarise:** To counter this problem - the previous conversation can be summarised and used in the new thread
- **Persist:** Knowledge to be used across sessions need to be saved to memory. This can also include a summary from a chat, file etc. Needs curation so that the knowledge is standard and up to date.