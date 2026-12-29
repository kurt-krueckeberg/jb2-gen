# Remaining issues

## 2. To check in Archion

- PET-C-1768a: the title names Ilse Margaretha, the text Friederich Wilhelm. There is no image, and
  the access date has no year.
- PET-C-1779a: the title has Johann Heinrich Ludowig, the text Heinrich Ludowig. There is no image.
- PET-B-1765a: 1765, or rather 1764? PET-B-1764a has the same record under 1764, so one of the two
  pages can go.
- PET-D-1775b: January 1775, or rather January 1776? The parents married in April 1774. The entry
  also abbreviates more than the text shows.
- PET-B-1798a: January in the text, February in the Facts. See page 135.
- PET-B-1713a: 1713 in the title, 1714 in the Record.
- Image number, text or file name: PET-D-1712a (132 or 131), PET-D-1764a (188 or 189), PET-D-1767a
  (192 or 194), PET-C-1755a (313 or 310).

## 3. Open questions

- PET-M-1802a: is the bride the widow of Johann Heinrich Weiland of Evesen No. 21 (PET-M-1790d)?
  Both brides are an Anna Margaretha from Meissen, but one is born Vogt, the other is called Harren.
- PET-M-1808a: is Wilkening's house in Röcke No. 27 or No. 21? It is clearly 21 in PET-M-1812c.

## 4. Missing files

- `vol2-page17.jpg`, for german-evangelical-lutheran-and-reformed-church/index.md
- The pedigree PDF, for petzen/prospective-pedigree.md


## 5. Ask Calude to do These Things, Too.

- Scan other folders than just frille and petzen that have church records and proofread them,
  too, in like manner, checking grammar, properly formatting, and correctness.
- Scan all folders to ensure there are no TODO remaining in the markdown files that are
  included in myst.yml.

## 6. For Kurt to do.

Kurt should review logs/petzen-kirchenbuecher-log.md, for the things it says to do.

## 7. Create "Family Relationships and Other Facts"?

For those transliteration/translation markdown pages that currently don't have them.

## 8. Decide about myst.yml Issues

This section of myst.yml does not concern church records. It should likely go in another
JB2 project, maybe in jb2-ancestry.

```yaml
    - file: records/index.md
      title: Civil, Land, Tax, and Emigration Records
      children:
        - file: records/emigration/jhk-aug-25-1849-emigration-notice.md
        - file: records/emigration/wilhelm-weiland-aug-25-1849-emigration-notice.md
```
