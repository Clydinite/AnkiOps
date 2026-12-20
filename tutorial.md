# AnkiOps Flashcard Syntax

## Markdown

Markdown can appear in flashcards. Multi-line field values are supported and extend until the next field prefix or `---` separator.

LaTeX expressions are delimited by `\(` ... `\)` (inline) and `\[` ... `\]` (block) but not by `$` and `$$`.

Markdown fields can contain any valid Markdown syntax aside from the separator `---`.

Example of flashcard with Markdown features:

````ankiops
Q: What Markdown features are supported?
A: AnkiOps supports the following formatting features:

# Markdown Headings

## Subheadings

All headings from h1 to h6 are supported.

## Basic markup

- **bold text**
- *italic text*
- ==highlighted text==
- ~~strikethrough~~
- `inline code`

## Blockquote

> Blockquotes are supported.

## List

1. Ordered lists
   - Nested unordered items

## Table

| Feature | Supported |
| --- | --- |
| Tables | Yes |
| Math | Yes |

## Math

- Inline: \(E = mc^2\)
- Block:
 \[\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}\]

## Code block

```python
  def hello():
      print("AnkiOps")
```

## Image

![images](media/image.png)

E: *Everything renders beautifully on desktop and mobile.*
````

## Multiple Flashcards

Flashcards are separated by `---`.

Example of multiple flashcards, the former automatically identified as `AnkiOpsQA` and the latter identified as `AnkiOpsChoice`:

```ankiops
Q: What is the capital of France?
A: Paris

---

Q: Which of the following are prime numbers?
C1: 2
C2: 4
C3: 5
C4: 9
A: 1,3
```

## Tags

Tags can be added as HTML comments. Tags are separated by spaces.

Example of flashcard with tags:

```ankiops
<!-- tags: french geography -->
Q: What is the capital of France?
A: Paris
```

## Existing Flashcards

Flashcards are managed by AnkiOps. Existing flashcards have the `<!-- note_key: ... -->` and the `<!-- note_type: ... -->` comments. They are managed automatically by AnkiOps and should not be modified manually.

Example of existing flashcard:

```ankiops
<!-- note_key: 2fd62bcaa861 -->
<!-- note_type: AnkiOpsQA -->
<!-- tags: french geography -->
Q: What is the capital of France?
A: Paris
E: Located on the River Seine.
M: Paris has an estimated population of over 2 million within city limits.
```

## New Flashcards

New flashcards should not have the `<!-- note_key: ... -->` and the `<!-- note_type: ... -->` comments. AnkiOps will generate them automatically upon synchronization.

Example of new flashcard:

```ankiops
Q: What is the capital of France?
A: Paris
E: Located on the River Seine.
M: Paris has an estimated population of over 2 million within city limits.
```

## Flashcard Types

### AnkiOpsQA

Mandatory fields:

* `Q:` Question
* `A:` Answer

Optional fields:

* `E:` Extra
* `M:` More

Example:

````ankiops
Q: How do you search a Binary Search Tree (BST) in Python?
A: Recursively check the root key against the target key:

```python
def search(root, key):
    if root is None or root.val == key:
        return root
    if root.val < key:
        return search(root.right, key)
    return search(root.left, key)
```
E: Average time complexity is \(O(\log n)\).
````

### AnkiOpsReversed

Mandatory fields:

* `F:` Front
* `B:` Back

Optional fields:

* `D:` Divider: To provide additional text between the front and the back
* `E:` Extra
* `M:` More

Example:

```ankiops
F: Paris
D: is the capital of
B: France
E: Largest city in France.
```

### AnkiOpsChoice

Options are **automatically shuffled** during reviews. Because options appear in a random order each time, choices like *"all of the above"* should be avoided.

Mandatory fields:

* `Q:` Question
* `C1:` Option 1
* `C2:` Option 2
* ...
* `C8:` Option 8
* `A:` Answer: Option index in original order (e.g., `4`) or a comma-separated list for multiple correct answers (e.g., `1,3`)

Optional fields:

* `E:` Extra
* `M:` More

Example:

```ankiops
Q: Which of the following are terrestrial (rocky) planets in our solar system?
C1: Mercury
C2: Jupiter
C3: Mars
C4: Neptune
A: 1,3
E: Jupiter and Neptune are gas/ice giants.
```

### AnkiOpsCloze

In standard Cloze deletion, when testing a specific cloze index (e.g., `c1`), all deletions with that same index (e.g., multiple `{{c1::...}}` deletions) are hidden simultaneously and tested together on a single card. Other cloze indices (e.g., `{{c2::...}}`) remain visible as plain text on the front of the card.

Mandatory fields:

* `T:` Text: With Anki cloze syntax (i.e. `{{c1::Answer::Hint}}`)

Optional fields:

* `E:` Extra
* `M:` More

Example:

```ankiops
T: {{c1::Oxygen::Element 1}} and {{c1::hydrogen::Element 2}} combine to form water, whereas {{c2::carbon dioxide}} is produced during respiration.
E: Both oxygen and hydrogen share index c1, so Anki hides both blanks at the same time on Card 1.
```

### AnkiOpsHideAll

Unlike standard Cloze deletion, `AnkiOpsHideAll` hides **all other cloze deletions** on the front of the card when testing a specific index. Sibling clozes (e.g. `c2`) will appear as a solid rectangle so they do not give away context clues for the active cloze (e.g. `c1`). If multiple clozes share the same index (e.g. two `c1` deletions), both will be hidden and tested simultaneously while `c2` stays masked as well.

Mandatory fields:

* `THA:` Text: With Anki cloze syntax (i.e. `{{c1::Answer::Hint}}`)

Optional fields:

* `E:` Extra
* `M:` More

Example:

```ankiops
T: {{c1::Oxygen::Element 1}} and {{c1::hydrogen::Element 2}} combine to form water, whereas {{c2::carbon dioxide}} is produced during respiration.
E: Testing c1 hides both oxygen and hydrogen, while keeping carbon dioxide (c2) hidden behind a solid rectangle.
```

### AnkiOpsInput

Mandatory fields:

* `Q:` Question
* `I:` Input: Answer for the question (requires typing out the exact answer string)

Optional fields:

* `E:` Extra
* `M:` More

Example:

```ankiops
Q: What Git command is used to stage all modified files in the current directory?
I: git add .
E: Alternatively, `git add -A` stages across the whole repo.
```