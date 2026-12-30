# pigel examples

Worked examples for pigel: each one shows a small input with a b64url stats problem and the exact report it produces.

## Example 1

```
$ pigel sample1.txt
pigel: digest 1: fix (b64url stats)
```

Exit status: 1.

## Example 2

```
$ pigel sample2.txt
pigel: digest 2: ok (b64url stats)
```

Exit status: 0.

## Example 3

```
$ pigel sample3.txt
pigel: digest 3: warn (b64url stats)
```

Exit status: 1.

