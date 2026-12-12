# EV Rivals — how scores are worked out

These are the rules the EV Rivals app uses (in `Scoring.swift`). The weights for groups and figures are set in the
admin app's **Scoring** page and published to `scoring-weights.json` (see section 4).

## 1. Scoring one figure (0–100)

Each figure is scored against the **reference cars**: the cars in `cars.json` with `status: "current"`.

1. **Each model counts once.** A model with several trims doesn't count more than a model with one: each trim's
   weight is 1 ÷ the number of trims of that model in the reference cars.
2. If fewer than **4 models** on sale have that figure, every car in the file is used instead.
3. **Middle** = the (weighted) median of the reference values.
4. **Step** = the interquartile range ÷ 1.349 (the typical spread).
   If that is 0, use the standard deviation. If that is also 0, every car scores 50.
5. **Score** = 50 + 50 × tanh(direction × (value − middle) ÷ step ÷ 3), kept between 0 and 100.
   Direction is +1 when higher is better and −1 when lower is better (price, insurance group, 0–62).

What this means in practice:
- The middle car scores 50. Cars close to typical score close to 50.
- Scores ease towards 0 and 100 rather than stopping dead, so very fast cars stay in order.
- One extreme car doesn't move everyone else's score.

**Price:** only today's prices count. A car whose `priceBasis` is `when-new` (a historic price) is left out of the
price scale and gets no price score.

**Efficiency** is not stored. It is range ÷ battery (only when both are known and battery > 0).

**Boot space** is one stat: the average of the seats-up and seats-down boot scores, or whichever one is known.

Two stats use a fixed scale instead of the middle car:
- **NCAP safety** = Euro NCAP stars (standard equipment) ÷ 5 × 100. Not rated: no score.
- **Extras** = the share of known extras the car has × 100 (Vehicle to Load, Apple CarPlay, Android Auto,
  Adaptive Cruise Control). Unknown extras are ignored; none known: no score.

## 2. Groups

| Group | Stats |
|---|---|
| Eco | Price, insurance group, efficiency |
| Practicality | Range, boot space, rapid charging, NCAP safety, extras |
| Performance | 0–62, top speed, power, torque |

A group's score is the **weighted average** of its stats that have a score. A stat with no score (no figure) is
left out and the others are scaled up. If none has a score, the group has none.

## 3. Overall

**Overall** = the weighted average of the group scores. A group with no score is left out and the others are
scaled up to make 100%. If no group has a score, there is no overall score ("–").

## 4. Weights (`scoring-weights.json`)

Built in (used until anything is published): **Eco 30%, Practicality 40%, Performance 30%**, and every stat in a
group counting the same.

The admin app's Scoring page can change both, and publishes them to `scoring-weights.json`:

```json
{
  "schemaVersion": 1,
  "updated": "2026-12-12",
  "groups": { "eco": 30, "practicality": 40, "perf": 30 },
  "stats": { "eco": { "price": 40, "insuranceGroup": 20, "eff": 40 } }
}
```

- `groups`: each group's percentage of Overall (adding up to 100).
- `stats`: only for groups that **aren't** an even split. Each stat's percentage of its group (adding up to 100).
  A stat at 0 is left out. A group that isn't listed counts every stat the same.
- Stat ids: `price`, `insuranceGroup`, `eff`, `range`, `bootSpace`, `dc`, `ncap`, `extras`, `zero62`, `top`,
  `power`, `torque`.
- If the file is missing or can't be read, the built-in weights are used. The app keeps the last good copy for
  when it's offline.

## 5. For its class

The Garage, Favourites and Leaderboard also show a score **for its class**.

1. A car's class is its `classification.segment` (A to F). A car without one has no class score.
2. Each figure is scored as in section 1, but the reference cars are only the **current cars in the same
   segment** (every car counts, not once per model).
3. If fewer than **3** of those have the figure, every car in that segment is used instead (discontinued ones too).
4. If there are still fewer than 3, that figure has no class score.
5. NCAP safety and extras alone can't give a class score: at least one middle-car figure must have one.
   Otherwise the car has no class score ("Not enough cars in this class yet").
6. Groups, weights and Overall then work as in sections 2–4.

**Rank in class** = 1 + the number of current cars in the same segment with a higher class Overall
(equal scores share a place).

## 6. Head to head (Compare)

In a comparison, a stat only counts if **both** cars have it. So a car's score on its own can differ from its
score in a pair. Compare uses the main score, not the class score.

The banner says who won more of the figures both cars have ("Level on stats won" if equal).

## 7. Performance profile (radar chart)

Five axes, each 0–100, using the same figure scores: Power · Acceleration (0–62) · Efficiency · Range · Torque.
A missing axis is drawn at 0 but labelled "no data". It is not a real 0.

## 8. Not scored

Battery size and kerb weight are not scored, but they're shown and ticked in Compare (bigger battery wins,
lighter car wins). Length, width, AC charging and tax are shown only.

## 9. Display

Scores are kept unrounded and shown rounded to the nearest whole number (halves go up).
