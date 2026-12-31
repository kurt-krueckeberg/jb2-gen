# Remaining issues

## 1. Supply Images for These Markdown Files

Decide if these 34 confirmation records that have transliteration and translation sections but no `{figure}`
directive, actually need an image:

| Surname | File name |
|---|---|
| Fahlsing | PET-C-1746a.md |
| Fahlsing | PET-C-1749a.md |
| Fahlsing | PET-C-1758a.md |
| Fahlsing | PET-C-1760b.md |
| Vahlsing | PET-C-1782a.md |
| Weiland  | PET-C-1707a.md |
| Weiland  | PET-C-1711b.md |
| Weiland  | PET-C-1716b.md |
| Weiland  | PET-C-1736a.md |
| Weiland  | PET-C-1737a.md |
| Weiland  | PET-C-1740a.md |
| Weiland  | PET-C-1743a.md |
| Weiland  | PET-C-1745a.md |
| Weiland  | PET-C-1746b.md |
| Weiland  | PET-C-1748a.md |
| Weiland  | PET-C-1750a.md |
| Weiland  | PET-C-1751a.md |
| Weiland  | PET-C-1753a.md |
| Weiland  | PET-C-1753b.md |
| Weiland  | PET-C-1757b.md |
| Weiland  | PET-C-1760c.md |
| Weiland  | PET-C-1763a.md |
| Weiland  | PET-C-1764b.md |
| Weiland  | PET-C-1766a.md |
| Weiland  | PET-C-1767a.md |
| Weiland  | PET-C-1768a.md |
| Weiland  | PET-C-1769a.md |
| Weiland  | PET-C-1769b.md |
| Weiland  | PET-C-1772a.md |
| Weiland  | PET-C-1774a.md |
| Weiland  | PET-C-1774b.md |
| Weiland  | PET-C-1777a.md |
| Weiland  | PET-C-1779a.md |
| Weiland  | PET-C-1783a.md |
| Weiland  | PET-C-1784a.md |

## 1b. Create family graphical chart for chain of migration familes

See `yml-family-char/chart.yml`.

## 2. Create "Family Relationships and Other Facts"?

For those markdown files that have transliteration/translation markdown pages, and that
currently don't have a h2 section of "Family Relationships and Other Facts", add such a section
as the first h2 section that gives in table form the

Use these example markdown files as examples of what should be done:

- 
- 
- 

## 3. Ask Calude to do These Things, Too.

- Scan other folders than just frille and petzen that have church records and proofread them,
  too, in like manner, checking grammar, properly formatting, and correctness of the transliteration, accuracy of the citation.
- Scan all folders to ensure there are no TODO remaining in the markdown files that are
  included in myst.yml.

## 4. For Kurt to do.

Kurt should review logs/petzen-kirchenbuecher-log.md, for the things it says to do.

Review bleeke/bleeke-church-records and decide whethter to revise it, and how it and 
frille/explanatory-notes.md should be organized with respect to this project?

## 5. Decide about myst.yml Issues

This section of myst.yml does not concern church records. It should likely go in another
JB2 project, maybe in jb2-ancestry.

```yaml
    - file: records/index.md
      title: Civil, Land, Tax, and Emigration Records
      children:
        - file: records/emigration/jhk-aug-25-1849-emigration-notice.md
        - file: records/emigration/wilhelm-weiland-aug-25-1849-emigration-notice.md
```

## 6. Add basic intro

The will list the three Bleeke familes, the two Krückeberg families, the Weilands and their proven
relationships. Don't include anything not  proven or other than highly certain.
