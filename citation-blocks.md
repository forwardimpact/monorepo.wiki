# Citation block records

Durable, append-only record of citation-integrity blocks (spec 1630,
§ Citation integrity in `coordination-protocol.md`). When an authoring path
blocks a publish because a cited SHA-shaped token failed to resolve on its
referenced repository, it appends one record here. This file is **not** a
rotating weekly log: it carries no `-YYYY-Www` suffix and is never sealed into
parts, so each record survives the trial window and its verdict for the close
audit to read.

Append new records at the end. Never edit or delete a landed record — a
correction is a new record that quotes the prior one as a negative citation.

## Record template

Copy this block per event and fill every field. The fields are the
property-3 minimum from § Citation integrity.

```
## <block-time ISO-8601 UTC>

- **Token**: `<offending SHA-shaped token, verbatim>`
- **Repository checked**: `<owner/repo the token was resolved against, e.g. forwardimpact/monorepo or the wiki repository>`
- **Authoring path**: `<skill name or agent-profile routine that blocked, e.g. kata-release-merge or release-engineer Assess>`
- **Blocked surface**: `<identifier of the body that was held back, e.g. PR #NNNN body, Issue #NNNN comment, wiki/<file>>`
- **Surrounding context**: `<enough of the citation's text to re-judge repository inference and negativity at audit time>`
```
