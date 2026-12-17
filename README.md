# Hold'em Dojo

[Open the Chinese-language trainer](https://holdem-dojo-cn.taitingding.chatgpt.site)

Play a hand, choose an action, then open the coach panel to compare your estimated equity with the cost of calling. The lessons start with hand rankings and blinds and progress to decisions against multiple opponents.

| Mode | What you practice |
| --- | --- |
| Lessons | Read the board, follow the betting rounds and identify the winning hand. |
| Heads-up | Play continuous cash or tournament hands against three levels of computer opponents. |
| Six-max | Make individual decisions from different seats after other players have acted. |

## How the coach evaluates a call

Suppose the pot contains 90 chips after an opponent bets and calling costs 30. A call brings the pot to 120, so the break-even equity is **30 / 120 = 25%** if betting ends here. With another betting round ahead, future bets can change the value of the call.

The [trainer](app/poker-trainer.tsx) samples possible deals to estimate equity. The default sample counts are 240 for heads-up and 300 for multiway estimates. Close decisions can vary between runs. The coach applies thresholds to these estimates and the pot odds, so its recommendations are heuristics.

Six-max exercises cover selected situations and omit side pots. Practice uses simulated chips. The browser saves statistics in local storage.

## Local development

Use Node.js 22.13 or later. From the repository root, run

```sh
npm ci
npm run dev
```

Run `npm run lint` for static checks. `npm test` builds the application and runs the [rendered HTML tests](tests/rendered-html.test.mjs), which check the document shell and public-facing content.
