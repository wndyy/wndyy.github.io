---
title: The Hidden Danger of * and + in Regex
date: 2026-06-11
---

I've been digging into a real CVE — a ReDoS vulnerability in showdown.js 
([CVE-2024-1899](https://security.snyk.io/vuln/SNYK-JS-SHOWDOWN-8685130)) — 
and it taught me something about regex I hadn't considered before.

## The setup

`*` and `+` aren't dangerous on their own. This is fine:

```regex
/[0-9]*/
```

There's only ever one way to match a digit. No ambiguity.

The danger shows up when you put `+` or `*` around a group that can split 
the same input in multiple ways. Like this:

```regex
A(C+)+D
```

## What backtracking actually looks like

Say the engine is trying to match `ACCCCCCC` (no `D` at the end).

The outer `+` greedily groups the C's, then looks for `D`. It fails. 
So it goes back and tries every possible way to partition those C's across 
the inner `C+` groups:

(C)(C)(C)(C)(C)(C)(C) → look for D → ✗
(C)(C)(C)(C)(C)(CC)   → look for D → ✗
(C)(C)(C)(C)(CC)(C)   → look for D → ✗
(C)(C)(C)(C)(CCC)     → look for D → ✗
(C)(C)(C)(CC)(C)(C)   → look for D → ✗
(C)(C)(C)(CC)(CC)     → look for D → ✗
(C)(C)(C)(CCC)(C)     → look for D → ✗
...
(CCCCCCC)             → look for D → ✗
→ give up

The number of partitions grows exponentially with the length of the input. 
A short string is fine. A long one hangs the engine.

The missing `D` in the input is what forces the engine to exhaust every 
single partition before giving up. Without a failing suffix, it finds the 
first working split and stops. The failure is what weaponizes the ambiguity.

## The showdown.js version

The actual vulnerable regex in showdown.js looks like this:

```regex
\[((?:\[[^\]]*]|[^\[\]])*)]
```

The inner group has two branches — one for `[...]`, one for anything else. 
When you feed it an unclosed bracket like `[aaaaaaaaa`, neither branch can 
finish the match. The engine backtracks through every possible way to split 
the input between the two branches. Same explosion, real codebase.

## How to see it yourself

[regex101.com](https://regex101.com) shows you exactly how many steps a 
regex takes to evaluate an input. Try a working match, then try a failing 
one with a long repeated character. Watch the step count jump.

## The rule

If you can answer yes to both of these, you likely have a ReDoS risk:

1. Is there a quantifier (`+` or `*`) around a group that can split the 
same input multiple ways?
2. Can the overall match fail?

The quantifier creates the ambiguity. The failure forces the engine to 
explore all of it.
