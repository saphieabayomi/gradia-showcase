# Gradia: design case study

> **Status:** design phase complete for v0.1, build in progress.

![Gradia hi-fi screens: Home, Catalogue, Reader with word sheet, Library](images/hifi-screens.png)

## The problem

Most language apps teach in drills: flashcards, streaks and isolated sentences. People who love reading already have a better teacher, which is stories. But a book in a new language is a wall: on page one, everything is unknown.

**Gradia** is a reading app that lets you learn a language through classic books you'd enjoy anyway. Your first pages are almost all in your language, with a few words swapped into the new one. As you keep reading, book after book, more of the text switches over and the grammar arrives in the order a course would teach it. Your progress travels with you, so every page sits just above where you are and you never hit the wall.

Luxembourgish is the first language, French follows, and the product is designed to be language-agnostic.

## Who it's for

Adults who love books and are new, or nearly new, to a language. Typical readers are people who moved country, partners of native speakers and returning heritage learners. They read on the sofa or the commute, in short sessions, and they've never heard of "progressive translation".

That last point shaped many of the decisions below. **Every screen has to work for someone meeting the concept for the first time.**

## Two learning ideas behind it

- **Comprehensible input** (Stephen Krashen): we acquire language by understanding messages slightly above our level, not by memorising rules.
- **Progressive translation:** the new language grows gradually as you read, first its words, then its grammar, across every book you read, so the input stays comprehensible as the reader grows.

## Wireframes

![Wireframes: getting started and browsing](images/wireframes-getting-started.png)
![Wireframes: reading, library and resources](images/wireframes-reading.png)

## Key decisions

### 1. Don't ask people to choose a level they can't judge yet

The first design asked new readers to pick how much of the new language to start with. Iterations on the wording didn't fix it, because the problem wasn't the copy: **people can't judge a level for a reading method they haven't tried.**

I looked at how other products handle this: games that adapt quietly, Kindle's Word Wise slider, Babbel's Toucan extension, and the placement tests in Duolingo and Busuu. From those I set four principles:

- **Don't ask before they can answer:** ask once they've read a chapter, not on day one.
- **Show, don't describe:** any control changes the real page, so readers see the effect.
- **Start gently, change any time:** everyone begins at an easy level, and adjusting is always one tap away, with nothing lost.
- **Talk about feelings, not percentages:** when adjusting, readers say "too easy" or "a bit much", never "15%".

**Outcome:**
- Everyone starts gently.
- A **live slider** in the reading settings changes the real page as you drag it, so readers can adjust whenever they like.
- After chapter 1 only, one check-in asks "How did that feel?"
- A "tap the words you know" check is planned for later, to suggest a setting and pre-fill the word bank.


### 2. Marked words must look neutral, never "right" or "wrong"

Red, orange and pink read as errors, and green reads as correct, but a marked word is neither. It just means "new language here". Marked words use **cobalt with an underline and a faint tint**, so they never rely on colour alone. That covers colour-blind readers and the option to turn marking off.

![Word marking: red reads as a mistake, green as correct, cobalt as simply new language](images/word-marking.png)

The mark also fades as a word is learnt: a **new** word gets the underline and tint, a word you're **still learning** a plain underline, and a **known** word a dotted one. Every word in the new language stays tappable, and fewer strong marks on a page quietly shows progress. An earlier version used small dots and a key at the bottom of the page; if a page needs a key, the marks aren't doing their job, so the meaning is taught once during onboarding instead.

![Word states: new, still learning and known](images/word-states.png)

### 3. Tapping a word never leaves the story

Tapping a word opens a bottom sheet with:
- the word with its article ("d’Buch") and its gender
- the original English sentence, with the matching words underlined
- any grammar rule it introduces

The reader never leaves the page, so the reading flow is protected. Rules aren't marked in the text at all: they simply appear in the card of the word that brings them, so there's nothing extra to decode. The card has no buttons either. Earlier drafts asked readers to rate each word ("I knew it", "Still learning"), which made reading feel like homework. The app learns from taps instead: a word you keep tapping is still being learnt.

### 4. Your words follow you

Words you've met in one book carry into the next, so a second book doesn't start from zero. The first design asked a three-way question at the start of every book. It was accurate but confusing, and it asked readers to understand the system before they'd felt it. Now there's no question: the happy path just happens, with one quiet line on the book sheet ("Your words come with you") and a way to switch it off in the reading settings.

The principle behind it runs through the whole app: **show the outcome, not the mechanics.** Gradia quietly decides what each page should hold, and readers never need to be told how. Progress is shown in the same spirit, as a single line per book: "18% Luxembourgish now".

### 5. Balancing two languages on one page

Every language has its own structure and nuances, so swapping words one for one doesn't work: it either breaks the English or teaches a version of the new language that doesn't exist. Each page has to find the line between the two, and that line is tuned for every language Gradia teaches. The aim is always the same: whatever switches should help the reader learn, and nothing should switch just because it can.

### 6. Progress across your reading, not within one book

An early version promised that every book would end mostly in the new language. That would make the grammar follow the book instead of the learner. In a language class, word order comes early and the past tense much later, so a first-time reader shouldn't meet the past tense in their first book, and maybe not in their second or third. Gradia follows the learner instead: grammar arrives in the order a course would teach it, and each book picks up where the reader is now.

## Visual design

**Brief:** playful and bright, but calm and slightly editorial, with a warm, bookish feel.

- **Colour:** paper background, night-ink text, a lilac brand colour, cobalt for marked words, dusk and moss for support, plus ochre, terracotta, burgundy, plum and glow as accents. The accents appear only in illustration and book spines, never in UI states.
- **Type:**
  - Fraunces for headings, a soft serif with character
  - Literata for reading, designed for long-form e-reading
  - Inter for the interface
- **Surfaces:** flat paper with soft two-layer shadows, no texture and no hard shadows.
- **Illustration:** covers and spines are hand-illustrated (my own work in progress), with titles set as real text so they stay accessible and translatable.

![Final style system](images/style-system.png)

---

© 2026 [saphieabayomi](https://github.com/saphieabayomi). All rights reserved.
