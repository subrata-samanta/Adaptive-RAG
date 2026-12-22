# Adaptive RAG with LangGraph: query routing, grading and self-correction

A notebook that builds an adaptive retrieval-augmented generation (RAG) agent. It sends each question either to a Chroma vector store or to Tavily web search, grades the retrieved documents, checks the answer against its sources, and rewrites the question when the results fall short. Runs on Groq-hosted models and free Hugging Face embeddings.

![System Architecture](https://github.com/subrata-samanta/Adaptive-RAG/blob/058d270ce58d0f96f190c9f490b0082ad9404057/system_architecture.png)

## 🌟 Overview

This Context-Aware Information Retrieval and Generation (CAIRG) system represents an advanced approach to knowledge access that dynamically routes user queries to optimal information sources. By combining domain-specific knowledge with external search capabilities, the system delivers accurate, comprehensive answers while maintaining factual integrity through multiple verification stages.

## ✨ Key Features

- **🔍 Intelligent Query Dispatch**: Automatically determines the best information source based on query content
- **🔄 Multi-tier Verification Pipeline**: Multiple validation steps ensure accurate, relevant responses
- **📈 Self-Enhancement Capabilities**: Reformulates queries when initial results are inadequate
- **📊 Comprehensive Quality Control**: Validates both content relevance and answer accuracy
- **🔀 Dynamic Process Orchestration**: Adapts workflow paths based on content quality assessments

## 🛠️ System Architecture

The system builds upon LangGraph to orchestrate a sophisticated decision flow:

1. **Intent Analysis**: Routes questions to appropriate information sources
2. **Data Acquisition**: Fetches relevant data from knowledge base or web
3. **Relevance Verification**: Ensures retrieved information relates to the query
4. **Answer Synthesis**: Produces comprehensive answers from validated sources
5. **Quality Assurance**: Confirms response accuracy and completeness

## 📋 Components

### Domain Knowledge Repository

A specialized vector-based knowledge index containing:
- Technical blog posts on AI topics
- Semantically chunked for context preservation
- Embedded using high-quality vector representations

### Core Processing Units

- **Query Director**: Routes questions based on content analysis
- **Content Validator**: Filters information for relevance
- **Answer Synthesizer**: Creates comprehensive responses
- **Accuracy Validator**: Verifies factual correctness
- **Query Enhancer**: Reformulates questions for better retrieval

### External Knowledge Integration

- Seamless integration with web search APIs
- Real-time information for current events and external knowledge

## 🚀 Getting Started

### Prerequisites

```bash
# Clone this repository
git clone https://github.com/subrata-samanta/Adaptive-RAG.git

# Navigate to project directory
cd Adaptive-RAG

# Install dependencies
pip install -r requirements.txt
```

### Environment Setup

Copy `.env.example` to `.env` and fill in your keys:

```bash
GROQ_API_KEY=        # required, https://console.groq.com/keys
TAVILY_API_KEY=      # required, https://app.tavily.com/
LANGCHAIN_API_KEY=   # optional, turns on LangSmith tracing
```

Then open `Adaptive_Rag_Agent.ipynb` in Jupyter and run the cells in order.

## Related projects

- [Self-Healing-RAG](https://github.com/subrata-samanta/Self-Healing-RAG): corrective RAG with HyDE, reranking and web-search fallback
- [RL-Self-Improving-RAG](https://github.com/subrata-samanta/RL-Self-Improving-RAG): RAG with a document ranker trained by policy gradients
- [Hybrid-Graph-RAG-Financial-Analyser](https://github.com/subrata-samanta/Hybrid-Graph-RAG-Financial-Analyser): Neo4j knowledge graph plus vector search over an annual report
