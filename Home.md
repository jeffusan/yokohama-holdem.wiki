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

