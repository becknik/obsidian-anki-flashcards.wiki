# Card Parsing

The following types of cards are currently supported:

## Multi Line `#card`
The `card` tag is used as a marker for the multi line card to start.
The content to the left of the marker tag is treated as question and the following content until the next *two* empty lines, a `id` tag (e.g. `^1762085443791`) or `%%%%` are treated as the card content.
The latter is comment in the Obsidian Markdown flavor and has been added to make sure that creating new cards with only one or no line in between headings also works flawlessly.

The `card` tag can be customized in the plugins settings.

**Examples**:
```md
# Question #card
Answer

# Flashcard Front #card
Flashcard

Heading-less Question #card
When not changed in the plugin settings or frontmatter, this card's question is: "Flashcard Front > Heading-less Question" 

# Newlines in cards #card

Are also allowed

The next heading serves as a delimiter

# If there's a case #card
Where you want to use Heading-less cards without two newlines, you can use `%%%%` as a delimiter
%%%%
There you go #card
:)
```

### Reverse `#card/reverse`

The parsing semantic is exactly the same as on the non-reversed cards.
Additionally to the normal Front => Back Anki cards, this card type also adds a Back => Front card to Anki.

You can also use `#card-reverse` instead of the Obsidian [nested tag](https://help.obsidian.md/tags#Nested+tags) `card/reverse`.

## Inline