# 🤖 Agentic AI Crash Course with LangChain

> A practical, engineering-focused learning repository covering
> **Generative AI, LLMs, LangChain, Tool Calling, ReAct Agents, RAG,
> Vector Databases, Multimodal AI, Memory, and LangGraph**.

This README is based on the accompanying **Agentic AI Crash Course using
LangChain --- Complete Handbook**, which organizes the material into
eight modules and two capstone projects.

------------------------------------------------------------------------

## 📚 What This Repository Covers

The course takes a progression from fundamental AI/LLM concepts to
production-oriented agentic applications:

``` text
Artificial Intelligence
        ↓
Machine Learning
        ↓
Deep Learning
        ↓
Generative AI
        ↓
Large Language Models
        ↓
LangChain
        ↓
Tool Calling
        ↓
ReAct Agents
        ↓
RAG + Vector Databases
        ↓
Multimodal AI
        ↓
LangGraph
        ↓
Production Agentic AI
```

The handbook specifically covers LangChain components such as **LCEL,
chains, output parsers, memory, tool calling, ReAct agents, vector
databases, chunking and embeddings**, followed by two end-to-end
capstone projects.

------------------------------------------------------------------------

# 🎯 Learning Objectives

By completing this project/course, you should understand how to:

-   Explain the AI → ML → DL → GenAI → Agentic AI hierarchy
-   Understand how Transformer-based LLMs generate text
-   Work with tokens, temperature, Top-K, Top-P and context windows
-   Build reproducible Python AI environments using `uv`
-   Use LangChain chat models, messages and prompt templates
-   Create structured outputs using Pydantic
-   Build LCEL pipelines
-   Implement conversational memory
-   Create custom tools with LangChain
-   Understand tool calling and the ReAct pattern
-   Build RAG pipelines
-   Create embeddings and perform similarity search
-   Work with ChromaDB vector stores
-   Build multimodal shopping agents
-   Build enterprise multi-source RAG systems
-   Understand when to use LangGraph instead of simpler LangChain
    workflows
-   Evaluate, deploy and present AI engineering projects

------------------------------------------------------------------------

# 🧠 Core Concepts

## 1. Agentic AI

Agentic AI goes beyond single-turn text generation.

An agent can:

1.  Understand a goal
2.  Decide what information or action is required
3.  Select and call tools
4.  Observe tool results
5.  Continue reasoning
6.  Produce the final answer

``` text
User Goal
   ↓
   LLM
   ↓
Decide Action
   ↓
Tool Call
   ↓
Observation
   ↓
Need More Information?
  ↙              ↘
 Yes              No
  ↓                ↓
Another Tool    Final Answer
```

The handbook distinguishes this from deterministic workflows, where the
sequence of steps is hardcoded.

------------------------------------------------------------------------

# 🔗 LangChain

LangChain acts as an abstraction and orchestration layer for LLM
applications.

It helps connect:

``` text
                 LangChain
                     │
      ┌──────────────┼──────────────┐
      ↓              ↓              ↓
     LLM           Tools           RAG
      ↓              ↓              ↓
 Prompts         APIs/Functions   Vector DB
      ↓              ↓              ↓
 Output Parser   External Data   Retrieved Context
```

Important LangChain concepts covered:

-   Chat models
-   `SystemMessage`
-   `HumanMessage`
-   `AIMessage`
-   `ToolMessage`
-   Prompt templates
-   Output parsers
-   LCEL
-   Conversation history
-   Tool calling
-   Agents

------------------------------------------------------------------------

# ⚡ LCEL

**LangChain Expression Language (LCEL)** provides a declarative way to
compose components.

A basic pipeline looks like:

``` text
Prompt → Model → Parser
```

Conceptually:

``` python
chain = prompt | model | parser
```

LCEL supports features such as streaming, asynchronous execution,
parallelization and tracing.

------------------------------------------------------------------------

# 🛠️ Tools & Tool Calling

Tools are executable functions that an LLM can invoke when it needs an
external capability.

Example tools from the handbook include:

``` text
calculate_emi()
query_stock_price()
search_products()
place_order()
```

Conceptual architecture:

``` text
User
 ↓
LLM
 ↓
Choose Tool
 ↓
Tool Execution
 ↓
Observation
 ↓
LLM
 ↓
Final Response
```

This is the foundation for practical AI agents that can perform actions
instead of only generating text.

------------------------------------------------------------------------

# 🔄 ReAct Agents

ReAct means **Reasoning + Acting**.

The execution cycle is:

``` text
1. Thought
   ↓
2. Action
   ↓
3. Action Input
   ↓
4. Observation
   ↓
5. Next Thought
   ↓
6. Final Answer
```

