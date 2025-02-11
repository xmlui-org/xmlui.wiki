```mermaid
graph TD;
    A[Business Developer] -->|I prefer SSH| B[Are you permitted to create EC2 instances?];
    A -->|I prefer AWS Console| C[Are you permitted to create EC2 instances?];

    B -->|Yes| D[Are you allowed to use CloudFormation?];
    B -->|No| E[Admin provisions EC2, Dev connects via SSH];

    C -->|Yes| F[Are you allowed to use CloudFormation?];
    C -->|No| G[Admin provisions EC2, Dev uses AWS Console (Session Manager + S3)];

    D -->|Yes| H[Dev provisions EC2 via CloudFormation & connects via SSH];
    D -->|No| I[Dev provisions EC2 manually & connects via SSH];

    F -->|Yes| J[Dev provisions EC2 via CloudFormation & uses AWS Console];
    F -->|No| K[Dev provisions EC2 manually & uses AWS Console];

    E --> L[Deploy SQLite Server via SSH];
    G --> M[Deploy SQLite Server via AWS Console (Session Manager)];
    H --> N[Deploy SQLite Server via SSH];
    I --> O[Deploy SQLite Server via SSH];
    J --> P[Deploy SQLite Server via AWS Console];
    K --> Q[Deploy SQLite Server via AWS Console];

    style A fill:#f9f,stroke:#333,stroke-width:2px;
    style B fill:#bbf,stroke:#333,stroke-width:2px;
    style C fill:#bbf,stroke:#333,stroke-width:2px;
    style D fill:#ffb,stroke:#333,stroke-width:2px;
    style E fill:#ffb,stroke:#333,stroke-width:2px;
    style F fill:#ffb,stroke:#333,stroke-width:2px;
    style G fill:#ffb,stroke:#333,stroke-width:2px;
    style H fill:#bfb,stroke:#333,stroke-width:2px;
    style I fill:#bfb,stroke:#333,stroke-width:2px;
    style J fill:#bfb,stroke:#333,stroke-width:2px;
    style K fill:#bfb,stroke:#333,stroke-width:2px;

    style L fill:#add8e6,stroke:#333,stroke-width:1px;
    style M fill:#add8e6,stroke:#333,stroke-width:1px;
    style N fill:#add8e6,stroke:#333,stroke-width:1px;
    style O fill:#add8e6,stroke:#333,stroke-width:1px;
    style P fill:#add8e6,stroke:#333,stroke-width:1px;
    style Q fill:#add8e6,stroke:#333,stroke-width:1px;


