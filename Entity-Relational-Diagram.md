# Diagram

```mermaid
erDiagram
  TRIBE ||--|{ TRIBEMEMBER : contains
  TRIBEMEMBER }o--|| MEMBER : "is a"
  MEMBER ||--|{ SIGNINIDENTITY : "can login by"
  TRIBE ||--o{ TRIBEGOAL : has
  MEMBER }o--o{ PERSONALGOAL : has
  TRIBEGOAL ||--|| GOAL : "is a"
  PERSONALGOAL ||--|| GOAL : "is a"
  GOAL ||--o{ MILESTONE : "has multiple"
  MILESTONE }|--o{ TASK : "has multiple"
  TASK }o--|| PERIOD : has
  MILESTONE }o--|| PERIOD : has
  GOAL }o--|| PERIOD : has
```