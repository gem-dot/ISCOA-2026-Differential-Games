# Multimodel Fusion Control via Differential Games for Lower Limb Exoskeletons with sEMG Intention Information

**2026 International Conference on Intelligent System Control, Optimization and Applications (ISCOA)** · Chengdu, China · Accepted · Best Poster Award

**Huanbo Xu**, Zhinan Peng, Minghao Liao, Peng Jiang, Chuang Zeng, Hong Cheng

[Author manuscript](https://gem-dot.github.io/assets/iscoa-manuscript.pdf) · [Poster PDF](https://gem-dot.github.io/assets/iscoa-poster.pdf) · [Conference](https://www.ic-iscoa.com/) · [Figures](https://gem-dot.github.io/iscoa.html) · [BibTeX](citation.bib)

[Exoskeleton simulation and controller evaluation](https://github.com/gem-dot/Bilateral-Exoskeleton-Control) · Coordinating tracking and interaction

## How often does the controller need a new decision?

An event trigger refreshed the learned correction on **13,450 of 252,000** opportunities. The nominal and affine terms stayed current throughout the simulation.

![Correction refresh count and matched tracking errors](figures/results.png)

## How the controller works

The model treats admittance and impedance as two players in a differential game. The admittance player describes a virtual response to interaction. The impedance player contributes the physical correction sent to the hip and knee.

1. Combine six simulated activation channels into a root-mean-square cue.
2. Use the cue to change the two players’ objectives and estimate value gradients with critic networks.
3. Apply the current nominal and affine terms on each step. After a minimum dwell time of 20 ms, refresh the learned correction when the residual crosses its threshold.

| Execution rule | Learned correction refreshes | Share of opportunities |
| --- | ---: | ---: |
| Refresh at every opportunity | 252,000 | 100% |
| Residual trigger | 13,450 | 5.34% |

The **94.66% reduction** measures the frequency of learned correction updates. The right panel compares tracking errors under matched execution conditions.

[![ISCOA control architecture](figures/controller.png)](figures/controller.png)

## Conference poster

<a href="https://gem-dot.github.io/assets/iscoa-poster.pdf"><img src="figures/poster.png" alt="Multimodel Fusion Control via Differential Games for Lower Limb Exoskeletons with sEMG Intention Information conference poster" width="380"></a>

[Open the full poster](https://gem-dot.github.io/assets/iscoa-poster.pdf)

## Citation

```bibtex
@unpublished{Xu2026ISCOA,
  author = {Xu, Huanbo and Peng, Zhinan and Liao, Minghao and Jiang, Peng and Zeng, Chuang and Cheng, Hong},
  title = {{Multimodel Fusion Control via Differential Games for Lower Limb Exoskeletons with sEMG Intention Information}},
  year = {2026},
  note = {Accepted for 2026 International Conference on Intelligent System Control, Optimization and Applications (ISCOA)},
  url = {https://gem-dot.github.io/iscoa.html}
}
```

© 2026 IEEE. The [author manuscript](https://gem-dot.github.io/assets/iscoa-manuscript.pdf) on my personal website includes the publication notice. [Research portfolio](https://github.com/gem-dot#academic-research)
