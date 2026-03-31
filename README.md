# AI Text Summarizer Web Application

## Introduction

This project, **AI Text Summarizer Web Application**, was developed as part of the **Infosys Springboard 6.0 AI (Batch 13)** program by Team 1, contributed by **V. Y. Raja**. The application focuses on building an AI-powered system for text summarization and paraphrasing using modern web technologies and large language model APIs.

Project Repository: https://github.com/VyRajaRao/AI-Text-summarizer-webapp

## Overview

This project is a full-stack AI-powered web application designed to perform text summarization and paraphrasing on large textual inputs. It enables users to input raw text or upload documents, which are processed through an AI pipeline to generate concise summaries, paraphrased content, key points, and derived insights.

The system integrates a modern frontend with a scalable backend and external AI services to deliver efficient natural language processing capabilities.

---

## My Contribution

My primary contributions to this project include:

- Backend system design and implementation  
- Integration with Gemini API for NLP tasks  
- Development of caching mechanisms to optimize performance  
- Designing a modular and scalable backend architecture  
- Implementing chunking and preprocessing pipelines for large inputs  

---

## Backend Architecture

# AI Text Summarizer Web Application

## Overview

This project is a full-stack AI-powered web application designed to perform text summarization and paraphrasing on large textual inputs. It enables users to input raw text or upload documents, which are processed through an AI pipeline to generate concise summaries, paraphrased content, key points, and derived insights.

The system integrates a modern frontend with a scalable backend and external AI services to deliver efficient natural language processing capabilities.

---

## My Contribution

My primary contributions to this project include:

- Backend system design and implementation  
- Integration with Gemini API for NLP tasks  
- Development of caching mechanisms to optimize performance  
- Designing a modular and scalable backend architecture  
- Implementing chunking and preprocessing pipelines for large inputs  

---

## Backend Architecture

```mermaid
flowchart TD
    A[Client - React Frontend] --> B[Backend Server - Node.js TypeScript]
    B --> C[API Layer - Routes Controllers]
    C --> D[Service Layer]

    D --> D1[gemini.ts]
    D --> D2[embeddingService.ts]
    D --> D3[pdfService.ts]
    D --> D4[cacheService.ts]

    D --> E[Processing Layer]
    E --> E1[Text Preprocessing]
    E --> E2[Chunking]
    E --> E3[Prompt Construction]

    E --> F[Gemini API]
    F --> G[Response Processing]
    G --> H[Cache Storage]
    H --> I[Return Response to Client]
```
## Backend Design Principles

- **Separation of Concerns**  
  The backend is structured into distinct layers (API, services, and processing) to ensure maintainability and clear responsibility boundaries.

- **Stateless Architecture**  
  The system is designed to be stateless, enabling easy scalability and compatibility with serverless deployments.

- **Modular Design**  
  Core functionalities such as API integration, caching, embeddings, and file processing are implemented as independent modules for reusability.

- **Performance Optimization**  
  Efficiency is improved through caching mechanisms and chunk-based processing of large inputs.

---

## API Integration (Gemini)

The backend integrates with the Gemini API to perform core NLP tasks such as text summarization and paraphrasing.

### Responsibilities

- Constructing structured prompts for different tasks  
- Sending asynchronous API requests  
- Parsing and validating API responses  
- Handling errors and implementing retry mechanisms  

### Prompt Structure

Each request to the API follows a structured format:

- **Instruction**: Defines the task (e.g., summarization, paraphrasing)  
- **Input Text**: The content provided by the user  
- **Output Constraints**: Specifies format, length, and structure of the response

## Caching Strategy

To improve performance and reduce redundant API usage, a caching mechanism is implemented in the backend.

### cacheService.ts

- Stores previously processed inputs and their corresponding outputs  
- Retrieves cached responses for repeated or similar requests  
- Minimizes unnecessary calls to the Gemini API  

### Cache Workflow

```mermaid
flowchart TD
    A[User Input] --> B{Check Cache}
    B -->|Hit| C[Return Cached Response]
    B -->|Miss| D[Call Gemini API]
    D --> E[Store in Cache]
    E --> F[Return Response]
```

## Key Backend Components

### server.ts
- Entry point of the backend server  
- Handles routing and middleware configuration  

### gemini.ts
- Manages communication with the Gemini API  
- Handles prompt construction and response processing  

### cacheService.ts
- Implements caching logic  
- Prevents redundant API calls  

### embeddingService.ts
- Generates embeddings for semantic processing  
- Supports similarity-based optimizations  

### pdfService.ts
- Extracts text content from uploaded PDF files  


## Performance Optimizations

- Asynchronous API handling using async/await  
- Efficient caching of responses  
- Chunk-based processing for large inputs  
- Optimized request handling and response parsing  


## Error Handling

- Handles API failures with retry mechanisms  
- Validates inputs before processing  
- Returns meaningful error messages to the frontend  
- Handles empty or invalid API responses gracefully  


## Security Considerations

- API keys are stored securely using environment variables (.env)  
- Sensitive data is not exposed to the frontend  
- Backend controls all external API interactions  
