Welcome to the yokohama-holdem wiki!

Game -> Player Messages
--------

### Round action messages
- case class StartRound(num: Int, r: GameInfo)
- case class StopRound(num: Int, r: GameInfo)
- case class Deal(hand: (Card, Card), s: GameInfo)
- case class NextMove(minBet: Double, maxBet: Double, s: GameInfo, timeOut: Int, msg: Option[String], retriesLeft: Int)
- case class NextTurn(Option[Card], Option[Card], Option[Card], Option[Card], Option[Card])
- case class UpdatePurse(amount: Double, msg: Option[String])

### Game management messages
- case object StartGame
- case object EndGame
- case class Status(s: GameInfo, lastAction: String)

Player -> Game Messages
--------

### Round action messages
- case class Bet(amount: Double)
- case object Fold
- case object Call
- case object AllIn

### Game management messages
- case object RequestStatus
- case object OK
- case object LeaveGame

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
