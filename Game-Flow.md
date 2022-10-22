## Attack
```mermaid
sequenceDiagram
    participant Player
    participant Enemy
    Player->>Enemy: Attack Command
    
    Enemy->>Player: Random Response
    Note right of Player: Runs next_turn signal
```