# BBKBase System Architecture

## Complete Data Processing Workflow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           BBKBase Knowledge Graph System                        │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Data Sources  │    │  Data Cleaning  │    │ Entity Extraction│    │ Knowledge Graph │
│                 │    │                 │    │                 │    │                 │
│ • Wikipedia     │───▶│ • Text          │───▶│ • Characters    │───▶│ • Neo4j         │
│ • Movie Pages   │    │   Normalization │    │ • Events        │    │ • Relationships │
│ • TV Show Pages │    │ • Chunking      │    │ • Objects       │    │ • Properties    │
│ • Actor Pages   │    │ • Preprocessing │    │ • Locations     │    │ • Queries       │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │                       │
         ▼                       ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ scraped_data/   │    │ cleaned_data/   │    │ Entity_json/    │    │ RAG Queries     │
│ • Raw HTML      │    │ • Clean Text    │    │ • Character     │    │ • Natural       │
│ • Text Content  │    │ • Chunks        │    │   Data          │    │   Language      │
│ • Links         │    │ • Normalized    │    │ • Event Data    │    │ • Cypher        │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │ Data Processing │    │ Data Processing │
                       │                 │    │                 │
                       │ • Merging      │    │ • Deduplication │
                       │ • Consolidation│    │ • LLM-based     │
                       │ • JSON Merge   │    │   Semantic      │
                       └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │ Merged_Entity_  │    │ Deduped_Entity_ │
                       │ json/           │    │ json/           │
                       │ • Combined      │    │ • Clean         │
                       │   Entities      │    │   Entities      │
                       │ • All Sources   │    │ • No Duplicates │
                       └─────────────────┘    └─────────────────┘
```

## System Components

### 1. Data Collection Layer
```
┌─────────────────────────────────────────────────────────────────┐
│                        Data Collection                          │
├─────────────────────────────────────────────────────────────────┤
│ • data_scraping.ipynb                                          │
│ • wikipedia_scraping.ipynb                                      │
│ • Wikipedia API Integration                                     │
│ • BeautifulSoup HTML Parsing                                   │
│ • Multi-level Link Following                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Data Processing Layer
```
┌─────────────────────────────────────────────────────────────────┐
│                      Data Processing                            │
├─────────────────────────────────────────────────────────────────┤
│ • cleaning_splitting.ipynb                                     │
│ • Text Normalization                                           │
│ • Chunking (4000-8000 tokens)                                  │
│ • HTML/URL Removal                                              │
│ • Encoding Standardization                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Entity Extraction Layer
```
┌─────────────────────────────────────────────────────────────────┐
│                    Entity Extraction                           │
├─────────────────────────────────────────────────────────────────┤
│ • process_data1.ipynb (Non-chunked)                           │
│ • process_data2.ipynb (Chunked)                                │
│ • process_data3.ipynb (Events)                                 │
│ • GPT-3.5-turbo-16k Integration                               │
│ • LangChain Structured Output                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4. Data Consolidation Layer
```
┌─────────────────────────────────────────────────────────────────┐
│                   Data Consolidation                           │
├─────────────────────────────────────────────────────────────────┤
│ • merge_entity.ipynb                                           │
│ • deduping_entity.ipynb                                        │
│ • Multiple Deduplication Strategies                            │
│ • LLM-based Semantic Merging                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 5. Knowledge Graph Layer
```
┌─────────────────────────────────────────────────────────────────┐
│                    Knowledge Graph                              │
├─────────────────────────────────────────────────────────────────┤
│ • Integrated_MoviesKG.ipynb                                   │
│ • Neo4j Database                                               │
│ • Custom Graph Entities (Node, Relationship, Property)         │
│ • LangChain Graph Integration                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 6. Query & Analysis Layer
```
┌─────────────────────────────────────────────────────────────────┐
│                    Query & Analysis                           │
├─────────────────────────────────────────────────────────────────┤
│ • rag_example.ipynb                                            │
│ • Natural Language Queries                                     │
│ • Cypher Query Generation                                      │
│ • RAG (Retrieval-Augmented Generation)                        │
└─────────────────────────────────────────────────────────────────┘
```

## Service Architecture

### Core Services
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ TextCleaning    │    │ TextEmbedding   │    │ Clustering      │
│ Service         │    │ Service         │    │ Service         │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ • NLTK          │    │ • Vector        │    │ • sklearn       │
│ • Stopwords     │    │   Models        │    │ • Clustering    │
│ • Tokenization  │    │ • Embeddings    │    │ • Analysis      │
│ • Lemmatization │    │ • Similarity    │    │ • Grouping      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Data Models
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ KnowledgeGraph  │    │ Node            │    │ Relationship    │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ • nodes[]       │    │ • id            │    │ • source        │
│ • relationships[]│    │ • type          │    │ • target        │
│                 │    │ • properties[]  │    │ • type          │
│                 │    │                 │    │ • properties[]  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Docker & Deployment

### Container Setup
```
┌─────────────────────────────────────────────────────────────────┐
│                        Docker Container                        │
├─────────────────────────────────────────────────────────────────┤
│ • Python Base Image                                            │
│ • Jupyter Lab (Port 9818)                                      │
│ • All Dependencies Pre-installed                                │
│ • Volume Mounting for Code                                      │
│ • Environment Variables (.env)                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Automation Scripts
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ b.sh            │    │ r.sh            │    │ k.sh            │
│ (Build)         │    │ (Run)           │    │ (Kill)          │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ docker build    │    │ docker run      │    │ docker kill     │
│ -t bbkbase      │    │ -v pwd:/code   │    │ bbkbase         │
│                 │    │ -p 9818:9818   │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Data Flow Summary

1. **Input**: Wikipedia URLs for movies/TV shows
2. **Scraping**: Extract content and follow related links
3. **Cleaning**: Normalize and chunk text data
4. **Extraction**: Use LLM to identify entities and events
5. **Consolidation**: Merge and deduplicate extracted data
6. **Graph Construction**: Build Neo4j knowledge graph
7. **Querying**: Enable natural language queries via RAG

## Key Technologies

- **Python**: Core language
- **LangChain**: LLM integration and graph operations
- **Neo4j**: Graph database
- **OpenAI GPT-3.5**: Entity extraction and deduplication
- **Docker**: Containerization
- **Jupyter**: Interactive development
- **NLTK**: Text processing
- **BeautifulSoup**: HTML parsing
- **Wikipedia API**: Data source
