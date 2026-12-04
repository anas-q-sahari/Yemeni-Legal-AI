🇾🇪 Yemeni Legal AI

AI-Powered Legal Research and Consultation System for Yemeni Legislation

An AI-powered legal research system designed to make Yemeni legislation more accessible through natural-language interaction, intelligent document retrieval, and source-grounded responses.

The system combines a locally maintained legal knowledge base with Retrieval-Augmented Generation (RAG), enabling users to explore legal provisions, ask complex legal questions, and trace answers back to their original legislative sources.

---

Overview

Accessing and interpreting legislation can be challenging, particularly when answering questions that involve multiple legal provisions or require connecting different articles across separate laws.

Yemeni Legal AI addresses this challenge by providing an intelligent interface for interacting with Yemeni legislation.

Instead of relying solely on the general knowledge of a language model, the system retrieves relevant legal content from its local knowledge base and uses that context to generate answers supported by legislative references.

The goal is to bridge the gap between traditional legal document repositories and modern AI-powered information retrieval.

Key Features

- Natural Language Queries: Ask legal questions using ordinary language without manually searching through lengthy legislative documents.
- Context-Aware Retrieval: Retrieve relevant legal provisions based on the meaning and context of a query.
- Multi-Article Reasoning: Handle complex questions that require connecting multiple legal provisions across different laws.
- Source-Referenced Answers: Provide references to relevant laws and specific article numbers.
- Original Source Access: Allow users to inspect the original legal text extracted from PDF documents to verify the information.
- Local Legal Knowledge Base: Maintain a dedicated knowledge base containing Yemeni legislative documents.
- AI Model Flexibility: Support integration with different AI models through available APIs.

Knowledge Base

The current knowledge base contains:

- More than 4,000 legal provisions.
- More than 12 Yemeni legal documents.
- Legislative texts organized for AI-assisted retrieval and contextual analysis.

The current collection focuses exclusively on Yemeni laws.

The system is designed with extensibility in mind, allowing the knowledge base to be expanded in the future to include additional legal materials, such as regulations, executive decisions, and other legislative documents.

How It Works

The system follows a Retrieval-Augmented Generation (RAG) approach.

At a high level, the workflow consists of the following stages:

1. User Query: The user submits a legal question in natural language.
2. Legal Retrieval: The system searches its local legal knowledge base for relevant provisions.
3. Context Construction: Retrieved legal texts are prepared as contextual information for the AI model.
4. AI Processing: The language model analyzes the question in relation to the retrieved legal context and generates a response.
5. Legal Referencing: Relevant laws and article numbers are presented alongside the answer.
6. Source Verification: Users can access the original legal text to independently inspect the cited provisions.

This approach aims to keep generated answers connected to the underlying legislative material.

Technical Stack

Component| Technology
Primary Language| Python
Frontend| HTML, CSS, JavaScript
AI Integration| Gemini API (Current implementation)
AI Architecture| Retrieval-Augmented Generation (RAG)
Knowledge Storage| Local Legal Database
Development Environment| Google Antigravity

The architecture supports the use of different AI models through API integration, depending on availability and project requirements.

Architecture and Extensibility

The system separates the legal knowledge base from the AI model used to process queries.

This provides two important advantages:

- The legal database can be expanded independently of the language model.
- Different AI providers and models can be integrated without fundamentally changing the purpose of the system.

The current implementation uses Gemini as its initial AI provider, while maintaining flexibility for future integrations.

Current Development Status

Status: Implemented — Under Practical Testing

The application has been developed with its core functionality and user interfaces in place.

Current development efforts focus on practical testing, evaluating response quality, verifying legal references, and improving the reliability of the retrieval and reasoning process.

Future Development

Potential areas for further development include:

- Expanding the legislative knowledge base beyond laws.
- Improving retrieval accuracy and multi-document analysis.
- Supporting additional AI providers and models.
- Enhancing legal source verification and traceability.
- Conducting broader practical evaluations using real-world legal questions.

Project Objective

To make Yemeni legislation easier to access, explore, and understand by combining structured legal knowledge with modern artificial intelligence.

Disclaimer: This system is an AI-assisted legal research tool. Its responses should be independently verified against the original legal texts and should not be treated as a substitute for professional legal advice.

---

Built to explore how artificial intelligence can transform access to legal knowledge.
