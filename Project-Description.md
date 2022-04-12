## Project Description:

The VSFS interns will engineer a knowledge graph based on the AI Incident Database (AIID) in order to:

(1)	apply lessons learned from AIID to inform development of other intelligence tools, knowledge structures;
(2)	help teams of AI practitioners think through ethical and assurance issues sooner rather than later in their processes

### Assumptions:

1.	The [AIID](https://incidentdatabase.ai/?lang=en) (POC/Advisor: Sean McGregor) hosts and makes available existing AIID data for development and model training purposes ([code](https://github.com/responsible-ai-collaborative/aiid)); 
2.	VSFS Students will utilize a taxonomy developed by Georgetown/CSET created for the AIID as a starting point;  
3.	MITRE (POC/Advisor: Eric Bloedorn) and its [ATLAS](https://atlas.mitre.org/) team will provide assistance to VSFS interns in developing an ontology for the interns.
4.	ARLIS and its partners (POC/Advisor: Joshua Poore) will provide [open-source](https://github.com/UMD-ARLIS/tika-document-ingest/tree/main) capabilities for document parsing, extraction, indexing, and transforming document indices into graph structures (see [sys diagram](https://github.com/UMD-ARLIS/tika-document-ingest/blob/system-diagrams/Pipeline.drawio.v2.svg)). 
5.	All VSFS interns have access to the relevant AI Ethics Framework to help with understanding core concepts related to AI Ethics. 

## Tasks:

In order to develop a knowledge graph from the AIID, the following tasks will need be performed:

| Task | Description | Accountable | Advisors |
|---|---|---|---|
| Data Collection | identify requirements for and develop web scraping capabilities to augment the AIID corpus (with AIID) | `mattyokan`, `James` | AIID |
| NLP | identify requirements for and develop NLP extraction libraries | `SarahWelvaert`, `rachelngordon` | ARLIS |
| Ontology Development | identify requirements for existing CSET Ontology and ATLAS framework (with MITRE) | `John`,`SarahWelvaert` | MITRE/ATLAS |
| AIID Alignment | Identify user access, exploration, and interaction requirements (with AIID) | `James` | AIID |

## Milestones:

| Task | Description | Entrance | Exit | Date |
|---|---|---|---|---|
| [NLP: Extract Org Names from Docs](https://github.com/UMD-ARLIS/AIID_KnowledgeGraph/wiki/NLP:-Extract-Org-Names-from-Docs) | Extract affected organization names from Docs programmatically, compare against pre-labeled AIID corpus | AIID corpus, NLTK | Precision, Accuracy Metrics for extracted org names | --- |
| Onto: Apply Subset of ATLAS onto to AIID | Impose subset of ATLAS ontology to AIID, query to see if we can't find the right organizations | AIID, NLTK, Atlas organization | Query demonstrating that we can discover the right AIID docus using AIID (not just CSET) | --- |



