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

|Game |                           |Player1  |Player2|Notes|
|----:|:-------------------------:|:--------|:------|:----|
| o-->| StartRound                |-->o     |       ||
| o-->| StartRound                |---------|-->o   ||
| o-->| UpdatePurse               |-->o     |       |Small blind|
| o-->| UpdatePurse               |---------|-->o   |Big blind|
| o-->| Deal                      |-->o     |       ||
| o-->| Deal                      |---------|-->o   ||
| o-->| NextMove                  |-->o     |       ||
| o<--| Bet/Fold/Call/Leave/AllIn |<--o     |       ||
| o-->| UpdatePurse               |-->o     |       ||
| o-->| NextMove                  |---------|-->o   ||
| o<--| Bet/Fold/Call/Leave/AllIn |<--------|---o   ||
| o-->| UpdatePurse               |---------|-->o   ||
| o-->| NextMove                  |-->o     |       ||
| o<--| Bet/Fold/Call/Leave/AllIn |<--o     |       ||
| o-->| UpdatePurse               |-->o     |       ||
|     | ...                       |         |       |Repeat until all the players have folded.|
| o-->| NextTurn                  |-->o     |       ||
| o-->| NextTurn                  |---------|-->o   ||
|     | ...                       |         |       ||
