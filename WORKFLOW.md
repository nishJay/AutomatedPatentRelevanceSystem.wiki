```mermaid
graph TD
    A[Patent Database] --> B[Preprocess & Extract Events]
    B --> C[Index Patents by Events]    
    D[New Patent Application] --> E[Extract Events]    
    F[Patent Event Index] --> G[Lookup Similar Events]    
    E --> G    
    G --> H[Rank Patents by Event Similarity]    
    H --> I[Return Top Similar Patent Results]