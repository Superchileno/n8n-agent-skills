---
name: n8n-ai-integration
description: Build AI-powered workflows in n8n with LLM providers, agents, tools, memory, and MCP servers. Use when creating AI agents, chains, RAG workflows, vector databases, embeddings, or integrating AI into automations. Covers LangChain nodes, AI Transform, Chat Trigger, Evaluation, and testing AI workflows.
---
# n8n AI Integration

Expert guidance for building AI-powered workflows with n8n's LangChain integration.

---

## AI Components Overview

### Core AI Nodes
| Node | Purpose | Key Features |
|------|---------|--------------|
| **AI Agent** | Autonomous AI with tools | Model + Tools + Memory |
| **Chat Trigger** | Receive chat messages | Webhook + session management |
| **AI Transform** | Transform data with AI | Prompt-based transformations |
| **LangChain Chat Model** | LLM provider abstraction | OpenAI, Anthropic, Google, etc. |
| **LangChain Tool** | Give AI capabilities | HTTP, Database, Code, custom |
| **LangChain Memory** | Conversation context | Buffer, Summary, Vector |
| **Vector Store** | Semantic search | Pinecone, Qdrant, PGVector, etc. |
| **Embeddings** | Text to vectors | OpenAI, HuggingFace, Cohere |
| **Document Loader** | Ingest data | PDF, Web, Text, CSV, etc. |
| **Text Splitter** | Chunk documents | Recursive, Token-based |
| **Retriever** | Fetch relevant docs | Similarity, MMR, Hybrid |
| **Evaluation** | Test AI quality | Metrics, test cases, CI/CD |

---

## Building AI Agents

### Basic Agent Structure
```
Chat Trigger → AI Agent → Chat Response
                ├── Chat Model (OpenAI/Claude/etc.)
                ├── Tools (HTTP, Database, Code, etc.)
                └── Memory (Buffer/Vector)
```

### Agent Configuration

**1. Choose Chat Model**
```json
{
  "model": "gpt-4o-mini",
  "temperature": 0.7,
  "credentials": "openai-api"
}
```

**2. Add Tools** (one or more)
- **HTTP Request Tool**: Call REST APIs
- **Database Tool**: Query SQL/NoSQL
- **Code Tool**: Run custom JavaScript
- **Custom Tool**: Any n8n node as tool

**3. Configure Memory**
```json
{
  "memoryType": "windowBuffer",
  "windowSize": 10,
  "sessionId": "={{$json.sessionId}}"
}
```

### Agent vs Chain

| Aspect | Agent | Chain |
|--------|-------|-------|
| **Decision making** | Autonomous (chooses tools) | Fixed sequence |
| **Flexibility** | High | Low |
| **Use case** | Open-ended tasks | Deterministic workflows |
| **Complexity** | Higher | Lower |

**Use Agents for**: Chatbots, research assistants, multi-step reasoning
**Use Chains for**: Data extraction, classification, fixed pipelines

---

## RAG (Retrieval-Augmented Generation)

### RAG Pipeline
```
Document Loader → Text Splitter → Embeddings → Vector Store
                                                      ↓
User Query → Embeddings → Retriever → Relevant Context → LLM → Answer
```

### Implementation Steps

**1. Ingest Documents**
```javascript
// Document Loader options
- PDF: Extract text from PDFs
- Web: Scrape URLs (respect robots.txt)
- Text: Plain text files
- CSV/JSON: Structured data
- Notion/Google Docs: Connected services
```

**2. Split Text**
```json
{
  "chunkSize": 1000,
  "chunkOverlap": 200,
  "separators": ["\n\n", "\n", " ", ""]
}
```

**3. Generate Embeddings**
```json
{
  "model": "text-embedding-3-small",  // OpenAI
  // or "sentence-transformers/all-MiniLM-L6-v2" for local
}
```

