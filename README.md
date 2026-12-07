# ERP Assist AI – Intelligent Oracle Fusion Support Assistant

Building AI course project

## Summary

ERP Assist AI is a proposed AI-powered support assistant that helps Oracle Fusion ERP users understand errors, find relevant troubleshooting guidance and resolve routine issues faster. It combines machine learning, natural language processing and document retrieval.

## Background

Enterprise Resource Planning (ERP) systems support important business functions such as procurement, finance and supplier management. When users encounter errors, finding the right solution can involve searching documentation, checking configurations and contacting technical support.

The project aims to address the following problems:

- Time spent searching for relevant solutions to recurring ERP issues.
- Difficulty understanding technical error messages and identifying possible causes.
- Repeated support requests for similar problems.
- Loss of troubleshooting knowledge when solutions are not documented or easily accessible.

These challenges can arise during daily business operations, system configuration changes and software updates. The motivation for this project comes from practical experience with ERP support and the opportunity to make technical knowledge more accessible to business users. Reducing avoidable delays could help both end users and support teams work more efficiently.

The initial scope would be Oracle Fusion Cloud Procurement, particularly purchase orders, supplier management and item-related issues.

## How is it used?

A user opens a web-based support interface and describes a problem in plain language or enters a sanitized error message. The assistant would:

1. Identify the likely functional area and type of issue.
2. Ask for relevant context, such as the affected module, application release or task.
3. Search an approved knowledge base for similar issues and relevant documentation.
4. Provide possible causes, suggested diagnostic checks and references to the supporting sources.
5. Ask the user whether the guidance was helpful, or recommend escalation to a qualified support specialist if the available evidence is insufficient.

For example, a procurement user might report that an item cannot be added to a purchase order in the Redwood interface. The assistant would look for relevant documented guidance and present evidence-based diagnostic suggestions rather than assume a particular cause.

The intended users include ERP business users, functional consultants, system administrators and IT support teams. The solution should provide simple explanations for nontechnical users and sufficient detail for specialists, while respecting their different access permissions.

## Data sources and AI methods

The proposed system would use the following data sources, subject to permission and applicable usage terms:

| Data source | Purpose |
| --- | --- |
| Official Oracle Fusion Cloud documentation | Functional and configuration guidance |
| Authorized, anonymized historical support tickets | Identify recurring issues and previously verified solutions |
| Approved internal troubleshooting guides | Organization-specific procedures |
| User feedback | Evaluate and improve the relevance of suggested solutions |
| Synthetic example support tickets | Develop and test an initial prototype without confidential data |

Data would be cleaned, categorized, checked for accuracy and tagged with the relevant module and software release. Sensitive information, including credentials, personal data and confidential business records, would be removed before processing. The public GitHub repository would contain only synthetic or appropriately licensed material.

The following AI techniques could be useful:

- **Natural language processing (NLP):** Understand user queries and error messages.
- **Supervised machine learning:** Classify issues into functional areas or support categories using labeled examples.
- **Semantic search:** Retrieve documents and past solutions based on their meaning, not just matching keywords.
- **Retrieval-augmented generation (RAG):** Use a language model to generate explanations grounded in retrieved, authorized sources.
- **Confidence-based escalation:** Use retrieval relevance and evidence checks to identify cases that should be reviewed by a human specialist.

An initial prototype could use Python and a small synthetic support-ticket dataset. Its effectiveness could be evaluated using classification accuracy, retrieval relevance, correctness of suggested guidance and feedback from ERP support specialists.

## Challenges

The assistant would not automatically fix every ERP issue. Some problems require access to system configurations, logs, security roles or vendor support.

Important limitations and ethical considerations include:

- Incorrect or outdated documentation may produce misleading suggestions.
- Similar error messages can have different causes depending on the environment and software release.
- AI-generated responses can be inaccurate even when they appear convincing.
- Historical support data may be incomplete, biased or contain confidential information.
- Access permissions, privacy, copyright and organizational information security requirements must be respected.

The system would provide advisory guidance only. It would not change configurations, execute transactions or override access controls. Human verification would remain essential, especially for production systems and sensitive business processes.

## What next?

The first step would be to build a small proof of concept using synthetic procurement support tickets and permitted reference material. The prototype could then be tested with ERP specialists to assess whether its recommendations are relevant, accurate and useful.

Future development could include integration with an authorized helpdesk or knowledge-management platform, support for additional ERP modules such as Financials and Inventory, multilingual assistance and release-specific troubleshooting guidance.

The project would benefit from collaboration with ERP functional consultants, machine learning developers and information security specialists. Additional skills in Python, text embeddings, document retrieval, application development and responsible AI evaluation would help turn the idea into a practical solution.

## Acknowledgments

- The Building AI course by the University of Helsinki and Reaktor, for introducing AI problem-solving techniques and providing the final project structure.
- Oracle Fusion Cloud Applications documentation, as a proposed technical reference source.
- Practical ERP support and troubleshooting experiences, which inspired the project idea.
- ChatGPT, used to assist with organizing and drafting the project proposal.

This repository describes a proposed project. No actual Oracle customer data, proprietary support tickets, third-party code or confidential company information is included.
