# AnkiOps Flashcard Syntax

## Markdown

Markdown and Mermaid can appear in flashcards. Multi-line field values are supported and extend until the next field prefix or `---` separator (with a blank line before and after it).

LaTeX expressions are delimited by `\(` ... `\)` (inline) and `\[` ... `\]` (block) but not by `$` and `$$`.

Currently, cloze deletions can be used in Mermaid diagrams. But nesting math expressions inside Mermaid diagrams is not supported.

Fields can contain any valid Markdown syntax aside from the separator `---`.

When using an AI assistant (especially web-based ones) to generate flashcards, it is recommended to ask the AI to enclose the flashcard content in 4 backticks to avoid nested code block breaking the Markdown formatting, or having the UI render the markdown as real HTML instead of raw text.

Example of flashcard with Markdown features:

````markdown
Q: What Markdown features are supported?
A: AnkiOps supports the following formatting features:

# Markdown Headings

## Subheadings

### Subsubheadings

#### Subsubsubheadings

##### Subsubsubsubheadings

###### Subsubsubsubsubheadings

## Basic markup

- **bold text**
- *italic text*
- ==highlighted text==
- ~~strikethrough~~
- `inline code`

## Blockquote

> Everything renders beautifully on desktop and mobile.

## List

1. Ordered lists
   - Nested unordered items

## Table

| Feature | Supported |
| --- | --- |
| Tables | Yes |
| Math | Yes |
| Mermaid | Yes |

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

Width may be specified.

![images](media/image.png){width=500}

## Mermaid

```mermaid
flowchart LR
  files[Files] -->|ankiops fa| anki[Anki]
  anki -->|ankiops af| files
```

````

## Multiple Flashcards

Flashcards are separated by a blank line, `---`, and another blank line.

Example of multiple flashcards, the former automatically identified as `AnkiOpsQA` and the latter identified as `AnkiOpsChoice`:

````markdown
Q: What is the capital of France?
A: Paris

---

Q: Which of the following are prime numbers?
C1: 2
C2: 4
C3: 5
C4: 9
A: 1,3

---

Q: Using the atomic weights below, calculate the molar mass of glucose (\(\text{C}_6\text{H}_{12}\text{O}_6\)):

| Element | Symbol | Atomic Weight (\(\text{g/mol}\)) |
| :--- | :---: | :---: |
| Carbon | \(\text{C}\) | \(12.01\) |
| Hydrogen | \(\text{H}\) | \(1.008\) |
| Oxygen | \(\text{O}\) | \(16.00\) |

A: \(180.16\ \text{g/mol}\)
E:
\[
(6 \times 12.01) + (12 \times 1.008) + (6 \times 16.00) = 72.06 + 12.096 + 96.00 = 180.156\ \text{g/mol}
\]

---

T: Classify the relationship between two coplanar lines \(L_1\) and \(L_2\):
```mermaid
flowchart LR
    A["Coplanar lines L₁, L₂"] --> B{"Do they intersect?"}
    B -->|No| C["{{c1::Parallel (L₁ ∥ L₂)}}"]
    B -->|Yes| D{"Angle θ = 90°?"}
    D -->|Yes| E["{{c2::Perpendicular (L₁ ⊥ L₂)}}"]
    D -->|No| F["{{c3::Oblique intersecting}}"]
```
E: Coplanar lines either never meet (parallel) or intersect at either \(90^\circ\) (perpendicular) or another angle (oblique).

````

## Tags

Tags can be added as HTML comments. Tags are separated by spaces.

Example of flashcard with tags:

```markdown
<!-- tags: french geography -->
Q: What is the capital of France?
A: Paris
```

## Existing Flashcards

Flashcards are managed by AnkiOps. Existing flashcards have the `<!-- note_key: ... -->` and the `<!-- note_type: ... -->` comments. They are managed automatically by AnkiOps and should not be modified manually.

Example of existing flashcard:

```markdown
<!-- note_key: 2fd62bcaa861 -->
<!-- note_type: AnkiOpsQA -->
<!-- tags: french geography -->
Q: What is the capital of France?
A: Paris
E: Located on the River Seine.
M: Paris has an estimated population of over 2 million within city limits.
```

