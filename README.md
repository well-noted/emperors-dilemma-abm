# The Emperor's Dilemma

An agent-based model of how a norm that almost nobody believes in can still take over a population: a NetLogo translation of Aman Bihari's Mesa model.

Version 1.0.0 · Apache License 2.0 · Thomas Tuoti

<p>
<img src="info/after-setup.png" alt="The view after setup: a light gray grid with a few pale blue cells scattered over it." width="340">
<img src="info/after-24-steps.png" alt="The view after 24 steps: most of the grid is dark gray." width="340">
</p>

<sup>*After `setup` (left) and after 24 steps (right), `random-seed` 1, every setting at its default. Rendered by NetLogo 7.0.4.*</sup>

## What it is

Most agents privately reject the norm, and a few true believers support it. Every agent watches its eight neighbors. When enough of them enforce the norm, an agent gives in and complies; when the pressure is stronger still, it begins to enforce the norm on others -- even though it privately rejects it. That last behavior is called false enforcement.

The idea and the rules come from Centola, Willer, and Macy (2005).

## Run it

You need [NetLogo](https://ccl.northwestern.edu/netlogo/) 7.0.4 (free) or the [Logos app](https://github.com/well-noted/Logos). Open `emperor_dilemma.nlogox`, press `setup`, then `go`. The Info tab inside the model file has the full guide.

The settings:

- `fraction-true-believers`: the share of agents who support the norm.

- `k`: what it costs an agent to enforce.

- `homophily`: whether the true believers start in one cluster or scattered.

The colors:

| Color | What the agent is doing |
|---|---|
| dark gray | complies with the norm, and enforces it |
| pale blue | complies with the norm, but does not enforce it |
| black | does not comply, and enforces against the norm |
| light gray | does not comply, and does not enforce |

## Where it came from

This model was translated from the Mesa model `emperor_dilemma` deterministically: a compiler read the Python source and wrote the NetLogo code by fixed rules, so the same source always gives the same NetLogo code. No language model took part in the translation, and nobody has edited the code or the interface by hand. Only the Info tab was written afterward.

The compiler is being tested for an upcoming version of the [Logos modeling software](https://github.com/well-noted/Logos).

The source is in the Mesa project's collection of examples, [at commit `4b6ab1d7`](https://github.com/mesa/mesa-examples/tree/4b6ab1d7c9a8c35d4792c14b822a4765a27b91a0/examples/emperor_dilemma).

## How well it matches Mesa

The original Mesa model and this translation were run many times each, and their results were compared. **No difference was detected.**

| Settings | Runs in each tool | Tests with no difference detected | Smallest p-value |
|---|---|---|---|
| the model's own | 20 | 30 of 30 | 0.0123 |
| the model's own | 500 | 30 of 30 | 0.2576 |
| `homophily` on | 20 | 30 of 30 | 0.0335 |
| a grid of 40 by 25 | 20 | 30 of 30 | 0.1745 |

The match is statistical. The two tools draw their random numbers differently, so the same seed gives a different run in each. The Info tab says what was compared, how it was tested, and what the comparison does not show.

## Cite this model

```
Tuoti, T. (2026). The Emperor's Dilemma (version 1.0.0) [NetLogo model, translated from the Mesa model by A. Bihari]. GitHub: https://github.com/well-noted/emperors-dilemma-abm.
```

Please also cite the original Mesa model, and the paper it is built on:

- Bihari, A. (2026). *The Emperor's Dilemma* [Mesa model]. Mesa Examples. [github.com/mesa/mesa-examples](https://github.com/mesa/mesa-examples/tree/main/examples/emperor_dilemma)

- Centola, D., Willer, R., and Macy, M. (2005). The Emperor's Dilemma: A Computational Model of Self-Enforcing Norms. *American Journal of Sociology* 110(4): 1009-1040. [doi:10.1086/427321](https://doi.org/10.1086/427321)

## Credits

The original Mesa model was written by Aman Bihari (GitHub: codebreaker32), and [added to Mesa Examples](https://github.com/mesa/mesa-examples/pull/295) on January 8, 2026. Later changes are by Jan Kwakkel (GitHub: quaquel) and dietcoke-17.

The full list of references is in the Info tab.

## License

Copyright 2022 Core Mesa Team and contributors (the original Mesa model).

Copyright 2026 Thomas Tuoti (the NetLogo translation).

Licensed under the Apache License, Version 2.0, the license of the original ([`LICENSE`](LICENSE)). The model was translated from Python to NetLogo, its app became a NetLogo interface, and an Info tab was written for it.

## Contact and issues

Questions and problems: [github.com/well-noted/emperors-dilemma-abm/issues](https://github.com/well-noted/emperors-dilemma-abm/issues)
