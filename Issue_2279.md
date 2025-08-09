# Issue_2279

## Branch Strategy
```mermaid
graph TD
    %% Node Definition
    A[pgmpy/pgmpy]
    
    subgraph "daehyun99/pgmpy"
        B[feature/issue_2279/]
        
        subgraph "Working Branch"
            C[01_test]
            D[02_logic]
            E[03_refactor]
        end
        
        F[feature/issue_2279]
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
    F -- Pull Request --> G
    G -- Merge --> A
```