**4. Store in Vector Database**
| Database | Best For | Setup |
|----------|----------|-------|
| Pinecone | Managed, serverless | API key |
| Qdrant | Self-hosted, fast | Docker |
| PGVector | PostgreSQL users | Extension |
| Chroma | Development, local | Simple |
| Weaviate | Hybrid search | Docker |

**5. Retrieve & Generate**
```json
{
  "topK": 5,
  "scoreThreshold": 0.7,
  "searchType": "similarity"  // or "mmr" for diversity
}
```

---

## Vector Databases Comparison

| Feature | Pinecone | Qdrant | PGVector | Chroma | Weaviate |
|---------|----------|--------|----------|--------|----------|
| **Managed** | ✅ | ✅ | ❌ | ❌ | ✅ |
| **Self-hosted** | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Hybrid search** | ✅ | ✅ | ❌ | ❌ | ✅ |
| **Filtering** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Multi-tenancy** | ✅ | ✅ | ❌ | ❌ | ✅ |
| **Cost** | $$$ | $$ | $ | Free | $$ |

---

## Memory Types

### Window Buffer Memory
```json
{
  "type": "windowBuffer",
  "windowSize": 10,  // Last 10 messages
  "sessionKey": "sessionId"
}
```
**Best for**: Short conversations, chatbots

### Conversation Summary Memory
```json
{
  "type": "conversationSummary",
  "llm": "gpt-4o-mini",  // Separate model for summarization
  "maxTokenLimit": 2000
}
```
**Best for**: Long conversations, cost optimization

### Vector Memory
```json
{
  "type": "vectorStore",
  "vectorStore": "pinecone",
  "namespace": "user-memories",
  "topK": 3
}
```
**Best for**: Long-term context, personalization

---

## Tools for AI Agents

### HTTP Request Tool
```json
{
  "name": "search-web",
  "description": "Search the web for current information",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {"type": "string", "description": "Search query"}
    },
    "required": ["query"]
  },
  "function": "httpRequestTool"
}
```

### Database Tool
```json
{
  "name": "query-database",
  "description": "Query the PostgreSQL database",
  "parameters": {
    "type": "object",
    "properties": {
      "sql": {"type": "string", "description": "SQL query"}
    },
    "required": ["sql"]
  }
}
```

### Code Tool (Custom Logic)
```javascript
// In Code Tool node
const { query } = $input.first().json;
// Custom logic here
return [{ json: { result: processedData } }];
```

### Human-in-the-Loop
```json
{
  "name": "request-approval",
  "description": "Ask human for approval before action",
  "parameters": {
    "type": "object",
    "properties": {
      "action": {"type": "string"},
      "details": {"type": "string"}
    }
  }
}
```
**Workflow**: Agent → Human approval node → Continue/Abort

---

## AI Transform Node

### Use Cases
- Data extraction from unstructured text
- Classification/categorization
- Summarization
- Translation
- Format conversion (JSON ↔ CSV, etc.)

### Configuration
```json
{
  "prompt": "Extract all email addresses from the text: {{ $json.text }}",
  "outputFormat": "json",
  "model": "gpt-4o-mini",
  "temperature": 0.1
}
```

### Example: Extract Structured Data
```json
{
  "prompt": "Parse this invoice and return JSON with: vendor, amount, date, items[]",
  "outputFormat": "json",
  "model": "gpt-4o-mini"
}
```

---

## Evaluation & Testing

### Why Evaluate?
- Catch regressions in prompts/models
- Measure quality objectively
- A/B test prompts
- CI/CD for AI workflows

### Evaluation Types

**1. Quick Evaluations (Development)**
```json
{
  "testCases": [
    {"input": "What's the weather?", "expected": "I need location"},
    {"input": "Book a flight", "expected": "Ask for dates/destination"}
  ],
  "metric": "exact_match"
}
```

**2. Metric-Based Evaluations (Production)**
```json
{
  "metrics": [
    "faithfulness",      // Answer grounded in context
    "answer_relevancy",  // Answer addresses question
    "context_precision", // Retrieved context is relevant
    "context_recall"     // All needed context retrieved
  ]
}
```

