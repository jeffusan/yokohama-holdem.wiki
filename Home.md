Welcome to the yokohama-holdem wiki!

Game -> Player Messages
--------

- Start Round (num, roundInfo)
- Stop Round (num, roundInfo)
- Deal ([Card1, Card2], statusObj)
- Status (statusObj, lastAction)
- NextMove (statusObj, timeOut, Option(msg), retries) *
- NextTurn (Opt[Card], X5)
- UpdatePurse (amount, message)
- EndGame
- StartGame

Player -> Game Messages
--------

- Bet(amount)
- fold
- Call
- Leave *
- AllIn
- StatusUpdate
- OK

Sequential Message Flow
------

- Game -> Player[1,2]: StartRound
- Game -> Player1: UpdatePurse
- Game -> Player2: UpdatePurse
- Game -> Player[1,2]: Deal
- Game -> Player1: NextMove
- Player1 -> Game: Bet/Fold/Call/Leave/AllIn
- Game -> Player1: UpdatePurse
- Game -> Player2: NextMove 
- Player2 -> Game: Bet/Fold/Call/Leave/AllIn
- Game -> Player2: UpdatePurse
- Game -> Player[1,2]: NextTurn
- ...

