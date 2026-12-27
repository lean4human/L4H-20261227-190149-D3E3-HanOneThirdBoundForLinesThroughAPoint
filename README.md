# Han's one-third bound for lines through a point

## Original statement

Every finite set $P$ of $n$ points in the real plane, not all collinear, contains a point incident to at least $n/3$ distinct lines determined by $P$.

## Source or original work

David Wood credits Zeye Han with this improvement over the earlier bound of Michael S. Payne and David R. Wood. Han’s Theorem 10 rounds the third up and adds one more line.

## Definitions and assumptions

A line is determined by the set when it contains two distinct points of the set. All points on the same straight line give only one line through the selected point.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Dirac's Conjecture

https://www.openproblemgarden.org/op/diracs_conjecture

Paper 6b27fa7f0f0e58b0f4063fd6 / 9 / root

SHA-256: 82396acd45cfa87583a3327a8e0e4eda511399ddcc395dab10c4fee1eb9afdbc

Dirac's Conjecture, discussion, last sentence by reference to the preceding bound

In 1983, Beck[B], and independently Szemerédi and Trotter [ST], proved that for every set $ P $ of $ n $ points in the plane, not all collinear, there is a point in $ P $ contained in at least $ \frac{n}{c} $ lines determined by $ P $, for some large unspecified constant $ c $. Payne and Wood [PW] proved this result with $ c=37 $. Han [Han] improved this to $ c=3 $.
