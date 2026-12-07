---
title: The Debugging Field Guide
---

# The Debugging Field Guide

A pocket guide to the tiny mistakes that make C feel like a detective game.

## Three things to check first

1. **Print the value** you think is wrong.
2. Check the *first and last* valid indices.
3. Try the smallest input that reproduces the bug.

> A three-character test case beats a three-page stack trace.

```c
printf("i = %d, character = %c\n", i, str[i]);
```

---

[Try the reverse-string challenge](./challenge.html) · [CSE 29 Lab 10](https://ucsd-cse29.github.io/fa26-clone/week10/index.html)

![GitHub's Octocat mascot](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