For example:

``` text
User:
Calculate my EMI using today's stock information.

Agent:
  → Query stock tool
  → Receive stock price
  → Calculate required values
  → Return final answer
```

------------------------------------------------------------------------

# 📚 RAG --- Retrieval-Augmented Generation

RAG allows an LLM to answer using external knowledge.

It is especially useful when the model needs access to:

-   Private company information
-   Internal documentation
-   PDFs
-   CSV files
-   Databases
-   Policies
-   Frequently changing knowledge

## RAG Architecture

``` text
             Documents
                 ↓
              Loading
                 ↓
              Chunking
                 ↓
             Embeddings
                 ↓
          Vector Database
                 ↓
        ┌────────────────┐
        │ User Question  │
        └───────┬────────┘
                ↓
             Embedding
                ↓
          Similarity Search
                ↓
        Relevant Documents
                ↓
               LLM
                ↓
             Answer
```

The handbook describes RAG as a solution for three major LLM
limitations:

-   Hallucinations
-   Knowledge cutoff
-   Lack of access to proprietary/private data

------------------------------------------------------------------------

# 🧮 Embeddings & Vectors

Embeddings convert text into numerical vectors representing semantic
meaning.

The handbook uses:

``` text
sentence-transformers/all-MiniLM-L6-v2
```

with a **384-dimensional vector space**.

Conceptually:

``` text
"How do I activate roaming?"
             ↓
       Embedding Model
             ↓
[0.12, -0.45, 0.87, ...]
```

Semantically similar text produces vectors that are close in vector
space.

Similarity can be measured using cosine similarity.

------------------------------------------------------------------------

# 🗄️ Vector Database

The handbook uses **ChromaDB** for vector storage and similarity search.

``` text
Documents
   ↓
Embeddings
   ↓
ChromaDB
   ↓
Similarity Search
   ↓
Top-K Relevant Chunks
   ↓
LLM
```

The example implementation uses a persistent local ChromaDB store and
Sentence Transformer embeddings.

------------------------------------------------------------------------

# ✂️ Chunking Strategies

The course covers multiple chunking strategies:

  --------------------------------------------------------------------------------
  Strategy                         Main idea               Best suited for
  -------------------------------- ----------------------- -----------------------
  CharacterTextSplitter            Fixed character sizes   Simple benchmarking

  RecursiveCharacterTextSplitter   Hierarchical separators General documents and
                                                           technical manuals

  Semantic Chunking                Splits based on         Topic-heavy documents
                                   semantic changes        

  Document-Aware Splitters         Uses document structure Markdown, HTML and code
  --------------------------------------------------------------------------------

Chunking matters because:

-   Very small chunks can lose context
-   Very large chunks can reduce retrieval precision

------------------------------------------------------------------------

# 🧠 Memory

LLM APIs are generally stateless, so conversation history must be
explicitly managed.

The handbook demonstrates:

``` python
ChatMessageHistory
RunnableWithMessageHistory
```

Conceptually:

``` text
User Message
     ↓
Conversation History
     ↓
LLM
     ↓
AI Response
     ↓
Conversation History
```

Memory allows an agent to maintain context across multiple turns.

------------------------------------------------------------------------

# 👁️ Multimodal AI

The first capstone demonstrates multimodal processing.

Users can:

-   Enter text queries
-   Upload product images
-   Analyze visual attributes
-   Search for similar products
-   Compare products
-   Place orders

Architecture:

``` text
                 User
                /    \
             Text    Image
               ↓       ↓
              ┌─────────┐
              │  Agent  │
              └────┬────┘
                   ↓
            Product Tools
             /          \
        Search         Order
          ↓              ↓
       Catalog        Database
```

The handbook uses a vision-capable Gemini model to analyze uploaded
product images and turn visual information into search-friendly
attributes.

------------------------------------------------------------------------

# 🏗️ Capstone Project 1 --- Multi-Modal Shopping Agent

## Amazon Rufus-Style Shopping Assistant

This project demonstrates conversational commerce.

### Features

-   🔎 Text-based product search
-   📷 Image-based product search
-   🤖 Multimodal vision analysis
-   💰 Budget-aware product search
-   📊 Product comparison
-   📦 Product specification retrieval
-   🛒 Order placement
-   💬 Conversational memory
-   🖥️ Streamlit UI

### Main tools

``` text
Python
LangChain
Groq
Gemini Vision
Streamlit
Tool Calling
AgentExecutor
```

### Flow

``` text
User
 ↓
Text / Product Image
 ↓
Vision Model (if image)
 ↓
Shopping Agent
 ↓
Search Products Tool
 ↓
Product Catalog
 ↓
Product Comparison
 ↓
Place Order Tool
 ↓
Order Confirmation
```

