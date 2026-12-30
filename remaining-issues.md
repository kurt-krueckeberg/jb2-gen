# Remaining issues

## 1. Create "Family Relationships and Other Facts"?

For those transliteration/translation markdown pages that currently don't have them.

## 2. Ask Calude to do These Things, Too.

- Scan other folders than just frille and petzen that have church records and proofread them,
  too, in like manner, checking grammar, properly formatting, and correctness.
- Scan all folders to ensure there are no TODO remaining in the markdown files that are
  included in myst.yml.

## 3. For Kurt to do.

Kurt should review logs/petzen-kirchenbuecher-log.md, for the things it says to do.

Review bleeke/bleeke-church-records and decide whethter to revise it, and how it and 
frille/explanatory-notes.md should be organized with respect to this project?

## 4. Decide about myst.yml Issues

This section of myst.yml does not concern church records. It should likely go in another
JB2 project, maybe in jb2-ancestry.

```yaml
    - file: records/index.md
      title: Civil, Land, Tax, and Emigration Records
      children:
        - file: records/emigration/jhk-aug-25-1849-emigration-notice.md
        - file: records/emigration/wilhelm-weiland-aug-25-1849-emigration-notice.md
```
