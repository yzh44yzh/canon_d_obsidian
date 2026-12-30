# Canon D for Obsidian

Learners practice cards from Markdown notes in an Obsidian vault.

## Language

**Deck**:
A collection of cards supplied by one Markdown note.

**Deck folder**:
The folder chosen as the starting point for deck discovery, including all its
subfolders. The vault root can serve as the deck folder.

**Deck candidate**:
A Markdown note in the deck folder. A candidate is selectable if it can be read,
passes validation and contains at least one card.

**Deck selection**:
The individual decks a learner has chosen on one device. A temporarily invalid
deck stays in the selection but cannot participate until it becomes valid again.

**Card**:
A learning item with a hierarchical heading and a body containing reading material,
hidden answers, or both.

**Card occurrence**:
One instance of a card in a deck. Two occurrences with identical content can be
selected and missed independently.

**Presentation**:
One showing of a card occurrence during practice. Returning to the same open card
continues its presentation, while seeing it in a retry round starts another.

**Reading card**:
A card with no hidden answers. Acknowledging it counts as one correct answer.

**Missed card**:
A card occurrence with at least one incorrect answer in the current round.

**Round**:
One pass through a set of card occurrences.

**Retry round**:
An optional round covering every card missed in the preceding round, with all answers hidden again.

**Practice**:
A run of learning from one or more decks, including the initial round and any retry rounds.

**Practice snapshot**:
The fixed card content captured when practice starts. The initial round and
all retries use the same snapshot even if the source notes change.

**Global limit**:
The maximum number of cards in the initial round across all selected decks combined.

**Card statistics**:
The cumulative counts of presentations, correct answers and incorrect answers for a card
across practices and retry rounds.

**New card**:
A card with no recorded correct or incorrect answers, even if it has been shown before.

**Card priority**:
A card's relative chance of being selected and appearing earlier in the initial round,
based on its new-card status and answer totals.
