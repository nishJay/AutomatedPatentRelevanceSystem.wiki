# FLOWCHART
```mermaid
graph TD
    A[Patent Database] --> B[Preprocess & Extract Events]
    B --> C[Index Patents by Events]    
    D[New Patent Application] --> E[Extract Events]    
    F[Patent Event Index] --> G[Lookup Similar Events]    
    E --> G    
    G --> H[Rank Patents by Event Similarity]    
    H --> I[Return Top Similar Patent Results]
```

# STEPS

Here is the complete workflow of the U-CREAT pipeline with the input, processing, and output at each step:

### 1. Input Documents
   - query and candidate patents
   
### 2. Preprocessing
   - Input: Raw data (patent title, abstract)
   - Processing: 
      - Noise removal, tokenization, sentence splitting
      - Named entity normalization
   - Output: Cleaned text
   
### 3. Event Extraction
   - Input: Preprocessed text
   - Processing:
      - Parse sentences using dependency parser
      - Identify predicates and arguments from parser
      - Extract predicate-argument tuples as events
   - Output: Documents represented as sets of events
   
### 4. Similarity Computation
   - Input: Query events, Candidate events
   - Processing:  
      - Compute similarity between query and candidate events using Jaccard similarity, BM25 etc.
   - Output: Query-Candidate similarity scores
   
### 5. Ranking Model
   - Input: Query-Candidate similarity scores
   - Processing: 
      - Rank candidates by similarity score
   - Output: Candidates ranked by relevance to query
   
### 6. Retrieval
   - Input: Ranked candidates
   - Processing:
      - Return top K candidates
   - Output: Top K most relevant candidates for input query

So in summary, the key stages are:
   1) Preprocess text
   2) Extract events
   3) Compute event similarity  
   4) Rank candidates
   5) Retrieve top matches

The core idea is representing text as events and using event similarity for ranking candidates to find relevant documents.