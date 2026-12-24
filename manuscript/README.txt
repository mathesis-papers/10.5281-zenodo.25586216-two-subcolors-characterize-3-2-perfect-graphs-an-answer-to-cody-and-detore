Two subcolors characterize (3,2)-perfect graphs
An answer to Cody and Detore's perfection question
Haobo Ma and Wenlin Zhang, 20 December 2026
Creative Commons Attribution 4.0 International (CC BY 4.0)

Build in the directory containing note.tex with Tectonic 0.17.0.

    tectonic note.tex

To reproduce the PDF with its original timestamp on macOS arm64, use
the same Tectonic version and TeX bundle with the following command.

    SOURCE_DATE_EPOCH=1797737091 tectonic --untrusted note.tex

Alternatively, run pdflatex note.tex twice with the packages listed in
the preamble installed. The bibliography is part of note.tex. The output
is note.pdf (five pages). No external figures or data files are needed.

Theorem 1 answers Cody and Detore, arXiv:2601.04351v2, Question 6.6,
p. 21. The formal scope paragraph on p. 4 identifies the Lean declarations
for the characterization, the clique bound and the empty-graph cases.

https://github.com/the-omega-institute/trureturing/blob/dc5ae31c25425907c237bdb5fd8e93d009aa6b37/D5/S3/Combinatorics/Graph/GeneralPosition/CodyDetoreQuestion66.lean
