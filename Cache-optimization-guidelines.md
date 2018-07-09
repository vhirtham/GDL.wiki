These guidelines are taken from the [paper](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) "What every programmer should know about memory" from Ulrich Drepper.

## Classes
- "Always move the structure element which is most likely to be the critical word to the beginning of the structure" (p.52)
- "When accessing the data structure, and the order of access is not dictated by the situation, access the elements in the order in which they are defined in the structure" (p.52)