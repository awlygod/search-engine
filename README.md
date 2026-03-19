# Search Engine RAG System  
**AI-Powered Conversational Research Copilot**  

### Overview
An intelligent, multi-source Retrieval-Augmented Generation (RAG) search assistant that combines academic papers, encyclopedic knowledge, and real-time web search into a natural-language conversational interface.

### Key Features
- **Multi-source knowledge retrieval** from three high-quality external APIs:
  - **ArXiv** — latest research papers & preprints
  - **Wikipedia** — structured, factual summaries
  - **DuckDuckGo** — general web & current information
- **Intelligent query routing** — automatically selects the most relevant tool(s) per question
- **Multi-turn conversation memory** — maintains context across follow-up questions
- **Fast inference** with Groq-powered LLaMA-3 (8B) model
- **Real-time token streaming** for smooth, responsive chat experience
- **Source attribution & citations** — every answer links back to original retrieved content for transparency and trust
- **Clean, interactive UI** built with Streamlit

### Tech Stack
- **LLM**          : Groq (LLaMA-3 8B)
- **Orchestration** : LangChain (agents, tools, memory, chains)
- **Frontend**      : Streamlit
- **Search APIs**   : Arxiv, Wikipedia, DuckDuckGo Search

### What users can do
Ask natural questions like:  
- "What's the latest on quantum error correction?"  
- "Compare transformer attention mechanisms vs Mamba"  
- "Who won the Nobel Prize in Physics in 2024?"  
- "Follow-up: can you explain the key equation from that paper?"

The system decides which source(s) to query, retrieves relevant content, and generates grounded, up-to-date answers with clear citations.

### Goals achieved
- Demonstrated practical agentic RAG design patterns  
- Improved response quality through intelligent tool selection  
- Increased user trust via transparent source linking  
- Created a fast, production-like chat experience with Groq + streaming

Built as a personal/portfolio project — June 2025.

Feel free to ⭐ the repo or fork it!
