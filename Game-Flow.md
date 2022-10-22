## Attack
```mermaid
sequenceDiagram
    participant Terminal
    participant Player
    participant Enemy
    participant Core
    Terminal->>Player: Attack Command
    Terminal->>Enemy: "THIS NEEDS A SIGNAL"
    Enemy->>Player: Random Response
    Enemy->>Core: next_turn Signal

```