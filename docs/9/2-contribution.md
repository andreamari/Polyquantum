# Passive inputs of a beam splitter: counterexamples for majorization and for several modes
Andrea Mari\
_University of Camerino_
 
The conjecture of [Polyquantum 9.1](1-idea.md) says that, for fixed input spectra, passive inputs minimize the output entropy of a beam splitter. Two stronger statements are false, as shown by the counterexamples below. The conjecture itself is not affected.
 
The notation is the same as in Polyquantum 9.1. Entropies are computed with the natural logarithm.
 
## Majorization fails
 
Passive inputs do not always give an output that majorizes all the others, as they do when one input is thermal [^1].
 
**Counterexample.** Take $\eta = 1/20$ and the following one-mode inputs (the eigenvectors are not normalized):
 
- $\rho_A$ is pure, with eigenvector $8 {|0\rangle} - {|3\rangle}$.
- $\rho_B$ has two eigenvalues equal to $1/2$, with eigenvectors $8 {|0\rangle} + {|3\rangle}$ and $4 {|1\rangle} + {|4\rangle}$.
 
The largest eigenvalue of the output is $0.525084$. For the passive inputs, $|0\rangle\langle 0|$ and $({|0\rangle\langle 0|} + {|1\rangle\langle 1|})/2$, it is only $0.525000$.
 
The conjecture is not violated: the output entropy is $0.7306$, and for the passive inputs it is $0.6919$.
 
## Several modes: the conjecture is false
 
The conjecture cannot be extended to inputs with several modes, where each mode of $\rho_A$ is mixed with one mode of $\rho_B$ by the same beam splitter.
 
**Counterexample.** Take $\eta = 9/10$ and the following two-mode inputs:
 
- $\rho_A$ has six eigenvalues equal to $1/6$, with eigenvectors $|0,k\rangle$ for $k = 0, 1, \dots, 5$.
- $\rho_B$ is the vacuum.
 
The output entropy is $1.7717$. For the passive inputs, where the eigenvectors of $\rho_A^\downarrow$ are the six Fock states with at most two photons in total, it is higher: $1.7734$.
 
The same two states were used in Ref. [^2] to show that majorization fails for two modes.
 
_Claude Opus 5.6 was used for finding the counterexamples and for writing up this document._
 
[^1]: G. De Palma, D. Trevisan and V. Giovannetti, *Passive states optimize the output of bosonic Gaussian quantum channels*, IEEE Trans. Inf. Theory 62, 2895 (2016), [arXiv:1511.00293](https://arxiv.org/abs/1511.00293).
[^2]: G. De Palma, A. Mari, S. Lloyd and V. Giovannetti, *Passive states as optimal inputs for single-jump lossy quantum channels*, Phys. Rev. A 93, 062328 (2016), [arXiv:1603.05798](https://arxiv.org/abs/1603.05798), Section IV.
 
## Link to original issue
- Link to the original issue andreamari/polyquantum#9.
 
## How to cite this document
Short reference: _Polyquantum 9.2_.\
Full reference: _A. Mari, Passive inputs of a beam splitter: counterexamples for majorization and for several modes, Polyquantum 9.2, (2027)_.
