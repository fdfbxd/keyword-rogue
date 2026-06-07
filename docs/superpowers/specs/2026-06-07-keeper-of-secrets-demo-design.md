# Keeper of Secrets — Playability Demo Design

## Scope
Single-file HTML demo: 2-player bluffing game, human vs AI.

## Core Rules

### Setup
- Each side draws secret number 1-6 (hidden from opponent)
- Each side starts with 3 Resolve (决心)
- Player always goes first each round

### Round Flow (3 phases)

**Phase 1 — Declaration (Player)**
- Player declares: "My number is higher than yours" OR "My number is lower than yours"
- Can lie or tell truth

**Phase 2 — Response (AI)**
- AI can "Accept" → reveal and resolve at 1x stake
- AI can "Double" → stake 2x, AI makes counter-declaration (can lie), then:
  - Player can "Accept" → resolve at 2x
  - Player can "Double" → stake 3x, Player makes counter-declaration, AI forced to accept → resolve at 3x

**Phase 3 — Reveal & Resolution**
- Both numbers revealed
- If declarer told truth → responder loses stake Resolve
- If declarer lied → declarer loses stake Resolve
- New round begins (new numbers drawn)

### Win Condition
- First to 0 Resolve loses
- No credit marks in this demo version

## UI Layout
```
┌─────────────────────┐
│  AI Area            │
│  Resolve: ● ● ●     │
│  Number: ?          │
├─────────────────────┤
│  Log (scrollable)   │
│  Current stake: 1x  │
├─────────────────────┤
│  Player Area        │
│  Resolve: ● ● ●     │
│  Number: 4          │
│  [Buttons: declare  │
│   higher/lower,     │
│   accept/double]    │
└─────────────────────┘
```

## AI Strategy (Simple)
- Lie probability: ~35%, lower when number is extreme (1 or 6)
- Double decision: prefers doubling when holding extreme numbers or suspecting opponent lie
- Counter-declaration after doubling: same lie probability as initial
- Not optimal game theory — leaves room for human reads

## Tech
- Single index.html, zero dependencies
- Vanilla JS state machine
- No persistence, no backend
