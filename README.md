# AI Integration for .NET

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat&logo=dotnet)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=flat&logo=openai)
![Claude](https://img.shields.io/badge/Anthropic-Claude-orange?style=flat)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A production-ready **.NET 8** API that integrates **OpenAI**, **Claude (Anthropic)**, and **LangChain** for intelligent document processing, semantic search, and conversational AI with a full **RAG (Retrieval-Augmented Generation)** pipeline.

## Architecture

```
+------------------+     +-------------------+     +------------------+
|   Client Apps    |     |   .NET 8 API      |     |   AI Providers   |
|                  +---->+                   +---->+                  |
|  Web / Mobile /  |     |  Controllers      |     |  OpenAI GPT-4    |
|  Blazor / React  |     |  Services         |     |  Claude 3.5      |
|                  |<----+  Middleware        |<----+  LangChain       |
+------------------+     +--------+----------+     +------------------+
                                  |
                         +--------v----------+
                         |  Vector Database  |
                         |  (Qdrant/Pinecone)|
                         |  + SQL Server     |
                         +-------------------+
```

## Features

- **Multi-Provider AI** — Seamlessly switch between OpenAI and Claude with a unified abstraction layer
- **RAG Pipeline** — Document ingestion, chunking, embedding, and retrieval for context-aware AI responses
- **Semantic Search** — Vector similarity search across documents using embeddings
- **Streaming Responses** — Server-Sent Events (SSE) for real-time AI response streaming
- **Conversation Memory** — Persistent chat history with sliding window context management
- **Document Processing** — PDF, DOCX, and TXT ingestion with automatic text extraction
- **Rate Limiting** — Token-based rate limiting per user with Redis backing
- **Prompt Engineering** — Template-based prompt management with variable injection

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **Framework** | .NET 8, ASP.NET Core Minimal API |
| **AI Providers** | OpenAI SDK, Anthropic SDK, Semantic Kernel |
| **Embeddings** | OpenAI text-embedding-3-small |
| **Vector DB** | Qdrant (or Pinecone) |
| **Database** | SQL Server, EF Core 8 |
| **Caching** | Redis |
| **Streaming** | Server-Sent Events (SSE) |
| **Auth** | JWT Bearer, API Key middleware |
| **Testing** | xUnit, WireMock |
| **Containerization** | Docker, Docker Compose |

## Project Structure

```
src/
├── AiIntegration.API/
│   ├── Controllers/
│   │   ├── ChatController.cs          # Conversational AI endpoints
│   │   ├── DocumentController.cs      # Document upload and processing
│   │   └── SearchController.cs        # Semantic search endpoints
│   ├── Middleware/
│   │   ├── RateLimitingMiddleware.cs
│   │   └── ApiKeyAuthMiddleware.cs
│   └── Program.cs
├── AiIntegration.Core/
│   ├── Interfaces/
│   │   ├── IAiProvider.cs             # Unified AI provider contract
│   │   ├── IEmbeddingService.cs
│   │   └── IVectorStore.cs
│   ├── Models/
│   │   ├── ChatMessage.cs
│   │   ├── Document.cs
│   │   └── SearchResult.cs
│   └── DTOs/
├── AiIntegration.Infrastructure/
│   ├── AI/
│   │   ├── OpenAiProvider.cs          # OpenAI GPT implementation
│   │   ├── ClaudeProvider.cs          # Anthropic Claude implementation
│   │   └── AiProviderFactory.cs       # Provider selection logic
│   ├── Embeddings/
│   │   └── OpenAiEmbeddingService.cs
│   ├── VectorStore/
│   │   └── QdrantVectorStore.cs
│   ├── Documents/
│   │   ├── PdfProcessor.cs
│   │   └── TextChunker.cs
│   └── Data/
│       └── ApplicationDbContext.cs
└── AiIntegration.Tests/
    ├── ProviderTests/
    └── PipelineTests/
```

## Getting Started

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- OpenAI API Key or Anthropic API Key

### Quick Start
```bash
git clone https://github.com/Lnguyen1996/ai-integration-dotnet.git
cd ai-integration-dotnet

# Configure API keys
cp appsettings.Example.json appsettings.json
# Edit appsettings.json with your API keys

# Run with Docker (includes Qdrant + SQL Server)
docker-compose up -d
# API at http://localhost:5000
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/chat` | Send message and get AI response |
| POST | `/api/chat/stream` | Stream AI response via SSE |
| POST | `/api/documents/upload` | Upload and process document |
| GET | `/api/search?q={query}` | Semantic search across documents |
| GET | `/api/chat/history/{sessionId}` | Get conversation history |

## Key Code Examples

### Unified AI Provider Pattern
```csharp
public interface IAiProvider
{
    Task<string> GenerateAsync(string prompt, ChatOptions options);
    IAsyncEnumerable<string> StreamAsync(string prompt, ChatOptions options);
}

// Switch providers with configuration
services.AddScoped<IAiProvider>(sp =>
    config["AiProvider"] == "Claude"
        ? sp.GetService<ClaudeProvider>()
        : sp.GetService<OpenAiProvider>());
```

### RAG Pipeline
```csharp
public async Task<string> QueryWithContext(string question)
{
    var embedding = await _embeddingService.GenerateAsync(question);
    var relevantDocs = await _vectorStore.SearchAsync(embedding, topK: 5);
    var context = string.Join("\n", relevantDocs.Select(d => d.Content));

    return await _aiProvider.GenerateAsync(
        $"Context: {context}\n\nQuestion: {question}",
        new ChatOptions { MaxTokens = 1000 });
}
```

## Author

**Lam Nguyen** — Senior .NET & AI Engineer
- [LinkedIn](https://www.linkedin.com/in/lam-nguyen-engineer/)
- [GitHub](https://github.com/Lnguyen1996)

## License

MIT License — see [LICENSE](LICENSE) for details.
