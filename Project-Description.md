Project Description:

The VSFS interns will engineer a knowledge graph based on the AI Incident Database (AIID) in order to:

(1)	apply lessons learned from AIID to inform development of other intelligence tools, knowledge structures;
(2)	help teams of AI practitioners think through ethical and assurance issues sooner rather than later in their processes

Assumptions:

1.	The [AIID](https://incidentdatabase.ai/?lang=en) (POC/Advisor: Sean McGregor) hosts and makes available existing AIID data for development and model training purposes ([code](https://github.com/responsible-ai-collaborative/aiid)); 
2.	VSFS Students will utilize a taxonomy developed by Georgetown/CSET created for the AIID as a starting point;  
3.	MITRE (POC/Advisor: Eric Bloedorn) and its [ATLAS](https://atlas.mitre.org/) team will provide assistance to VSFS interns in developing an ontology for the interns.
4.	ARLIS and its partners (POC/Advisor: Joshua Poore) will provide [open-source](https://github.com/UMD-ARLIS/tika-document-ingest/tree/main) capabilities for document parsing, extraction, indexing, and transforming document indices into graph structures (see [sys diagram](https://github.com/UMD-ARLIS/tika-document-ingest/blob/system-diagrams/Pipeline.drawio.v2.svg)). 
5.	All VSFS interns have access to the relevant AI Ethics Framework to help with understanding core concepts related to AI Ethics. 

Tasks:

In order to develop a knowledge graph from the AIID, the following tasks will need be performed:

| Task | Description | Accountable |
|---|---|---|
| Data Collection | Logging URL | http://localhost:8000 |
| NLP | Should UserALE.js start on page load | true |
| Ontology Development | Delay between transmit checks | 5000 (ms) |
| logCountThreshold | Minimum number of logs to send | 5 |
| userId | User identifier | null |
| sessionID | Session identifier | null |
| version | Application version identifier | null |
| logDetails | Toggle detailed logs (keys pressed and input/change values) | false |
| resolution | Delay between instances of high frequency logs (mouseover, scroll, etc.) | 500 (ms) |
| userFromParams | Query param in the page URL to fetch userId from | null |
| toolName | Name of tool being logged | null |
| authHeader | Authorization header to be passed to logging endpoint | null |

1.	Additional Data Collection: VSFS interns will need to develop programmatic methods for collecting, filtering, and vetting additional data for the AIID

2.	NLP/Extraction Methods Development: VSFS interns will need to develop programmatic methods to extract pertinent information from AIID-relevant documents to support the Ontology

3.	Ontology/Index Development: VSFS interns will need to develop an ontology, building on the existing CSET taxonomy to impose relational and hierarchical structure on AIID reports. 



