# EMS PCR Intelligence

## Project Summary

EMS PCR Intelligence is an AI-assisted quality assurance system for patient care reports (PCRs). The goal is to review completed reports, detect inconsistencies, and generate useful summaries for the rescue squad.

The input to the system is a PDF PCR created by EMS crews. Each PDF will be converted into Markdown and split into the same logical sections already present in the report, such as:

- Call Type
- Response Times and Mileage
- Unit Personnel
- Primary Impression
- Narrative

The system should evaluate whether the structured fields make sense together and whether they match the narrative. For example, if the call type is `fall` but the primary impression is `difficulty breathing`, the system should determine whether that is a true mismatch or whether the narrative explains the connection, such as a fall triggering an asthma-related breathing problem.

In addition to AI-based review, the project should include rule-based checks for items that can be validated more directly, such as:

- Whether mileage values are internally consistent
- Whether travel patterns make sense across dispatch, scene, hospital, and return
- Whether timestamps and sequence of events fit the call flow

## Main Goals

- Improve PCR quality before final review or submission
- Flag documentation issues that may need human follow-up
- Reduce obvious charting errors with rules and fuzzy logic
- Use narrative context to explain unusual but valid call patterns
- Produce squad-level summaries that identify trends and reinforce protocol awareness

## Monthly Summary Output

The system should also generate a squad-facing summary that highlights:

- Common call types and notable trends
- Documentation issues seen across reports
- Teaching points based on real calls
- Protocol reminders connected to actual cases

Example:

> A crew responded to a reported fall that became a breathing emergency after the stress of the incident triggered an asthmatic response. In similar cases, respiratory distress may require assisted ventilations with a BVM and high-flow oxygen depending on severity. Relevant state protocol guidance can be attached through document retrieval.

This summary should be supported by RAG so the system can cite uploaded protocols, training documents, or state guidance.

## Vector Database Role

The RAG portion of the system should use a vector database. Protocols, training documents, and reference materials can be split into chunks, converted into embeddings, and stored with metadata such as document name, section, page, and source type.

When the system generates a QA explanation or monthly summary, it can search the vector database for the most relevant protocol passages and send those results to the model. This allows the output to be grounded in real source material and makes it possible for the application to attach useful citations.

## Suggested Architecture

1. Ingest PCR PDFs
2. Convert each PDF into structured Markdown chunks
3. Extract key fields and narrative text
4. Index protocol and training documents in a vector database
5. Run rule-based QA checks on measurable items
6. Run LLM-based consistency checks across sections and narrative
7. Store findings with evidence and confidence
8. Generate monthly summaries with RAG-backed protocol references

## Implementation Suggestions

- Start with a hybrid design: deterministic checks first, LLM checks second
- Define a standard Markdown schema for every PCR section so downstream analysis is consistent
- Keep each report chunked by section instead of sending the entire chart as one block
- Use Bedrock models for reasoning and summarization, but keep simple validations outside the model
- Store protocol chunks in a vector database with strong metadata so citations are traceable
- Store extracted sections, findings, and metadata in a searchable database
- Build a feedback loop so reviewers can mark findings as correct or incorrect
- Track false positives carefully, since QA tools lose trust quickly if they over-flag charts
- Begin with a narrow pilot, such as fall, respiratory, and chest pain calls, before expanding

## AWS Bedrock Fit

AWS Bedrock is a strong fit for this project because it can support:

- Managed foundation models for report review and summarization
- Secure handling of internal documents
- Retrieval-augmented generation using protocols and training references
- Integration with vector search for grounded answers and citations
- Integration with AWS services for storage, orchestration, and monitoring

Rather than training a model from scratch, a practical first version would use prompt-based workflows plus RAG over your squad and protocol documents. Fine-tuning or deeper customization can come later if needed.

## AI Concepts Learned By Building This

Implementing this project would teach several core AI concepts:

- Document ingestion and preprocessing
- OCR/PDF-to-text and Markdown structuring
- Information extraction from semi-structured reports
- Rule-based validation and fuzzy matching
- LLM prompt design for consistency checking
- Retrieval-augmented generation (RAG)
- Embeddings and vector search
- Grounding responses in source documents
- Human-in-the-loop review workflows
- Confidence scoring and false positive management
- Applied AI system design in a healthcare-adjacent setting

## Recommended First Phase

A good first milestone would be:

- Convert PDFs into clean section-based Markdown
- Run a small set of deterministic checks
- Use an LLM to compare call type, primary impression, and narrative
- Produce a simple reviewer dashboard or report
- Generate a basic monthly summary with linked protocol references

This would validate the concept quickly while keeping the initial build manageable.
