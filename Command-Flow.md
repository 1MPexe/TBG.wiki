## Attack
```mermaid
sequenceDiagram
    participant Terminal
    participant Player
    participant Enemy
    participant Core
    Terminal->>Player: Attack Command
    Player->>Enemy: 'action_done' Signal
    Enemy->>Player: Random Response
    Enemy->>Core:'next_turn' Signal

```