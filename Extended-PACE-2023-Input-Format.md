We extend the PACE 2023 input format ([PACE 2023 - Input and Output](https://pacechallenge.org/2023/io/)) to 

- The line separator is `\n`.
- A line starting with `c` is a *comment* and has no semantics

### p-line

`p twwe {n} {m} [{ub}]`

- The first non-comment line is the *p-line*:
  - `twwe` the *problem descriptor* (short for TWin-Width Extended);
  - `{n}` the number of vertices in $G$;
  - `{m}` the number of edges in $G$;
  - `{ub}` (optional) a known upper-bound of the twin-width.
- The p-line is unique and no other line starts with `p`.

## Example

```
c This file describes a graph with 6 vertices and 4 edges.
p tww 6 4 3
1 2
2 3 0
c This is a comment and will be ignored.
4 5 1
4 6 1
```

In this example, twin-width is upper-bounded by $3$.
Edges $\\{1,2\\}$ and $\\{2,3\\}$ are black edges, and $\\{4,5\\}$ and $\\{4,6\\}$ are red edges.