------------------------------------------------------------------------

# 📡 Capstone Project 2 --- Enterprise Telecom Support RAG

This project demonstrates a **multi-source enterprise RAG system**.

The knowledge base combines:

``` text
CSV FAQs
   +
SQLite CRM / Support Tickets
   +
PDF Security Policies
   ↓
Unified Documents
   ↓
Chunking
   ↓
Embeddings
   ↓
ChromaDB
   ↓
Retriever
   ↓
Groq LLM
   ↓
Grounded Answer
```

### Example questions

``` text
How do I check my current balance?

How can I prevent SIM swap fraud?

Why is my 5G internet slow?

What is the price of the 5G Unlimited plan?
```

### Key design principle

The RAG prompt instructs the assistant to answer using only the
retrieved context and identify the source type.

------------------------------------------------------------------------

# 🧩 Technology Stack

``` text
                    ┌────────────────────┐
                    │       User         │
                    └─────────┬──────────┘
                              ↓
                    ┌────────────────────┐
                    │ Streamlit / Client │
                    └─────────┬──────────┘
                              ↓
                    ┌────────────────────┐
                    │     LangChain      │
                    └─────────┬──────────┘
                              ↓
                ┌─────────────┴─────────────┐
                ↓                           ↓
           Agent / RAG                   Memory
                ↓
       ┌────────┴────────┐
       ↓                 ↓
    Tools              Retrieval
                           ↓
                       ChromaDB
                           ↓
                       Embeddings
                           ↓
                         LLM
                    ┌──────┴──────┐
                    ↓             ↓
                  Groq         Gemini
```

------------------------------------------------------------------------

# 📦 Development Environment

The course uses `uv` for fast Python environment and dependency
management.

## Install uv

### Windows

``` powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### macOS / Linux

``` bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Create the project

``` bash
mkdir agentic_ai_workspace
cd agentic_ai_workspace

uv venv .venv
```

### Activate --- Windows

``` powershell
.venv\Scripts\activate
```

### Activate --- macOS/Linux

``` bash
source .venv/bin/activate
```

------------------------------------------------------------------------

# 📥 Dependencies

Core dependencies used by the handbook include:

``` text
langchain
langchain-core
langchain-community
langchain-groq
langchain-google-genai
chromadb
sentence-transformers
pandas
pypdf
sqlite3-api
streamlit
python-dotenv
pydantic
pillow
```

Install them with:

``` bash
uv pip install -r requirements.txt
```

------------------------------------------------------------------------

# 🔐 Environment Variables

Create a `.env` file:

``` env
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
```

Never commit API keys to GitHub.

Add:

``` text
.env
```

to `.gitignore`.

------------------------------------------------------------------------

# 📁 Suggested Repository Structure

``` text
agentic-ai/
│
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
│
├── foundations/
│   ├── llm_basics.py
│   ├── prompts.py
│   └── structured_output.py
│
├── langchain/
│   ├── models.py
│   ├── prompts.py
│   ├── parsers.py
│   ├── lcel.py
│   └── memory.py
│
├── agents/
│   ├── tools.py
│   ├── react_agent.py
│   └── agent_executor.py
│
├── rag/
│   ├── ingest.py
│   ├── embeddings.py
│   ├── vectorstore.py
│   └── rag_pipeline.py
│
├── shopping_agent/
│   ├── shopping_agent_backend.py
│   ├── vision_helper.py
│   └── shopping_app.py
│
├── telecom_rag/
│   ├── ingest_telecom_data.py
│   ├── rag_pipeline.py
│   └── telecom_app.py
│
└── data/
    ├── products/
    ├── telecom/
    └── documents/
```

------------------------------------------------------------------------

# 🚀 Running the Applications

## Shopping Agent

``` bash
streamlit run shopping_app.py
```

## Telecom RAG Assistant

First build the vector database:

``` bash
python ingest_telecom_data.py
```

Then start the application:

``` bash
streamlit run telecom_app.py
```

------------------------------------------------------------------------

# 🧭 LangChain → LangGraph

For simple applications, LangChain chains and single agent loops may be
enough.

For complex production systems, the handbook recommends moving toward
LangGraph when you need:

-   Cyclic workflows
-   Explicit state
-   Conditional transitions
-   Multi-agent systems
-   Human-in-the-loop approval
-   Persistence
-   Checkpointing
-   Auditing
-   Complex orchestration

``` text
Simple Application
       ↓
    LangChain
       ↓
Complex Stateful Agent
       ↓
    LangGraph
```

