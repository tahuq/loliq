# loliq examples

Worked examples for loliq: each one shows a small input with a heading guard problem and the exact report it produces.

## Example 1

```
$ loliq sample1.txt
loliq: page 1: ok (heading guard)
```

Exit status: 0.

## Example 2

```
$ loliq sample2.txt
loliq: page 2: warn (heading guard)
```

Exit status: 1.

## Example 3

```
$ loliq sample3.txt
loliq: page 3: ok (heading guard)
```

Exit status: 0.

