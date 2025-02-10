```mermaid
graph TD;
    A[Business Developer] -->|Uses SSH| B[Dev creates EC2 & uses SSH];
    A -->|No SSH| C[Dev uses AWS Console];

    B -->|Admin provisions EC2| D[Admin sets up EC2, Dev connects via SSH];
    B -->|Dev provisions EC2| E[Dev sets up EC2 & Security Group];

    C -->|Admin provisions EC2| F[Admin sets up EC2, Dev uses S3 + Session Manager];
    C -->|Dev provisions EC2| G[Dev sets up EC2 & uses S3 + Session Manager];

    D -->|Deploy SQLite Server| X1[SSH: Upload files & start server];
    E -->|Deploy SQLite Server| X2[SSH: Upload files & start server];

    F -->|Deploy SQLite Server| X3[S3 Upload & EC2 Session Manager];
    G -->|Deploy SQLite Server| X4[S3 Upload & EC2 Session Manager];

    style A fill:#f9f,stroke:#333,stroke-width:2px;
    style B fill:#bbf,stroke:#333,stroke-width:2px;
    style C fill:#bbf,stroke:#333,stroke-width:2px;
    style D fill:#bfb,stroke:#333,stroke-width:2px;
    style E fill:#bfb,stroke:#333,stroke-width:2px;
    style F fill:#ffb,stroke:#333,stroke-width:2px;
    style G fill:#ffb,stroke:#333,stroke-width:2px;




