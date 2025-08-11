```mermaid
graph TD
    %% Node Definition
    A[pgmpy/pgmpy]
    
    subgraph "daehyun99/pgmpy"
        B[feature/issue_number/]
        
        subgraph "Working Branch"
            C[func1]
            D[func2]
            E[func3]
        end
        
        F[feature/issue_number]
        H[PR Branch]
    end
    
    G[dev]
    
    %% Flow Definition (Edge)
    A -- Fork --> B
    
    %% Working Branches
    B --> C
    B --> D
    B --> E
    
    %% Merge to PR Branch
    C -- Merge --> F
    D -- Merge --> F
    E -- Merge --> F
    
    %% Final PR
    F -- squashing commits --> H
    H -- Pull Request --> G
    G -- Merge --> A
```

