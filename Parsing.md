# Card Parsing

The following types of cards are currently supported:

## Multi Line `#card`
The `card` tag is used as a marker for the multi line card to start.

The content to the left of the marker tag is treated as question and the following content is treated as answer, until one of the following sequences are detected:
- *Two* empty lines
- An Anki note ID reference tag (e.g. `^1762085443791`)
- A new heading
- `%%%%`
The latter is a comment in the Obsidian Markdown flavor and has been added to make sure that creating new cards with only one or no line in between heading-less cards work.

The `card` tag can be customized in the plugins settings.

**Examples**:
```md
# Question (Front) #card
Answer (Back)

# Some Heading

## Question #card
When not changed in the plugin settings or frontmatter, ancestor headings are added as context to cards.
This card's front would be "Some Heading > Question" 

# Newlines in cards #card

Newlines in cards are generally allowed.

The following things serve as delimiter in between cards:
- A new heading
- A Anki note ID tag
- Two consecutive empty lines
- %%%%

# If there's a case #card
Where you want to use Heading-less cards without two newlines in between, you can use `%%%%` as a delimiter
%%%%
There you go #card
The delimiter is substituted with the note tag id during the card generation process

# Further tags apart from the marker #card #so-cool
Are also synced with Anki. They have to be placed at the end of the first line to be detected.

Beware, that if the Anki note tags are changed, they will be overwritten by Obsidian when running the command the next time unless you add them to the `ankiTagsToPreserve` setting!
The **leech** tag might be one of them  and is the default value of that setting.
```

### Reverse `#card/reverse`

The parsing semantic is exactly the same as on the non-reversed cards.
Additionally to the normal Front => Back Anki cards, this card type also adds a Back => Front card to Anki.

You can also use `#card-reverse` instead of the Obsidian [nested tag](https://help.obsidian.md/tags#Nested+tags) `#card/reverse`.

## Inline

A shorthand syntax for generating tiny flashcards inline:

```md
Question (Front) :: Answer (Back)
- Question (Front) :: Answer (Back)
* Question (Front) :: Answer (Back)
→ Question (Front) :: Answer (Back)
42. Question (Front) :: Answer (Back)

# Headings :: Can also be used to generate inline flashcards
- Their children :: will only inherit the part before the `::` as context, if setup

Inline flashcards can of course also have :: tags that are included in #Anki
```

The Markdown list syntax prefixes for ordered and unordered lists of any kind are ignored in the resulting cards.

As for the multi-line `#card` tag, the separator for this can be customized in the plugin settings. However, make sure to hold it distinct from the reverse inline one.

> [!note]
> The space around the separator are required for detection and used to reduce false-positives.

### Reverse

A distinct separator for the same semantic as `#card/reversed` has to normal multi-line cards, which also can be customized in the plugin settings.
It can be used just like the normal inline separator, e.g.:

```md
Question (Front) :: Answer (Back)
```