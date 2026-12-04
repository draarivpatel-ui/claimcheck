# ClaimCheck Devpost Submission

## Links

- Live demo: <https://aariv.xyz/claimcheck/>
- Source code: <https://github.com/draarivpatel-ui/claimcheck>
- Demo video: `video/demo.mp4` in the repository
- Screenshots: `screenshots/01-verify-dam.png`, `screenshots/02-correlation.png`, `screenshots/03-second-reader.png`

## Inspiration

I write study notes by copying sentences out of readings and compressing them into bullets. The compression is where errors enter: a year moves by one digit, "9 gates" becomes "12 gates", "associated with" becomes "causes", and "may shorten" becomes "shortens". Spell-check catches none of it. Asking a model to check the notes can help, but the answer can change between runs and usually does not identify the exact character span behind a verdict.

ClaimCheck is the narrow tool I wanted: paste the passage and the bullets, then inspect a deterministic table that says whether each checkable atom is supported, contradicted, or absent from the passage.

## What it does

ClaimCheck atomizes every claim into numbers, dates, named entities, and causal assertions. For each atom it returns one of three honest verdicts:

- `SUPPORTED`: a passage span agrees with the atom
- `UNSUPPORTED`: a passage span disagrees with the atom
- `UNVERIFIABLE-IN-TEXT`: no passage span can judge the atom, because silence is not disproof

Every row shows the exact claim and passage spans, the rule that fired, and a one-line fix. The headline number is labeled a rule-coverage score, not a truth score: it is only the share of atoms marked `SUPPORTED`.

A Second Reader mode compares a revised claim list against the same passage. It pairs atoms by bullet position, type, and order, then surfaces flipped verdicts, added and removed atoms, and the score delta. Three synthetic samples demonstrate drifted figures, moved dates, correlation written as causation, hedged causation, and spelled-out numbers.

The first screen now includes a one-click **Run 30s Judge Demo** button. It loads a synthetic insurance claim audit, runs the same `analyze` and `diffAnalyses` engine paths as the manual workflow, and renders a live proof card above the fold. In the demo the unrepaired draft measures 71% rule coverage and the repaired draft measures 86%, with the verdict flips and rule names shown beside the jump.

## How I built it

The app is plain HTML, CSS, and ES modules with zero dependencies. The same `src/` modules run in the browser and under Node's built-in test runner. There is no runtime network call, API key, backend, or model.

The implementation favors offsets and inspectability. Atomization returns exact `{start, end}` spans into the original claim. Rules return exact evidence spans into the passage. Tests slice those spans back out of the source strings, so the UI cannot drift away from the underlying evidence. Eighteen documented rules cover numeric consistency, date ordering, entity mention, and causal language.

## Challenges

- **Atomization without a parser.** Numbers, years, entities, and causal cues compete for the same characters. Dates are extracted before numbers, entities before causal cues, and overlapping atoms are rejected.
- **Honest silence.** A missing name or year is not evidence against a claim. Splitting `UNVERIFIABLE-IN-TEXT` from `UNSUPPORTED` keeps the score meaningful.
- **Revision diffing.** Matching atoms by text makes every edit look like a deletion plus an addition. Positional pairing keeps reworded bullets aligned, with the reordering limit documented.
- **Hedges and causal verbs.** A passage can contain both "may" and "shorten". Hedge detection runs before causal support so a weak source cannot support a flat claim.

## Accomplishments

- 81 deterministic tests cover positive, negative, and boundary cases for every rule, exact span offsets, revision diffs, malformed input, score math, escaping, and the static server.
- The demo samples are fully synthetic and auditable by hand.
- The UI states its limits beside the score: rules are not semantics, the passage is the only source, coverage is not truth, and silence is not disproof.
- The application ships a strict content security policy with `connect-src 'none'` and makes no runtime network request.

## What I learned

Deterministic tools earn trust by being inspectable. Printing the evidence span and rule id mattered more than adding another heuristic. Most note-taking errors are mechanical - a digit, a year, a name, or a verb - and that is exactly where cheap rules can beat an expensive model. A metric that cannot be explained is worse than no metric, so "rule-coverage score, not truth" is the most important label in the app.

## What's next

- Unit-aware conversion beyond the existing numeric-scale handling, such as acres and hectares
- More local hedge scoping instead of whole-sentence hedge effects
- A command-line report for writing repositories and pre-commit checks
- Exportable Markdown evidence reports for a second reader

## AI disclosure

The code, tests, sample passages, README, Devpost copy, and demo narration were produced with AI assistance (Claude Code) and reviewed by the entrant. **The application itself uses no AI model at runtime**: every verdict is produced by the deterministic functions in `src/rules.js`. All three sample passages are synthetic.
