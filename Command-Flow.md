## Attack
```mermaid
sequenceDiagram
    participant Terminal
    participant Player
    participant Enemy
    participant Core
    Terminal->>Player: Attack Command
    Player->>Core: 'action_done' Signal
    Core->>Enemy: Trigger Response
    Enemy->>Player: Action to Player
    Note right of Core:'new_turn' Signal

```