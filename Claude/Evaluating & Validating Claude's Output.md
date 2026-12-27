**Discernment:** Critically evaluating the output against requirements, source etc
**Diligence:** Knowing when something needs additional human review

### Discernment

Three references for validating the output:
1. Requirements
2. Sources
3. Professional Standards

High stake deliverable will involve deeper level of review (discernment).

Post discernment - the output can be triaged to three ways:
1. Ready to use
2. Needs revision - usually a gap is present which can be filled by iterative prompting
3. Needs human override - high stakes deliverables. Ambiguity in result etc

### Failure Patterns

1. Hallucinations
	- Confident Tone that masks uncertainty, fabricated information, unsupported claim, no citations etc
	- Data Fabrication
2. Confirmation Bias
3. Inconsistencies in the response (come out when the output is viewed as a whole). Eg. A GDP assumption done at the start of the output may change midway

These are to be spotted during discernment

### Fact Checking & Grounding

The prompt can be constructed in a way that the output will have reduced failure patterns

Prompts for verifiability of the output:
1. Permit "I don't know" - in case of uncertainty
2. Restrict to provided sources
3. Require auditable citations

Grounding techniques:
1. If a long document source is being used - key sections can be extracted first and then claude can make a claim or analyse based on that
2. Best of N comparison
3. Validation against authoritative sources (based on the citations given in the output)


### Diligence

4 signals when diligence is absolutely required:
1. Stakes
2. Reversibility
3. Audience
4. Regulatory Exposure

Additional human review is also required when iterative prompting gives diminishing returns