------------------------------------------------------------------------

# 🆚 Workflow vs Agent

  Workflow                       Agent
  ------------------------------ ---------------------------
  Fixed execution path           Dynamic execution path
  Steps predefined               LLM decides next action
  Predictable                    Adaptive
  Easier to debug                More complex
  Good for deterministic tasks   Good for open-ended goals

Example workflow:

``` text
Summarize → Translate → Save
```

Example agent:

``` text
Goal
 ↓
LLM decides what to do
 ↓
Tool
 ↓
Observe
 ↓
Decide next action
 ↓
Tool / Final Answer
```

------------------------------------------------------------------------

# 🧪 Production & Evaluation Mindset

An AI project should go beyond a notebook.

The handbook recommends:

-   Interactive UI
-   Persistent storage
-   Error handling
-   Clean GitHub repository
-   Architecture diagrams
-   Mock datasets
-   Step-by-step setup instructions
-   Demo videos
-   LinkedIn project breakdowns

For RAG/agent systems, also consider:

``` text
Correctness
Retrieval Quality
Latency
Cost
Tool Reliability
Hallucination Rate
Observability
Security
```

------------------------------------------------------------------------

# 🗺️ Learning Roadmap

``` text
                    AI Engineer Roadmap

                         Python
                           ↓
                  ML / DL Fundamentals
                           ↓
                    GenAI Fundamentals
                           ↓
                       LLMs
                           ↓
                  Prompt Engineering
                           ↓
                      LangChain
                           ↓
                   Structured Output
                           ↓
                       RAG
                           ↓
                 Embeddings + Vector DB
                           ↓
                    Tool Calling
                           ↓
                    ReAct Agents
                           ↓
                  Multimodal Agents
                           ↓
                      LangGraph
                           ↓
                Evaluation & Observability
                           ↓
                 Production Deployment
```

------------------------------------------------------------------------

# 💼 Portfolio Projects

The two capstones provide strong portfolio directions:

### 1. Multi-Modal Shopping Agent

Demonstrates:

``` text
LLM
+ Vision
+ Agents
+ Tool Calling
+ Memory
+ Product Search
+ Order Automation
```

### 2. Enterprise Telecom RAG

Demonstrates:

``` text
RAG
+ Embeddings
+ Vector Database
+ Multi-source Data
+ SQL
+ PDFs
+ Grounded Generation
+ Streamlit
```

These projects are useful for demonstrating practical **AI Engineering /
Generative AI / Agentic AI** skills.

------------------------------------------------------------------------

# 🔑 Key Takeaways

``` text
LLM
= Reasoning & generation engine

LangChain
= LLM application framework

LCEL
= Compose LangChain components

Tool
= External capability available to the agent

Agent
= LLM-driven dynamic decision maker

ReAct
= Reasoning + Acting loop

RAG
= Retrieve knowledge before generation

Embedding
= Numerical representation of semantic meaning

Vector Database
= Store + search embeddings

Memory
= Preserve conversational state

Multimodal AI
= Work across text, images and other modalities

LangGraph
= Stateful/cyclic agent orchestration
```

------------------------------------------------------------------------

# ⭐ Final Architecture

A production-oriented agentic AI system can combine all of these ideas:

``` text
                         USER
                           │
                           ↓
                    ┌─────────────┐
                    │   Frontend  │
                    │ Streamlit / │
                    │ Web / App   │
                    └──────┬──────┘
                           ↓
                    ┌─────────────┐
                    │   FastAPI   │
                    └──────┬──────┘
                           ↓
                    ┌─────────────┐
                    │ LangGraph / │
                    │  LangChain  │
                    └──────┬──────┘
                           ↓
                 ┌─────────┴─────────┐
                 ↓                   ↓
              Memory               Agent
                                     │
                     ┌───────────────┼──────────────┐
                     ↓               ↓              ↓
                   Tools            RAG          Multimodal
                     ↓               ↓              ↓
                  APIs/DB       Vector DB        Vision LLM
                                     ↓
                                 Embeddings
                                     ↓
                                    LLM
                              ┌──────┴──────┐
                              ↓             ↓
                            Groq          Gemini
```

------------------------------------------------------------------------

## 📖 Source

This repository README is derived from the **Agentic AI Crash Course
using LangChain --- Complete Handbook**, covering the course's eight
modules, LangChain architecture, agent/tool calling, RAG/ChromaDB, two
capstone projects, LangGraph transition, and AI engineering career
guidance.

------------------------------------------------------------------------

## 👨‍💻 Goal

Build **real, deployable AI systems**, not just isolated LLM demos.

> **Learn → Build → Evaluate → Deploy → Document → Showcase**
