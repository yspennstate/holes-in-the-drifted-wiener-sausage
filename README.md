# Linear growth of the expected hole count of the drifted Wiener sausage

Zenodo: [10.5281/zenodo.25393739](https://doi.org/10.5281/zenodo.25393739)

**Yitzchak Shmalo** · December 2026 · Research preprint

[Read the paper](main.pdf) · [Theorem 1](main.pdf#page=1) · [LaTeX source](main.tex) · [Table of notation](main.pdf#page=9)

Move a disk through the plane along a Brownian path with a constant push in one direction. The region it paints can enclose holes. Later the disk can return and paint over them. How fast does the number of holes grow?

For any fixed positive radius and nonzero drift, the number of holes divided by elapsed time approaches a finite, strictly positive constant in mean absolute error. Observe the path once a second, or at any other fixed spacing, and the same limit holds almost surely. The argument leaves open almost sure convergence through all real times.

## How the count is controlled

- [Section 2](main.pdf#page=2) estimates the mean count without drift.
- [Section 3](main.pdf#page=3) bounds the number of holes left in a disk after successive visits. The drift makes late returns unlikely.
- [Section 4](main.pdf#page=4) assigns local observations to the first time block in which the path comes near them. This gives a limit for holes up to any fixed diameter.
- [Section 5](main.pdf#page=6) uses the perimeter to control the remaining holes and constructs loops that survive indefinitely.

The comparison with expected perimeter answers [Guillaume’s Conjecture 8.12](https://arxiv.org/abs/2604.03130v3). The proof requires no computation or external data. The final table links each symbol to its section and defining passage. The [notation map](main.notation.json) records the destinations for this source and PDF.
