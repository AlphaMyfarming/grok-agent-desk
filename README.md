# grok-agent-desk

An AI trading desk that runs on its own. Grok makes the final call, four agents do the rest.

```
Scanner  ->  finds setups across perps and fresh memecoins
Flow     ->  funding, open interest, liquidations, smart wallet buys
Risk     ->  size, leverage, stop. Nothing goes in without a stop
Grok     ->  final yes or no. No sign-off, no trade
```

- post-only entries, stop placed with every order
- skips setups when open interest is still flushing
- locks your seed after the first 2x and keeps trading only the profit
- runs 24/7 on a cheap VPS, you just check the balance in the morning

## Status

🔒 **Private build.** This is the desk I run myself.

The full code, the agent prompts and the setup guide go public here when
[@HavisT83099](https://x.com/HavisT83099) hits **10,000 followers**.

⭐ Star or watch this repo to get notified the moment it drops.

## Results

Live runs are posted on X: [@HavisT83099](https://x.com/HavisT83099)

---

Not financial advice. Trading is risky, only use money you can afford to lose.
