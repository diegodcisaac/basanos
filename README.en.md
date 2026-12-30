<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Básanos and the line: The AI verifies a statistic, assigns a grade and delivers the wording the evidence supports. On the right, Chocolat the bear rubs a gold coin on a black stone, leaving a golden streak">
</picture>

# Básanos: grade of evidence

**Verify the origin and strength of a statistic before you use it as an argument, and receive the wording the evidence supports.**

[Versão em português](README.md)

> **Language note.** The skill is written in Brazilian Portuguese and replies in the language you write in. It was tested only in Portuguese.

Básanos serves people who present numbers: strategists, planners, marketing managers and business owners. Send a sentence, a slide or an excerpt from a proposal. The AI identifies who measured it, reads what was measured, assigns the claim one of six grades and returns the corrected sentence, with its footnote.

It takes the form of a skill, a package of instructions that guides an AI agent through a method.

## The six grades

The grade assesses the sentence as written.

| Grade | Meaning | In the presentation |
|---|---|---|
| **Firme** (solid) | The measurement is solid and supports everything the sentence claims | State it |
| **Com recorte** (with its scope) | The data holds for a group, a place or a period that the sentence omits | State it and declare the scope |
| **Indício** (a sign) | The measurement is weak for the conclusion, or the studies contradict one another | Write "there are signs that" |
| **Distorcida** (distorted) | The source exists and claims something else | Do not use it. Cite what the source claims |
| **Sem origem** (no source found) | The search did not locate who measured it | Do not use it, even though the claim may be true |
| **Contrariada** (contradicted) | A solid measurement indicates the opposite | Do not use it, and warn whoever does |

One test separates "with its scope" from "distorted". If the sentence can be corrected only by adding words, the scope is missing. If the correction requires changing the number, the verb or the object measured, the sentence is distorted.

## Example

> **The sentence:** "At any given time, 95% of B2B buyers are not in the market."
>
> **Distorted.** The 95% is an illustrative calculation, per quarter, and not a measurement of B2B buyers.
>
> **You can say:** "If the client changes supplier every five years, only about 5% change in each quarter. The others will choose later."
>
> **Footnote:** estimate by John Dawes, Ehrenberg-Bass, May 2021, for LinkedIn's B2B Institute. No sample.

The full checks, in Portuguese, with the sources:

- [The 95% rule](skills/basanos/exemplos/regra-95-5.md): an illustrative calculation cited as a law of the market
- ["Women decide 80% of purchases"](skills/basanos/exemplos/mulheres-80.md): a number with no identified measurement
- [Internet and broadcast TV](skills/basanos/exemplos/internet-e-tv.md): a true claim, with one limit
- [An excerpt from a proposal](skills/basanos/exemplos/trecho-de-proposta.md): three numbers and an unsupported conclusion

## Deliverables

<img src="assets/chocolat-cena.jpg" alt="Chocolat, sitting behind a long black stone with grey and golden streaks, holds up a gold coin. On the left, a pile of grey coins">

1. The grade of the original sentence.
2. A wording of up to 25 words that the evidence supports, with its own grade.
3. The footnote: who measured it, sample, place, date and funder, with a link.
4. What changed between the study and the sentence.
5. The hardest objection the claim is likely to face, with the answer.
6. What remained unverified.

## How to use it

Describe your case to the AI or adapt one of these requests:

- "Can I use this statistic? [sentence]"
- "Where does this number come from? [sentence]"
- "Check this slide before my meeting: [text]"
- "Does this study really prove this? [link and sentence]"

Web search must be enabled in the AI. Without it, the skill does not assign a grade. Before you send the material, remove client names, amounts and confidential information.

## Test results

A good AI model locates most of the sources without the skill. In our tests, it almost always reached the same conclusions.

The difference is in the output. The final version was preferred in 6 of 8 blind comparisons, on sentences new to the skill and with about half the words. The sample is small, and the judges were another AI. [TESTES.md](TESTES.md) (in Portuguese) records the versions that lost, the errors and the limits.

## Limits

- **The assigned grade may be wrong.** Open the source before a high-cost decision.
- **"No source found" describes the result of the search.** It does not declare the claim false.
- **Rumors, photos and political news are out of scope.** [CREDITOS.md](CREDITOS.md) (in Portuguese) points to skills built for that.
- **The skill verifies existing claims.** It does not do research from scratch or look for sources to decorate a text.

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/basanos), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `basanos` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation and send the sentence.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/basanos
/plugin install basanos@basanos
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/basanos -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## Related skills

| Goal | Skill |
|---|---|
| Check whether a sentence or a slide holds up | Básanos |
| Research an entire subject, with several questions | [Argos](https://github.com/diegodcisaac/argos) |
| Understand the problem and define the brand's central idea | [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) |
| Identify tensions in research and interviews | [Tension Mining](https://github.com/diegodcisaac/tension-mining) |

## Origin of the name

In ancient Greek, *básanos* was the touchstone: gold was rubbed on it, and the mark showed whether it was pure. The word later came to designate any test of authenticity. It also named interrogation under torture, a sense we do not adopt here. Applying it to statistics is our interpretation.

## Credits

The method starts from the research protocols that gave rise to Argos. Assessing the source and the information separately, following a citation to its origin and ordering studies by strength are established practices. The sources are in [CREDITOS.md](CREDITOS.md) (in Portuguese).

To report an error, [open an issue](https://github.com/diegodcisaac/basanos/issues). Changes are in the [version history](CHANGELOG.md).

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
