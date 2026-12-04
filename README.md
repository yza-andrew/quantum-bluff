# Quantum Bluff

An individual final project for HKU CCST9077. Quantum Bluff is a bluffing card game for 2–4 players. You claim that your face-down cards meet a target. If someone challenges you, their choice of measurement can affect which face a quantum card reveals.

## Play offline

Download [`index.html`](index.html) from this repository and open it in a modern browser. The game runs offline in one file.

For a quick first match, choose **Play vs Computer**, set **Players** to **2**, and leave **Targets** on **Hybrid** and **Deck** on **Standard**. Choose **Pass & Play** for 2–4 people sharing one device.

## How to play

1. **Set the round target.** In Hybrid, the table rolls Red, Black, High or Low. The lead player adds a compatible condition from the wheel, such as Odd. A target of **Red + Odd** means a card must meet both conditions.
2. **Make a claim.** Select one to three cards and press **Declare** to play them face down. You can bluff. If you play a two-faced quantum card, choose `+` or `×` to encode it. That choice determines which face a matching measurement will reveal.
3. **Follow or challenge.** The next player can make another claim under the same target or challenge the latest play and choose a reader, `+` or `×`. A classical card always reveals its only face. A regular quantum card reveals the encoded face if the reader matches the encoding. With the other reader, either candidate face can appear with equal probability.
4. **Settle the challenge.** If any revealed card misses the target, the player who made the claim takes the entire revealed play. If every card matches, the challenger takes it. The player who takes the cards draws one if available and leads the next round. Earlier face-down plays are removed.
5. **Win the final observation.** Playing your last card triggers a mandatory challenge. You win if every card in that final play meets the target when revealed.

### One-card example

The target is **Red + Odd**. Your quantum card has `+ 9♦` and `× K♠`. You play it using `+`. A `+` challenge reveals 9♦, which passes. A `×` challenge has a 50% chance to reveal 9♦ and a 50% chance to reveal K♠, which misses because it is black.

## Explore Quantum Lab

Open **Quantum Lab** from the main menu to compare classical and quantum cards, try an H or X gate, and see how two paired cards can reveal correlated results. In **Quantum circuits**, start with **Superposition · H** and watch the Z-basis readout change from one certain outcome to two equally likely outcomes. The lab also includes interference and Bell-pair preparation.

The card faces and gameplay gates are analogies for quantum concepts. The lab's circuits show how quantum amplitudes and measurement probabilities change.

## Source

The complete playable source is in `index.html`. Its SHA-256 is `c0f1836135bacea8d0bcc24a6a89aa072758c3a7e784413633241247f42d29ad`.
