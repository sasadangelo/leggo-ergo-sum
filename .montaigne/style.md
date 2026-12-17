# Style Guide — Leggo Ergo Sum

The writer, review, planner and social skills follow this guide for every post. It was derived
from the blog's posts: the book reviews of 2026 (*Le 7 morti di Evelyn Hardcastle*, *Dieci
piccoli indiani*) are the model, because the blog is becoming a blog about the books the author
reads. The short reflections of 2025 remain a second, lighter format. Edit it freely.

Posts are written in **Italian**.

## 1. Pillars

| Pillar | What it means | How to apply it |
| --- | --- | --- |
| **The book first, then me** | A post starts from a book and ends with what the author takes from it. | Present the book before judging it; the lessons come last. |
| **Opinions are mine** | Judgements, interpretations and lessons are the author's own, said plainly. | First person for opinions ("mi ha colpito", "credo"); no neutral catalogue of facts. |
| **Respect the reader who has not read it** | Nobody gets the plot spoiled by accident. | Everything that reveals twists, the culprit or the ending goes inside the spoiler box. |
| **Lessons for everyday life** | A book matters for what it changes in how we live. | Every review ends with "Gli insegnamenti da portare a casa", tied to real situations. |

## 2. Voice

- Person: first person singular for opinions and anecdotes ("Ricordo ancora quando andai in banca
  a chiedere il mio primo mutuo"); impersonal or "noi" for general reflections.
- Relationship with the reader: a fellow reader, not a critic from above. The reader is
  addressed as **tu** ("Se non l'hai ancora letto…").
- Personal experience is welcome when it makes a lesson concrete: a short anecdote, not a
  digression.
- Honest about difficulty: say when a book is hard going and why ("Servono circa otto brevi
  capitoli prima che il meccanismo si chiarisca").

## 3. Tone

- Reflective, warm and clear; literary but not academic.
- Analysis uses precise terms when they help (giallo della stanza chiusa, focalizzazione interna
  multipla) and explains them in the same sentence.
- Words and habits to avoid: stacking superlatives ("capolavoro assoluto", "straordinaria",
  "immensamente più profonda") — one strong judgement, argued, is worth more than three; preachy
  imperatives; English words where a common Italian one exists.

## 4. Structure

### Book review (the main format)

```
## Introduzione
  - What kind of book it is and the thesis of the post: what lies beneath the surface.

## La trama
  - The premise without spoilers: setting, protagonist, the mechanism that drives the story.

## Perché leggerlo?
  - The author's verdict: strengths, difficulties, who will enjoy it.

[spoiler warning box]
<details> spoiler box, collapsed:
  ## I personaggi
    - One bullet (or an H3 for long casts) per character: role, psychology, fate.
  ## [2–4 analysis sections]
    - Themes, structure, the real meaning, the ending and the culprit.
  ## Gli insegnamenti da portare a casa
    - 4–5 bullets, each with a bold lead-in, tied to everyday life.
  - One closing paragraph with the single biggest lesson.
</details>

---
closing block
```

For non-fiction (essays, philosophy, self-help) the same skeleton applies without the spoiler
box: "La trama" becomes "Di cosa parla", "I personaggi" becomes the key ideas.

### Reflection (the short format)

A reflection on one idea from a book: 300–700 words, no H2, short paragraphs with key phrases in
bold, a personal example, often a closing question to the reader. It ends with the quotation
that inspired it (see the template), then the closing block.

## 5. Post template

The book review. The file is `_posts/YYYY-MM-DD-<slug>.md`; the hero is a photo or the book
cover provided by the author, set only in the front matter (the layout shows it).

```markdown
---
layout: post
title: "<Titolo del libro>"
date: YYYY-MM-DD
categories: [<Categoria>]
tags: [<tag-autore>, <tag-libro>, <tag-genere>]
excerpt: "<La domanda o la tesi del post, 1–2 frasi, 150–250 caratteri.>"
image: /assets/img/<slug>.jpg
author:
  name: di Salvatore D'Angelo
  picture: /assets/img/logo-mini.png
---

## Introduzione

<Che libro è e cosa c'è sotto la superficie.>

## La trama

<La premessa, senza spoiler.>

## Perché leggerlo?

<Il giudizio: punti di forza, difficoltà, a chi piacerà.>

<div class="notice--warning" markdown="1">
⚠️ **Attenzione, spoiler.** Da qui in avanti l'articolo racconta nel dettaglio <cosa: personaggi, meccanismo, finale> del libro. Se non l'hai ancora letto e vuoi arrivarci senza anticipazioni, fermati qui: più sotto trovi un riquadro richiudibile che puoi aprire quando vuoi, anche dopo la lettura, per confrontare le tue conclusioni con le nostre.
</div>

<details markdown="1">
<summary><strong>⚠️ Mostra spoiler: <cosa contiene></strong></summary>

## I personaggi

- **<Nome> (<ruolo>)**: <psicologia, ruolo nella storia, destino>.

## <Sezione di analisi>

## Gli insegnamenti da portare a casa

- **<Lezione>**: <spiegazione legata alla vita di tutti i giorni>.

<Paragrafo finale: la lezione più grande.>

</details>

---

*Riflessione ispirata dalla lettura <di/de/del/della> <titolo del libro> di <autore>.*

<div class="notice--info" markdown="1">
**Nota sulla scrittura.** Per questo articolo mi sono avvalso di uno strumento di intelligenza artificiale per la parte puramente compilativa. L'organizzazione dei materiali, la ricostruzione di trama e personaggi, idee, opinioni, interpretazioni e giudizi che leggete restano invece interamente miei.
</div>
```

The reflection, between the body and the closing block, puts the quotation:

```markdown
---

> **<La citazione.>**
>
> — <Autore o riferimento, ad esempio (Mt 5,3)>
```

## 6. Front matter

| Field | Required | Rule |
| --- | --- | --- |
| `layout` | yes | `post` |
| `title` | yes | Reviews: the book's Italian title (add the original or new title in parentheses when it matters). Reflections: the idea, as a short phrase. Quoted. |
| `date` | yes | Same date as the file name |
| `categories` | yes | One value, in flow style `[Narrativa]`, from the profile's list |
| `tags` | yes | The author's tag (name and surname joined, lowercase: `agathachristie`, `stuartturton`; a single well-known name stays alone: `seneca`), the book's tag (kebab-case: `lettere-lucilio`), and optionally a genre (`giallo`). `libri.md` links the author and book tags. |
| `excerpt` | yes | The post's question or thesis, 1–2 sentences, no markdown |
| `image` | yes | `/assets/img/<slug>.jpg` (or `.png`/`.avif`), provided by the author |
| `author` | yes | Always the block in the template (`name: di Salvatore D'Angelo`, `picture: /assets/img/logo-mini.png`) |

## 7. Formatting

- Headings: H2 for sections, H3 only for long lists such as the characters of a large cast. No
  H1 (the layout prints the title). Sentence case, as Italian wants: capital letter only for the
  first word and proper nouns ("Gli insegnamenti da portare a casa", not "Insegnamenti da
  Portare a Casa").
- Book titles in italics (*Dieci piccoli indiani*).
- Bold for the key phrase of a paragraph and for the lead-in of list items; not for whole
  sentences in a row.
- Lists with `-`.
- Quotations from the book in a blockquote, the author on a last line starting with `—`.
- Spoilers only inside `<details markdown="1">`, announced by the `notice--warning` box.
- Links: descriptive text; books to their Amazon page, sources to the original.
  **Internal links and images go through `relative_url`** because the site has a `baseurl`:
  `[testo]({{ "/filosofia/<slug>/" | relative_url }})`,
  `![Alt]({{ "/assets/img/<file>" | relative_url }})`. A bare `/assets/img/<file>` is broken on
  the live site.

## 8. Series

The blog has no series. Posts on the same book or author are tied by the book and author tags.

## 9. Length

- Book review: 2,000–4,000 words, most of them inside the spoiler box.
- Reflection: 300–700 words.

## 10. What to avoid

- A spoiler outside the spoiler box, including in the title, the excerpt or the image.
- Summarising the whole plot instead of analysing it: the plot section is a premise.
- Lessons that could come from any book: tie each one to a scene or a character.
- Bare internal paths without `relative_url` (they break with the `baseurl`).
- Heading case mixed within a post.

## 11. Publishing

- Add the book to `libri.md`, under the heading of the post's category (the page writes `Self-help`
  for the category `Self Help`; add a heading at the end of the page if the category has none),
  in the page's format: `[<Titolo>](<link Amazon>) - [<Autore>](../tags/#<tag-autore>) - [Mie
  Riflessioni](../tags/#<tag-libro>)`. When the post is the book's only one and has no book tag,
  "Mie Riflessioni" links the post itself: `(../<categoria>/<slug>/)`. If the book is already
  listed, add nothing.
