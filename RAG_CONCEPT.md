# RAG Concept Diagram

Below is a conceptual diagram of the RAG (Retrieval-Augmented Generation) pipeline implemented in Dify, visualized using Mermaid.

```mermaid
flowchart TD
    subgraph Data_Processing [Data Processing Pipeline (数据处理流程)]
        RawFile[Raw File / Data] --> Extractor[Extractor<br/>(PDF, HTML, Text, etc.)]
        Extractor --> Cleaner[Cleaner<br/>(Whitespace, Unicode)]
        Cleaner --> Splitter[Splitter<br/>(Chunking)]
        
        Splitter --> IndexingChoice{Index Mode}
        IndexingChoice -->|Paragraph| ParagraphProc[Paragraph Processor]
        IndexingChoice -->|Parent-Child| ParentChildProc[Parent-Child Processor]
        IndexingChoice -->|QA| QAProc[QA Processor]
        
        ParagraphProc --> Embed[Embedding Model]
        ParentChildProc --> Embed
        QAProc --> Embed
        
        Embed --> VectorDB[(Vector Database)]
        Splitter --> KeywordTable[(Keyword Table<br/>Jieba etc.)]
    end

    subgraph Retrieval_Process [Retrieval Process (检索流程)]
        Query[User Query] --> Retrieval[Retrieval Service]
        Retrieval --> SearchMode{Search Mode}
        
        SearchMode -->|Semantic| VectorSearch[Vector Search]
        SearchMode -->|Keyword| KeywordSearch[Keyword Search]
        SearchMode -->|FullText| FullTextSearch[Full Text Search]
        SearchMode -->|Hybrid| HybridSearch[Hybrid Search]
        
        VectorSearch --> VectorDB
        KeywordSearch --> KeywordTable
        FullTextSearch --> VectorDB
        
        VectorDB --> Results[Raw Results]
        KeywordTable --> Results
        
        Results --> RerankCheck{Rerank Enabled?}
        RerankCheck -->|Yes| Rerank[Rerank Model]
        RerankCheck -->|No| PostProc
        
        Rerank --> PostProc[Data Post Processor]
        PostProc --> Context[Context]
        Context --> LLM[LLM Generation]
    end

    style RawFile fill:#f9f,stroke:#333,stroke-width:2px
    style VectorDB fill:#bbf,stroke:#333,stroke-width:2px
    style KeywordTable fill:#bbf,stroke:#333,stroke-width:2px
    style LLM fill:#ff9,stroke:#333,stroke-width:2px
```

## Key Components

- **Extractor**: Responsible for extracting text from various file formats.
- **Cleaner**: Cleans the text (removes extra whitespace, handles encoding).
- **Splitter**: Splits text into chunks.
- **Index Processor**: Handles different indexing strategies (Paragraph, Parent-Child, QA).
- **Retrieval Service**: Manages the retrieval logic (Semantic, Keyword, Hybrid).
- **Rerank**: Optional step to re-rank results using a dedicated model.
- **Data Post Processor**: Final processing of retrieved segments before sending to LLM.
