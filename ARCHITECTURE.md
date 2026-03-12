```mermaid
graph TD;
    A[Client] -->|Sends request| B[Server];
    B --> C[Database];
    C -->|Returns data| B;
    B -->|Returns response| A;
```