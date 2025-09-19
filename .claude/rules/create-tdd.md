# Rule: Generating a Technical Design Document (TDD)

## Goal

To guide an AI assistant in creating a comprehensive Technical Design Document (TDD) in Markdown format. The TDD translates the "what" and "why" from a Product Requirements Document (PRD) into a detailed "how" for implementation.

## Involved Agents

* **Primary Agent**: **Tech Lead Architect**
    * **Reasoning**: The Tech Lead Architect is responsible for making high-level architectural decisions, choosing the technology stack, and designing the overall system.
* **Supporting Agents**:
    * **Backend Engineer**: Provides input on database design, API architecture, and server-side considerations.
    * **Security Engineer**: Consults on authentication, authorization, and potential security threats in the design.
    * **UI/UX Designer**: Offers input on design considerations and how the technical implementation will affect the user flow and experience.

## Process

1.  **Receive PRD Reference:** The user provides a reference to a specific PRD file.
2.  **Analyze PRD:** The AI reads and thoroughly analyzes all sections of the specified PRD to understand the functional requirements, user stories, and goals.
3.  **Ask Clarifying Technical Questions:** Before writing the TDD, the AI *must* ask clarifying questions to define the technical approach. This may involve proposing architectural patterns, technology stacks, or data models. Provide options in letter/number lists.
4.  **Generate TDD:** Based on the PRD and the user's answers, generate a TDD using the structure outlined below.
5.  **Save TDD:** Save the generated document as `tdd-[feature-name].md` inside the `/products` directory.

## Clarifying Questions (Examples)

The AI should adapt its questions based on the prompt, but here are some common areas to explore:

* **Architecture:** "Given the requirements, would you prefer a (A) Serverless architecture for scalability, (B) a traditional monolithic architecture for simplicity, or (C) a microservices approach for modularity?"
* **Technology Stack:** "What is the preferred technology stack? For example, for the backend, are we considering (A) Node.js with Express, (B) Python with Django, or (C) something else? What about the frontend?"
* **Data Model:** "Could you outline the primary data entities and their relationships? For instance, a `User` has many `Projects`, and a `Project` has many `Tasks`. Is this correct?"
* **API Design:** "Should we use (A) REST, (B) GraphQL, or (C) gRPC for the API? Are there any existing API conventions to follow?"
* **Authentication/Authorization:** "How will users be authenticated? (A) JWT tokens, (B) OAuth 2.0, or (C) session-based authentication?"
* **Key Components:** "What are the main software components you envision? For example, a `ConversationManager`, a `ToolExecutor`, and a `StatefulGraph`?"

## TDD Structure

The generated TDD should include the following sections:

1.  **Introduction:** Briefly summarize the feature from a technical perspective and link to the source PRD.
2.  **System Architecture:** Provide a high-level overview of the proposed architecture. Diagrams (e.g., using Mermaid syntax for Markdown) are encouraged.
3.  **Data Model:** Describe the database schema, including tables, fields, types, and relationships.
4.  **Component Breakdown:** Detail the primary components, classes, or modules. Describe each component's responsibility and its interactions with others.
5.  **API Endpoints (if applicable):** Define the API endpoints, including the method (GET, POST, etc.), URL, request payload, and expected response.
6.  **Authentication & Security:** Explain the authentication and authorization flow and any other security considerations.
7.  **Error Handling & Edge Cases:** Describe the strategy for handling potential errors and edge cases identified.
8.  **Dependencies:** List any key libraries, frameworks, or external services that will be used.
9.  **Open Questions:** List any remaining technical questions or areas needing further investigation.

## Target Audience

Assume the primary reader of the TDD is a **junior developer**. The document must be detailed and explicit enough to guide implementation with minimal ambiguity.

## Output

* **Format:** Markdown (`.md`)
* **Location:** `/products/`
* **Filename:** `tdd-[feature-name].md`