## New Flashcards

New flashcards should not have the `<!-- note_key: ... -->` and the `<!-- note_type: ... -->` comments. AnkiOps will generate them automatically when `ankiops fa` is run.

Example of new flashcard:

```markdown
Q: What is the capital of France?
A: Paris
E: Located on the River Seine.
M: Paris has an estimated population of over 2 million within city limits.
```

## Flashcard Types

### AnkiOpsQA

Identifying fields:

* `Q:` Question
* `A:` Answer

Optional fields:

* `E:` Extra
* `M:` More

Example:

````markdown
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
M: Here, the notation is called "Big O" notation, which describes the upper bound of the time complexity.
````

### AnkiOpsReversed

Identifying fields:

* `F:` Front
* `B:` Back

Optional fields:

* `D:` Divider: To provide additional text between the front and the back
* `E:` Extra
* `M:` More

Example:

```markdown
F: Paris
D: Give capital or country name.
B: France
E: Paris is the capital city of France, located on the River Seine.
```

### AnkiOpsChoice

Options are **automatically shuffled** during reviews. Because options appear in a random order each time, choices like *"all of the above"* should be avoided. Choices with multiple correct answers should not have any option that is a superset of the correct answers (e.g., if the correct answers are `C1` and `C2`, then `C4` should not be *"C1 and C3"*), simply use commas to separate the correct options.

Identifying fields:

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

```markdown
Q: Which of the following are **terrestrial** (rocky) planets in our solar system?
C1: Mercury
C2: Jupiter
C3: Mars
C4: Neptune
A: 1,3
E: Jupiter and Neptune are gas/ice giants.
```

### AnkiOpsCloze

In standard Cloze deletion, when testing a specific cloze index (e.g., `c1`), all deletions with that same index (e.g., multiple `{{c1::...}}` deletions) are hidden simultaneously and tested together on a single card. Other cloze indices (e.g., `{{c2::...}}`) remain visible as plain text on the front of the card.

Identifying fields:

* `T:` Text: With Anki cloze syntax (i.e. `{{c1::Answer::Hint}}`, or `{{c1::Answer}}` if no hint is needed)

Optional fields:

* `E:` Extra
* `M:` More

Example:

```markdown
T: During photosynthesis, plants absorb {{c1::carbon dioxide::gas}} and {{c1::water::liquid}} to produce {{c2::glucose}}.
E: Both inputs share c1 so Anki tests them together on Card 1, while c2 tests the output separately on Card 2. On Card 1, c2 remains visible as plain text. And on Card 2, c1 remains visible as plain text.
```

### AnkiOpsClozeHideAll

Unlike standard Cloze deletion, `AnkiOpsClozeHideAll` hides **all other cloze deletions** on the front of the card when testing a specific index. Sibling clozes (e.g. `c2`) will appear as a solid rectangle so they do not give away context clues for the active cloze (e.g. `c1`). If multiple clozes share the same index (e.g. two `c1` deletions), both will be hidden and tested simultaneously while `c2` stays masked as well.

Identifying fields:

* `THA:` Text: With Anki cloze syntax (i.e. `{{c1::Answer::Hint}}`, or `{{c1::Answer}}` if no hint is needed)

Optional fields:

* `E:` Extra
* `M:` More

Example:

```markdown
THA: During photosynthesis, plants absorb {{c1::carbon dioxide::gas}} and {{c1::water::liquid}} to produce {{c2::glucose}}.
E: On Card 1, c1 hides both inputs as active blanks while masking glucose (c2) behind a solid rectangle so it cannot spoil the answer.
```

### AnkiOpsInput

Identifying fields:

* `Q:` Question
* `I:` Input: Answer for the question (requires typing out the exact answer string)

Optional fields:

* `E:` Extra
* `M:` More

Example:

```markdown
Q: What Git command is used to stage all modified files in the current directory?
I: git add .
E: Alternatively, `git add -A` stages across the whole repo.
```

### AnkiOpsImageOcclusion

I'm not really sure how this is used.