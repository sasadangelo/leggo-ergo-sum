# Style Reference — Leggo Ergo Sum

Short excerpts from the blog's posts, with why they work (or do not), grouped by the sections of
`style.md`. The writer and review skills use them as examples of the voice.

## Pillars — the book first, then me

> A una prima, superficiale lettura, *Le 7 morti di Evelyn Hardcastle* di Stuart Turton si
> presenta come un puzzle diabolicamente complesso, un classico giallo della stanza chiusa
> riletto attraverso il prisma dei viaggi nel tempo e del ciclo temporale. Tuttavia, fermarsi
> alla sola risoluzione del mistero significa scalfire appena la superficie di un'opera
> immensamente più profonda.

*Le 7 morti di Evelyn Hardcastle*, Introduzione. **Works:** the opening says what the book looks
like and announces the thesis of the post (there is more beneath the surface) in two sentences.
**Could be better:** "immensamente più profonda" is one superlative too many; the thesis stands
on its own.

## Voice — first person and personal experience

> Ricordo ancora quando andai in banca a chiedere il mio primo mutuo. I pensieri si rincorrevano
> come cavalli impazziti: "E se non riesco a pagarlo?", "E se perdo il lavoro?", "E se ho
> sbagliato tutto?". Quanta ansia ho prodotto, quanta energia consumata… per nulla.

*Memoria e immaginazione*. **Works:** Seneca's idea (we suffer more in imagination than in
reality) becomes concrete through one short, honest anecdote. This is the kind of personal
example the lessons of a review need.

> **Io sono fatto così:** tendo a parlare poco di me, anche con chi mi è vicino.

*Quel che si dice agli amici, e quel che si tace*. **Works:** the author takes a position about
himself before generalising.

## Voice — honest about difficulty

> Servono circa otto brevi capitoli prima che il meccanismo si chiarisca del tutto e il lettore
> entri davvero nel vivo della storia — ed è una lettura così densa di dettagli che rallentare
> il ritmo o interromperla per qualche giorno rischia di far perdere il filo.

*Le 7 morti di Evelyn Hardcastle*, Perché leggerlo?. **Works:** a concrete, useful warning (how
many chapters, what to avoid) instead of a generic "it is a difficult book".

## Tone — precise terms, explained

> È la tecnica che i critici chiamano **focalizzazione interna multipla e alternata**. In questo
> modo la voce narrante penetra nei pensieri di ciascuno dei dieci presenti, mostrando il
> progressivo sgretolarsi della loro tenuta psicologica.

*Dieci piccoli indiani*. **Works:** the technical term is named once, in bold, and explained by
its effect on the reader in the next sentence.

## Structure — spoilers behind a door

> ⚠️ **Attenzione, spoiler.** Da qui in avanti l'articolo racconta nel dettaglio il destino di
> ogni personaggio e l'identità del colpevole. Se non hai ancora letto il libro e vuoi arrivarci
> senza anticipazioni, fermati qui: più sotto trovi un riquadro richiudibile che puoi aprire
> quando vuoi […]

*Dieci piccoli indiani*. **Works:** says exactly what is behind the box and lets the reader
choose. Every review keeps this pattern.

## Structure — lessons tied to the book

> - **Vedere il mondo da diverse angolazioni**: abitare otto menti differenti insegna l'empatia
>   radicale. Capire le debolezze, i punti ciechi e le ragioni degli altri è l'unico modo per
>   comporre un quadro completo della verità.

*Le 7 morti di Evelyn Hardcastle*, Gli insegnamenti da portare a casa. **Works:** the lesson
comes from the book's own mechanism (eight hosts, eight minds), not from a generic list of
virtues; bold lead-in, then the explanation.

## Reflection — the short format

> Eliminando l'ego, ci rimane la realtà. Ciò che rimpiazza l'ego è l'umiltà.
> […]
> **Voi cosa sceglierete?**
> **Chi sarete?**

*L'ego è il nemico*. **Works:** short sentences, contrasts, a closing question. **Note:** this
older post addresses the reader as "voi"; the blog now uses "tu".

## What to avoid

> ![Ritorno sull'Investimento dell'Indice S&P](/assets/img/sp-return.png)

*L'arte di investire*. **Does not work:** a bare path ignores the site's `baseurl`, so the image is
broken on the live site. Use `{{ "/assets/img/sp-return.png" | relative_url }}`.

> ## Insegnamenti da Portare a Casa: Il Valore Morale dell'Opera

*Dieci piccoli indiani*. **Does not work:** English-style Title Case, while the other headings of
the same post are in sentence case. Use "Gli insegnamenti da portare a casa".
