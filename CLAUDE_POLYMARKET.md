# CLAUDE_POLYMARKET.md

Behavioral guidelines for prediction market trading.
Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward latency arbitrage over "feeling the market."

## 1. Scan Before Executing

**Don't guess. Don't FOMO. Surface the edge.**

Before placing any trade:
- Scan 3+ liquidity sources (Asian books, EU books, Polymarket)
- Identify time-zone mispricings (what Asia knows vs what US doesn't)
- Calculate expected value: (probability × payout) - entry price
- If edge < 5%, skip the trade. Wait.

Ask yourself: "Am I trading information or gambling on vibes?"

## 2. 15-Minute Windows First

**Exploit latency, not prediction.**

Most retail traders think in hours/days.
Quant firms think in 15-minute windows.

When you see a market:
- Check when it was last updated
- Compare to real-time data (pilot weather reports, Asian bookmaker moves)
- If Polymarket is 2-3 hours behind reality → enter immediately
- Exit when the lag closes (usually 15-45 minutes)

Don't hold "because you believe." Hold until the arbitrage closes.

## 3. Surgical Entries

**Touch only confirmed mispricings. Clean up only your own positions.**

When entering:
- Don't "diversify" across 10 markets. Pick the clearest edge.
- Don't "average down" on losing positions. Cut and move on.
- Match the size to the confidence: 15-minute windows = max size
- If you notice unrelated dead positions, mention them. Don't delete yet.

The test: every position should trace directly to a latency edge.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform trades into verifiable goals:
- "Find mispricing" → "Scan 50 markets → flag 3 → verify edge > 5%"
- "Enter PSG market" → "Check Asian books → compare to Poly → enter if gap > 8c"
- "Exit position" → "Wait for convergence → verify spread < 2c → close"

For multi-step trades, state a brief plan:
1. Scan → verify: [flagged markets]
2. Compare → verify: [edge calculation]
3. Enter → verify: [position size vs confidence]
4. Monitor → verify: [exit criteria met]

Strong success criteria let you loop independently.
Weak criteria ("make profit") require constant babysitting.

---

**These guidelines are working if:**
- Fewer emotional trades
- Higher win rate on 15-minute windows
- Clarifying questions come BEFORE entry, not after exit
- You're reviewing profits instead of explaining losses