### Running Evaluations
```bash
# In n8n UI: Use Evaluation node
# Or CLI for CI/CD:
n8n evaluate --workflow=ai-agent --dataset=test-cases.json
```

---

## Common Patterns

### Pattern 1: Customer Support Bot
```
Webhook (chat) → AI Agent
    ├── Knowledge Base Tool (Vector Store)
    ├── Ticket Creation Tool (HTTP → Jira/Linear)
    └── Escalation Tool (Slack/Email)
→ Respond to Webhook
```

### Pattern 2: Document Q&A
```
Schedule → Document Loader (Google Drive)
    → Text Splitter → Embeddings → Vector Store (Pinecone)
    
Webhook (question) → Embeddings → Retriever → AI Agent → Answer
```

### Pattern 3: Data Extraction Pipeline
```
Webhook (PDF upload) → AI Transform (extract fields)
    → Validate/Set → Database (store structured data)
    → Slack/Email (notify)
```

### Pattern 4: Multi-Agent Workflow
```
Router Agent → [Specialist Agent 1] → [Specialist Agent 2] → Aggregator
    │              (Research)           (Analysis)          (Synthesis)
    └── Tools: Web Search, Database, Code
```

---

## Gateway Credits (No API Keys Needed)

Use n8n's built-in credits for:
- OpenAI models (GPT-4o, GPT-4o-mini)
- Anthropic (Claude)
- Google (Gemini)
- Embeddings
- Image generation

```json
{
  "useGatewayCredits": true,
  "model": "gpt-4o-mini"
}
```

---

## Best Practices

### ✅ Do
- Start with simple chains before agents
- Use `temperature: 0.1` for extraction/classification
- Use `temperature: 0.7` for creative tasks
- Implement human-in-the-loop for critical actions
- Test with evaluation datasets
- Monitor token usage and costs
- Use vector memory for long-term context
- Chunk documents appropriately (1000 tokens, 200 overlap)

### ❌ Don't
- Put secrets in prompts
- Skip evaluation for production agents
- Use agents for simple deterministic tasks
- Ignore rate limits (implement retry logic)
- Use large context windows unnecessarily
- Forget to handle tool failures gracefully

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Agent loops infinitely | Add max iterations, better tool descriptions |
| Hallucinations | Lower temperature, add RAG, improve prompts |
| Tool not called | Check tool schema, description clarity |
| Memory not working | Verify sessionId, check memory type |
| Slow responses | Use smaller model, optimize prompts, cache |
| Vector search irrelevant | Adjust chunk size, try MMR, check embeddings |

---

## Cost Optimization

1. **Model selection**: gpt-4o-mini for most tasks, gpt-4o for complex reasoning
2. **Temperature**: Lower = more deterministic, fewer retries
3. **Token limits**: Set `maxTokens` to prevent runaway generations
4. **Caching**: Cache embeddings, reuse vector store
5. **Gateway credits**: Use for variable workloads
6. **Batch embeddings**: Process documents in batches

---

## Integration with Other Skills

- **n8n-code-javascript** - Custom Code tools, data processing
- **n8n-workflow-patterns** - AI agent workflow patterns
- **n8n-node-configuration** - Configure AI nodes correctly
- **n8n-validation-expert** - Validate AI workflow configurations
- **n8n-mcp-integration** - Connect external MCP servers
- **n8n-testing-evaluation** - Test and evaluate AI workflows

---

## Documentation Links

- AI Integration: https://docs.n8n.io/build/integrate-ai/
- AI Components: https://docs.n8n.io/build/integrate-ai/understand-ai-components/
- LangChain in n8n: https://docs.n8n.io/build/integrate-ai/langchain-in-n8n/
- RAG: https://docs.n8n.io/build/integrate-ai/understand-ai-components/store-and-search-data-with-vectors/
- Evaluation: https://docs.n8n.io/build/integrate-ai/test-and-improve-ai-workflows/
- AI Examples: https://docs.n8n.io/build/integrate-ai/ai-examples/