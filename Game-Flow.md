## Attack
```mermaid
sequenceDiagram
    participant Player
    participant Enemy
    Player->>Enemy: Attack Command
    Note right of Player: Runs next_turn signal
    Enemy->>Player: Random Response
```