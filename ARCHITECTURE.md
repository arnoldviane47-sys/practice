```mermaid
    graph TD;
        A[Client] -->|Request| B[Web Server];
        B --> C[Application Server];
        C -->|Access| D[Database];
        B --> E[Cache];
        D -->|Store| E;
    ```
