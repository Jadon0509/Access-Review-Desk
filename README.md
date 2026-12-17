# Access Review Desk

Compare assigned permissions with role policies and identify missing or excess grants.

**IDENTITY GOVERNANCE** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Access-Review-Desk/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

Policy rows use role | permissions. Add a line containing --- then user | role | permissions. Separate permissions with spaces.

```text
analyst | read export
editor | read write
viewer | read
---
Sam | viewer | read write
Ari | analyst | read
Dan | editor | write read
Lee | contractor | export
```

## Design and trade-offs

Set differences expose extra and missing permissions. Unknown roles need manual review. Use one row per person. This offline model assumes a single role and direct grants. It does not modify any accounts.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| r&#124;a<br>---<br>u&#124;r&#124;a | 0 to review |
| r&#124;a<br>---<br>u&#124;r&#124;b | 1 to review |
| r&#124;a | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
