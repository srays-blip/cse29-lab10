---
title: Reverse-string challenge
---

# Reverse-string challenge

The string `"cat"` is stored as `'c'`, `'a'`, `'t'`, and `'\0'`.

If `len` is 3, which index should a reverse loop visit first?

<details>
<summary>Reveal the answer</summary>
<p><strong>Index 2.</strong> That's <code>'t'</code>. Index 3 holds the null terminator. The loop should visit 2, 1, then 0 to print <code>tac</code>.</p>
</details>

[Back to the field guide](./)
