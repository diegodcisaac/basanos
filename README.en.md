<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Básanos and the line: The AI checks a statistic, grades it and gives you the sentence you can say. On the right, Chocolat the bear rubs a gold coin on a black stone, leaving a golden streak">
</picture>

# Básanos: grade of evidence

**Check a statistic before it becomes an argument, see how well it holds up, and leave with the sentence you can say in the meeting.**

[Versão em português](README.md)

It is for people who present numbers: strategists, planners, marketing managers, business owners. You paste a sentence, a slide or a paragraph from a proposal. The AI looks for whoever measured it, reads what was measured, gives it a grade in words and returns a corrected sentence with its footnote.

The skill is written in Portuguese and answers in the language you write in. We tested it only in Portuguese.

## Why Básanos

In ancient Greek, *básanos* was the touchstone: gold was rubbed on it, and the mark showed whether it was pure. The word came to mean any test of whether something is genuine. It also named interrogation under torture, a sense we leave out. The link with numbers is our reading: before you repeat a statistic, rub it on the stone.

## Try it

- "Can I use this statistic? [sentence]"
- "Where does this number come from? [sentence]"
- "Check this slide before my meeting: [text]"
- "Does this study really prove this? [link and sentence]"

Remove client names, figures and anything confidential before you send it. The AI needs web search. Without it, the skill gives no grade.

## The six grades

| Grade | What it means | In the meeting |
|---|---|---|
| **Firme** (solid) | The measurement is good, and the sentence says no more than it does | Say it |
| **Com recorte** (with its scope) | True for a group, place or time that the sentence hides | Say it with the scope attached |
| **Indício** (a sign) | The measurement is weak for that conclusion, or studies disagree | Say "there are signs that" |
| **Distorcida** (distorted) | The source exists and says something else | Don't use it. Use what the source says |
| **Sem origem** (no source found) | Nobody shows the measurement | Don't use it. It may still be true |
| **Contrariada** (contradicted) | A good measurement shows the opposite | Don't use it, and warn whoever does |

The test between "with its scope" and "distorted": can you fix the sentence only by adding words? If you have to change the number, the verb or the thing measured, it is distorted.

## See it work

<img src="assets/chocolat-cena.jpg" alt="Chocolat, sitting behind a long black stone with grey and golden streaks, holds up a gold coin. On the left, a pile of grey coins">

> **The sentence:** "At any given time, 95% of B2B buyers are not in the market."
>
> **Distorted.** The 95% is an illustrative calculation, per quarter, and not a measurement of B2B buyers.
>
> **You can say:** "If the client changes supplier every five years, only about 5% change in each quarter. The others will choose later."
>
> **Footnote:** estimate by John Dawes, Ehrenberg-Bass, May 2021, for LinkedIn's B2B Institute. No sample.

Full checks, in Portuguese, with sources: [the 95% rule](skills/basanos/exemplos/regra-95-5.md), ["women decide 80% of purchases"](skills/basanos/exemplos/mulheres-80.md), [internet and broadcast TV](skills/basanos/exemplos/internet-e-tv.md), [a paragraph from a proposal](skills/basanos/exemplos/trecho-de-proposta.md).

## What the tests showed

A good AI already finds most of the sources without the skill. In our tests it reached almost always the same conclusions.

What changes is the delivery. The final version was preferred in 6 of 8 blind comparisons, on sentences the skill had not seen before, with about half the words. The sample is small, and the judges were another AI. The versions that lost, the mistakes and the limits are in [TESTES.md](TESTES.md) (Portuguese).

## What it does not do

- **It does not guarantee the grade is right.** Open the source before an expensive decision.
- **It does not call false what it could not find.** "No source found" is about the search.
- **It does not check rumours, photos or political news.**
- **It does not do research from scratch** or look for sources to decorate a text.

## Install

In the Claude app: click **Code**, then **Download ZIP**, unzip it, compress the folder `skills/basanos`, and upload it in **Plugins** or in **Customize > Skills**. See the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

In Claude Code:

```
/plugin marketplace add diegodcisaac/basanos
/plugin install basanos@basanos
```

In other agents, with [Node.js](https://nodejs.org) 22.20 or newer:

```bash
npx skills add diegodcisaac/basanos -g
```

## Credits, author and licence

Sources and prior work are in [CREDITOS.md](CREDITOS.md). Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures. [MIT](LICENSE).
