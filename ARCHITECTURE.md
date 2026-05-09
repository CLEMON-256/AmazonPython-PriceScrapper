# Amazon Price Agent - Architecture Diagram

## System Architecture

```mermaid
graph TB
    subgraph "External Services"
        AMAZON[Amazon Websites]
        OPENAI[OpenAI API<br/>Embeddings & LLM]
        PROXY[Thordata Proxy]
    end

    subgraph "Application Layer"
        STREAMLIT[Streamlit UI<br/>Port 8501]
        API[FastAPI API<br/>Port 8000]
        INNGEST[Inngest<br/>Port 8288<br/>Event Orchestration]
    end

    subgraph "Core Functions"
        SCRAPE_FN[Scrape Product Function]
        QUERY_FN[Query Products Function]
        AGENT[LangChain Agent]
    end

    subgraph "Services"
        SCRAPER[Amazon Scraper]
        DB[(MongoDB<br/>Product & Price Data)]
        VECTOR_DB[(Qdrant<br/>Vector Embeddings)]
    end

    %% User interactions
    STREAMLIT -->|User queries| INNGEST
    STREAMLIT -->|Display data| DB
    
    %% Event flow
    INNGEST -->|Triggers| SCRAPE_FN
    INNGEST -->|Triggers| QUERY_FN
    API -->|Handles| INNGEST
    
    %% Scraping flow
    SCRAPE_FN -->|1. Scrape| SCRAPER
    SCRAPER -->|Via proxy| PROXY
    PROXY -->|Fetch| AMAZON
    SCRAPE_FN -->|2. Store| DB
    SCRAPE_FN -->|3. Embed| VECTOR_DB
    
    %% Query flow
    QUERY_FN -->|1. Search| VECTOR_DB
    QUERY_FN -->|2. Get details| DB
    QUERY_FN -->|3. Generate| OPENAI
    
    %% Agent flow
    AGENT -->|Uses tools| SCRAPER
    AGENT -->|Uses tools| DB
    AGENT -->|Uses tools| VECTOR_DB
    AGENT -->|LLM calls| OPENAI
    
    %% Embeddings
    SCRAPE_FN -.->|Create embeddings| OPENAI
    QUERY_FN -.->|Create embeddings| OPENAI

    style AMAZON fill:#ff9900
    style OPENAI fill:#10a37f
    style PROXY fill:#4a90e2
    style API fill:#009688
    style INNGEST fill:#6366f1
    style STREAMLIT fill:#ff4b4b
    style DB fill:#47a248
    style VECTOR_DB fill:#00a8ff
    style AGENT fill:#ff6b6b
    style SCRAPER fill:#ffa726
```

## Data Flow Diagrams

### Product Scraping Flow

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Inngest
    participant ScrapeFn
    participant Scraper
    participant Amazon
    participant MongoDB
    participant Qdrant
    participant OpenAI

    User->>UI: Enter ASIN + Country
    UI->>Inngest: Send scrape event
    Inngest->>ScrapeFn: Trigger
    
    ScrapeFn->>Scraper: Scrape product
    Scraper->>Amazon: HTTP Request
    Amazon-->>Scraper: HTML
    Scraper-->>ScrapeFn: Product data
    
    ScrapeFn->>MongoDB: Store product
    ScrapeFn->>OpenAI: Create embedding
    OpenAI-->>ScrapeFn: Vector
    ScrapeFn->>Qdrant: Store vector
    
    ScrapeFn-->>UI: Success
    UI-->>User: Display result
```

### Product Query Flow

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Inngest
    participant QueryFn
    participant Qdrant
    participant MongoDB
    participant OpenAI

    User->>UI: Ask question
    UI->>Inngest: Send query event
    Inngest->>QueryFn: Trigger
    
    QueryFn->>OpenAI: Embed question
    OpenAI-->>QueryFn: Query vector
    QueryFn->>Qdrant: Vector search
    Qdrant-->>QueryFn: Matching products
    
    QueryFn->>MongoDB: Get details & history
    MongoDB-->>QueryFn: Product data
    
    QueryFn->>OpenAI: Generate answer
    OpenAI-->>QueryFn: LLM response
    QueryFn-->>UI: Answer
    UI-->>User: Display answer
```

## Key Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **UI** | Streamlit | Web interface for users |
| **API** | FastAPI | REST API and Inngest endpoints |
| **Orchestration** | Inngest | Event-driven function execution |
| **Scraper** | BeautifulSoup | Extract product data from Amazon |
| **Database** | MongoDB | Store products and price history |
| **Vector DB** | Qdrant | Store product embeddings for search |
| **LLM** | OpenAI | Generate embeddings and answers |
| **Agent** | LangChain | Intelligent tool orchestration |

## Technology Stack

- **Backend**: Python 3.13, FastAPI, Uvicorn
- **Event System**: Inngest
- **Databases**: MongoDB, Qdrant
- **AI/ML**: OpenAI (embeddings + LLM), LangChain
- **UI**: Streamlit
- **Scraping**: BeautifulSoup4, Thordata Proxy
