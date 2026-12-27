**Delegation:** deciding for a workflow which step is to be:
- given to AI
- human
- collaboratively handled (AI generates, human reviews)

Solution development with claude is a collaborative loop where the solution is **ideated, prototyped and refined through feedback gathering**
- Small/one-off solutions can be implemented in isolation by a person in a Claude project but as dependencies, integrations grow it needs a system to be developed and managed that requires more expertise (developer/architect)

The delegation mapping on a workflow to decide AI, human or collaboration happens against these ideas:
- Reversibility - can the AI output be undone?
- Stakes
- Need for human creativity/empathy
- Accountability - usually human involvement in steps like approving, decisioning etc

**Important Delegation Mapping Considerations**
1. **Halo Delegation:** Over delegation when n+1 step is delegated to AI based on step N works fine with AI. Decision needs to be taken separately for all touch-points of the workflow
2. **Collaboration:** Important to staff human in the loop to complete the collaborative review/approve step
3. Mapping should not be done around a tool or a feature. Delegation mapping is done to the workflow

