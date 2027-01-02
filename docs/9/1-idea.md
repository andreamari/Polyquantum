# Do passive states minimize the output entropy of a beam splitter?
Andrea Mari\
_University of Camerino_

## Conjecture

Two independent bosonic modes, in states $\rho_A$ and $\rho_B$, are mixed by a beam splitter of transmissivity $0 < \eta < 1$. One output is discarded, and the other one is in the state

$$ \Phi_\eta(\rho_A, \rho_B) = \mathrm{Tr}_B [ U (\rho_A \otimes \rho_B) U^\dagger ] , $$

where the beam-splitter unitary $U$ acts as $U^\dagger a U = \sqrt{\eta} a + \sqrt{1-\eta} b$.

Suppose that the spectra of $\rho_A$ and $\rho_B$ are fixed, but their eigenvectors are arbitrary. Which inputs minimize the von Neumann entropy $S$ of the output?

The conjecture is that passive states are optimal:

$$ S[\Phi_\eta(\rho_A, \rho_B)] \ge S[\Phi_\eta(\rho_A^\downarrow, \rho_B^\downarrow)] $$

for all one-mode states $\rho_A$ and $\rho_B$. Here $\rho^\downarrow = \sum_n p_n {|n\rangle\langle n|}$ is the passive state with the same spectrum as $\rho$: the eigenvalues $p_0 \ge p_1 \ge \dots$ of $\rho$ are assigned to the Fock states $|n\rangle$ in decreasing order.

As far as I know, this general statement is not in the literature and is open. The analogous statements for classical random vectors [^1] and for qudits mixed by a partial swap [^2] are theorems.

## Special cases

- **Both inputs are pure: proved.** This is trivial: the passive inputs are two vacuum states, and their output entropy is zero.
- **One input is thermal, or more generally Gaussian: proved** [^3]. When the other input is pure, this is the minimum output entropy conjecture [^4], which was proved earlier in Refs. [^5] [^6].
- **Both inputs have the spectrum of a thermal state: proved in recent preprints** [^7]. This follows from the entropy photon-number inequality, which was conjectured in Ref. [^8]. For other spectra, this inequality gives a weaker bound in general.
- **One input is pure and the other is passive: still a conjecture.** Here the claim is that the vacuum is the best pure input. Ref. [^9] conjectured this more generally, when the other input is any state diagonal in the Fock basis. The general version was recently disproved [^10], but with a state that is not passive.

_The conjecture was formulated by the author. Claude Opus 5.6 was used for the literature search and for writing up this document._

[^1]: L. Wang and M. Madiman, *Beyond the entropy power inequality, via rearrangements*, IEEE Trans. Inf. Theory 60, 5116 (2014), [arXiv:1307.6018](https://arxiv.org/abs/1307.6018).
[^2]: K. Audenaert, N. Datta and M. Ozols, *Entropy power inequalities for qudits*, J. Math. Phys. 57, 052202 (2016), [arXiv:1503.04213](https://arxiv.org/abs/1503.04213), Theorem 11.
[^3]: G. De Palma, D. Trevisan and V. Giovannetti, *Passive states optimize the output of bosonic Gaussian quantum channels*, IEEE Trans. Inf. Theory 62, 2895 (2016), [arXiv:1511.00293](https://arxiv.org/abs/1511.00293).
[^4]: V. Giovannetti, S. Guha, S. Lloyd, L. Maccone and J. H. Shapiro, *Minimum output entropy of bosonic channels: a conjecture*, Phys. Rev. A 70, 032315 (2004), [arXiv:quant-ph/0404005](https://arxiv.org/abs/quant-ph/0404005).
[^5]: V. Giovannetti, R. García-Patrón, N. J. Cerf and A. S. Holevo, *Ultimate classical communication rates of quantum optical channels*, Nat. Photonics 8, 796 (2014), [arXiv:1312.6225](https://arxiv.org/abs/1312.6225).
[^6]: A. Mari, V. Giovannetti and A. S. Holevo, *Quantum state majorization at the output of bosonic Gaussian channels*, Nat. Commun. 5, 3826 (2014), [arXiv:1312.3545](https://arxiv.org/abs/1312.3545).
[^7]: OpenAI, *The entropy photon-number inequality* (September 2026), [preprint](https://github.com/openai/math/tree/main/preprints/The-entropy-photon-number-inequality-September-24-2026); J. M. Shunia, *The entropy photon-number inequality without an energy assumption* (November 2026), [hexagon:2611.00882](https://hexagonmath.org/2611.00882v1); Y. Li, *The sharp quantum Young inequality for bosonic convolution* (December 2026), [arXiv:2612.28990](https://arxiv.org/abs/2612.28990).
[^8]: S. Guha, B. I. Erkmen and J. H. Shapiro, *The entropy photon-number inequality and its consequences* (2007), [arXiv:0710.5666](https://arxiv.org/abs/0710.5666).
[^9]: Z. Van Herstraeten, S. Guha and N. J. Cerf, *Classical capacity of quantum non-Gaussian attenuator and amplifier channels*, Int. J. Quantum Inf. 22, 2440003 (2024), [arXiv:2312.15623](https://arxiv.org/abs/2312.15623), Conjecture 2.
[^10]: the-omega-institute, *Refutation of Conjecture 2 of arXiv:2312.15623* (October 2026), [GitHub issue](https://github.com/the-omega-institute/trureturing/issues/11681). For a balanced beam splitter and the fixed input (7/8)|1⟩⟨1| + (1/8)|5⟩⟨5|, the input |1⟩ gives the output entropy 1.063, while the vacuum gives 1.071.

## Link to original issue
- Link to the original issue andreamari/polyquantum#9.

## How to cite this research project as a whole
Short reference: _Polyquantum 9_.\
Full reference: _A. Mari, Do passive states minimize the output entropy of a beam splitter?, Polyquantum 9, (2027)_.

## How to cite this document
Short reference: _Polyquantum 9.1_.\
Full reference: _A. Mari, Do passive states minimize the output entropy of a beam splitter?, Polyquantum 9.1, (2027)_.
