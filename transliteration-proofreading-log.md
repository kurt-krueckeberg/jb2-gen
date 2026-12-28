# Transliteration proofreading log

25 December 2026. No Markdown file was changed at that time. Updated 27 December 2026: a line
that begins "Update, 27 December" under a page says what has been fixed there since.

## How to read this log

myst.yml lists 500 different pages. Of these, 395 show an image, and there I compared the
transliteration with the handwriting (or print) in the image. The two explanatory-notes pages,
which you are still writing, are left out. The other 105 pages have no image, so I could only
read their text for typos, dates and links; the readings there are unchecked.

**Update, 27 December 2026: only pages with a transliteration and a translation need an
image.** Of the 105 pages, 63 are family groups, family lists and general pages, which are not
supposed to have one, so nothing is missing there. The other 42 are record pages. Seven of them
have been given an image since (PET-B-1699a, PET-B-1712b, PET-B-1764a, PET-B-1819a,
PET-D-1761a, PET-M-1745a and PET-M-1746a), so where an entry below still says "No image on the
page" for one of these seven, ignore it. That leaves 35 record pages without an image, all
confirmations: PET-C-1707a, PET-C-1711b, PET-C-1716b, PET-C-1736a, PET-C-1737a, PET-C-1740a,
PET-C-1743a, PET-C-1745a, PET-C-1746b, PET-C-1748a, PET-C-1750a, PET-C-1751a, PET-C-1753a,
PET-C-1753b, PET-C-1757b, PET-C-1760c, PET-C-1763a, PET-C-1764b, PET-C-1766a, PET-C-1767a,
PET-C-1768a, PET-C-1769a, PET-C-1769b, PET-C-1772a, PET-C-1774a, PET-C-1774b, PET-C-1777a,
PET-C-1779a, PET-C-1783a, PET-C-1784a, PET-C-1746a, PET-C-1749a, PET-C-1758a, PET-C-1760b,
PET-C-1782a.

"X" is "Y" means that the page has X and the image has Y. **Bold** marks what changes a name, a
date, a place or the meaning. Readings I am not sure of are marked uncertain or probable. Small
differences of spelling are noted only once per page. My readings come from the images in the
repository; where the ink is faint or cut off, the full scan on Archion decides.

## Fix these first

**Update, 27 December:** FRI-B-1694a now shows the right image, and PET-B-1745a is settled.
Pull requests 15 and 16, and the new image on PET-B-1747a, finished 27 of the other 40 pages;
13 are still open. See remaining-issues.md for everything that is still open, on these and
other pages.

**Wrong image on the page.** PET-B-1730b shows the 1731 entries. PET-M-1770a shows a 1773
marriage; the right file is petzen-band1b-img58.jpg. FRI-B-1694a shows a 1742 baptism; the
right file is frille-band1-img67.jpg. PET-B-1747a shows a 1732 baptism, and I found no right
file. PET-D-1770b shows another burial; the right file is petzen-band1b-img202-weiland1.png.
PET-D-1747c and PET-B-1749b are cropped too tightly; for the second,
petzen-band1a-img179-right.jpg shows the whole entry.

**Text of another record on the page.** PET-B-1765d has the text of a Krückeberg baptism, and
FRI-M-1833a still has the 1826 marriage; the right readings are given below. The translation in
WIND-B-1836a repeats the 1833 entry. In PET-C-1768a the title names Ilse Margaretha, but the
text names Friederich Wilhelm. In PET-D-1815a the cause of death and the age belong to the next
entry in the register.

**Wrong dates of marriage.** PET-M-1790e took place in 1791, by the heading of the register
page. PET-M-1811a was on 17 March, not 10 March. PET-M-1804a was on 22 April, not 11 November,
and the margin of PET-B-1782b has the same date (1804, not 1807). In PET-M-1812c the entry
number is 6 and the banns were read in May. PET-M-1758a, PET-M-1753a and PET-M-1753b have a
wrong date in the Facts table.

**Other wrong dates.** PET-B-1729a is 8 May. PET-D-1764c is 11 November. PET-D-1778a is 27
July. FRI-B-1830a is 9 December. PET-B-1789a is 20 February in the entry, but September in the
Record. PET-B-1765a is probably 1764, and PET-D-1775b probably 1776. The dates of confirmation
need correcting in PET-C-1811a, 1811b, 1816a, 1817b and 1820a. The note in PET-B-1812b is a
baptism in 1779, not a death in 1879.

**Readings that change a family.** PET-B-1738b and PET-B-1745a do name a Weiland as the father,
married to Cohmeyer's daughter and to Rüst's daughter. In PET-D-1748a the girl was 10 years
old, not 18, which fits the 1738 baptism. PET-C-1754b has "Kohmeiers", not "Hofmeiers".
PET-D-1745a is Friderich Wilhelm, not Henrich Wilhelm. PET-M-1808a says that the daughter
Philippine later married Wilkening. PET-M-1790d and PET-M-1802a both name brides from Meißen at
Evesen No. 21, perhaps the same woman. FRI-B-1828a looks like "Blauke" or "Blaake", not
"Bleeke".

## Points that come back on many pages

**Citation names the wrong volume.** 36 confirmation pages (PET-C) and 6 baptism pages
(PET-B-1648a, 1651a, 1676a, 1678a, 1679b, 1729a) cite "Verzeichnis der Getrauten und
Gestorbenen 1641-1784"; it should be "Verzeichnis der Getauften und Konfirmierten 1641-1784".
On the confirmation pages this gives impossible numbers such as "image 303 of 239"; that volume
has 322 images. PET-M-1822a has "Image 3487 of 357". (Update, 27 December: corrected in pull
request 15.)

**"eheleibl."** This abbreviation (eheleiblich, born in wedlock) is often given as "ehelich",
"eheliche" or "ehelicher". The translation "legitimate" stays right.

**"zu früh".** Under several baptisms this most likely means too soon after the parents'
wedding, not a premature birth. The marriage dates fit in PET-B-1770a, 1776a and 1785a. This is
my inference.

**"Schürckgen" or "Schürchen".** You translate it as convulsions on some pages and as a febrile
illness on others. Convulsions of small children is the likelier sense, but I am not certain;
one translation should be used throughout.

**"Jfr", "Jgfr" and "Ise".** The word before a bride's name is Jungfer (unmarried woman). It is
not the name "Ilse" or "Ise".

**"Eversen", "Pezen", "Bernbusch".** The older clerks write the villages this way, and the
transliteration often has the modern form. Please choose either the spelling of the record or
the modern spelling, and say which.

**"Sh" in the marriage tables of 1802 and 1803** is "Nr" (house number).

**Meißen and Meinsen** are two places. The clerks write a clear ß in the one and an n in the
other.

**Typos found on many pages.** "Jarhe" for "Jahre" is on 25 pages: 21 Frille baptisms, and
PET-D-1757b, PET-D-1805a, PET-M-1812b and PET-M-1812c. "Vor- and" for "Vor- und" is on the same
21 Frille baptisms. "Bräutigum" for "Bräutigam" is on 11: FRI-M-1820a, 1820b, 1826a, 1833a and
PET-M-1804a, 1812a, 1812b, 1812c, 1812d, 1822a, 1826a. "Henirch" is on 16, "daugher" on 12,
"followed my" (for "followed by") on 11, "Baptims" on 8, "Berenbsuch" on 7, and "Gavatter" and
"Berenbush" on 6 each. "Peußen" is on 5, "3nd" on 5, and "Baptsim", "begotton", "Feburary" and
"Geburtsrt" on 4 each. A search and replace over the whole project would fix most of them.
(Update, 27 December: corrected in pull request 15, except "Gavatter", which stands only in six
transliterations and may be the clerk's spelling.)

**Titles and Records with empty places.** Pages made from a template still say "of  Burial",
"from  is", "of not specified" or "The ???? baptism of": PET-B-1648a, 1651a, 1710b, 1747c,
1770a, 1784a, PET-C-1707a, 1749a and PET-D-1650a, 1678a, 1693a, 1761d, 1773e, 1784b. (Update,
27 December: filled in with pull request 15.)

**The same record on two pages.** PET-M-1753b and 1753c, PET-D-1761a and 1761c, PET-B-1764a and
1765a. (Update, 27 December: PET-M-1745b and PET-M-1746b, which repeated PET-M-1745a and
PET-M-1746a, have been deleted.)

## Findings page by page

The pages follow the order in myst.yml.

### root/index.md

The link to ../derived-church-records/index.md leads nowhere: that file does not exist.

Update, 27 December, pull request 15: small corrections made on this page.

### church-records/index.md

The entry "Söst" links to the Wallensen page WAL-B-1822a; one of the two is wrong.

Update, 27 December, pull request 15: no longer on the page: "Söst".

### logs/petzen-kirchenbuecher-log.md and next-todo/jfweiland-married-1769-questions.md

Typos: "Log of Reviewed of", "Henirch"; "Bor nad" in the title. The question in the second file
can now be answered in part: PET-C-1754b, read as "Kohmeiers", is probably the confirmation of
the son of Johann Friderich Weiland of Evesen No. 20.

### root/nachträge.md and root/significance-of-nachträge.md

The two readings from the images are right. The second file repeats the first part of the
first. "is Nachträge" should be "is a Nachtrag" (singular). Typos: "pople might shared",
"others records", "corraboration", "ortiginal", "Below is excerpt".

### petzen/PET-B-1677a.md

Image has "gefatter", "getaufft" and "schwester"; the transliteration has "Gevatter" and
"getauftt". The first word at the left edge ends in "-aust"; the first letter is lost in the
margin (uncertain: "Faust", perhaps a farm name). Typo in the calendar note: "followed my March
1" should be "followed by March 1".

Update, 27 December: the typo "followed my" is gone.

Update, 27 December, pull request 15: no longer on the page: "getauftt".

### bleeke/bleeke-church-records.md

Christian Friedrich Bleeke's years are given as 1880–1889; the first is surely a slip. Typos:
"Cincinatti", "Kirchenbuchduplikanten", "Regierrungsbezirk"; the link "https:archion.de" lacks
its slashes.

Update, 27 December, pull request 15: no longer on the page: "Cincinatti",
"Kirchenbuchduplikanten", "Regierrungsbezirk", "https:archion.de".

### frille/FRI-B-1739a.md

**Sponsor 2 reads "Tönnies Bakemeyer", not "Bakenieger"** (transliteration and translation).
Record section: closing quotation mark missing after "1664-1757."

Update, 27 December, pull request 16: no longer on the page: "Bakenieger".

### frille/FRI-B-1760a.md

**The father's surname "Blecke" is left out after "Heinrich Philip"** in the transliteration.
Sponsor text begins "S. **die** Frau Krieges Ratin". Image has "Blecken" for the child and
"Dünckern" for the mother (transliteration: "Blecke", "Dünker"). Image writes "gebohrne
Delius", not "geb.". The surname "Meirre" is uncertain. Typos: title "Louse", "Heiniette",
"Heinriette", "Bleeckeis", "is the or widow of".

Update, 27 December, pull request 15: no longer on the page: "Louse", "Heiniette",
"Heinriette", "Bleeckeis", "is the or widow of".

### frille/FRI-B-1767a.md

"Joahn" should be "Johan" (transliteration and translation). Image: "Eleonora" (not
"Eleonore"), child "Blecken", father "Blecke", "Margreta" (not "Margrete"), "Kläsings". "v."
before "Küteman" is most likely *vulgo* ("called Küteman"), which would fill the [?] in the
translation. Typos: "24 ovembery", "baptims entries1".

Update, 27 December, pull request 15: no longer on the page: "Joahn", "24 ovembery", "baptims
entries1".

### frille/FRI-M-1793a.md

Image: "d. 22**ten** Febr." and "Ble**eck**e" (transliteration: "22", "Bleeke").

### frille/FRI-B-1794a.md

**"30 Oct." is written above "2ten Nov." and is not transliterated.** It is probably the birth
date, with 2 November the baptism (the reason for the added date is my inference). Image writes
out "und", not "u.". Typo in note: "Peußen".

Update, 27 December, pull request 15: no longer on the page: "Peußen".

### frille/FRI-D-1795a.md

Image shows the final e of "Schlage", so the brackets are not needed. Typos: "Pr[ueßen]" should
be "Pr[eußen]", "chruchwarden", "Fridirch".

Update, 27 December, pull request 15: no longer on the page: "Pr[ueßen]", "chruchwarden",
"Fridirch".

### frille/FRI-B-1797a.md

**A small "3." is written above "5ten Nov." and is not transliterated**; probably the birth
date (3 November), as in the 1794 and 1800 entries. Image has "Bleecke" (child and father), not
"Bleeke". The Record section says page 154; it should be page 254. Typos: "of of Frille",
"Johoann", "Peußen".

Update, 27 December, pull request 15: no longer on the page: "of of Frille", "Johoann",
"Peußen".

### frille/FRI-D-1800a.md

**Image reads "starb an der Schwindsucht", not "von der".** Typos: "Fridirch", "Letelen",
"Peußen". The note says "baptism entry" but this is a death.

Update, 27 December, pull request 15: no longer on the page: "Fridirch", "Letelen", "Peußen",
"baptism entry".

### frille/FRI-B-1800a.md

Image has "Bleecke" (child and father), "Margarethe" (transliteration: "Margarthe") and
probably "Hartmann" with double n. "25tn" should be "25ten"; it is written above "28ten", so
probably birth on the 25th and baptism on the 28th. Record section: full stop missing after
"image 152 of 388". Typo: "Peußen".

Update, 27 December, pull request 15: no longer on the page: "Margarthe", "Peußen".

### frille/FRI-B-1804a.md

Image has the sponsor as "Cath**a**rine", not "Catherine". "Bleccke" (father) should be
"Bleecke". The text says both entry 43 and entry 44; the image shows 43. "image 70 of 388"
should be image 170. Typos: "which on image 168", "Peußen".

Update, 27 December, pull request 15: no longer on the page: "Bleccke", "image 70 of 388",
"which on image 168", "Peußen".

### frille/FRI-M-1820a.md

**Marriage date column reads "auf der Pfarre" (at the parsonage), not "auf den Pfarrer"**; the
translation "by the minister" should be "at the parsonage". Image has "Leeteln" twice
(transliteration: "Leteln"). "ihr Einwilligung" should be "ihre Einwilligung" and
"Einwilligung" is spelled "Einwillingung" in the bride's column heading. Typo: "twelfeth".

Update, 27 December, pull request 15: no longer on the page: "twelfeth".

### frille/FRI-M-1820b.md

Bride's status reads **"Unverehlicht, hat aber von ihrem Bräutigam einen 2 jährigen Sohn"**;
the transliteration has "Unverheÿrathet, aber [von?]" and leaves out "hat". Image: "Johann
Heinrich Bleeke" (not "Hein."), "Friederich" (not "Friederick"), "v. No 13 in Leeteln" (not "zu
... Leteln"), "Col. v. No 27". "22 Jahr" is left untranslated.

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-M-1826a.md

**"Mündig" means "of age" (legally adult), not "verbally"**, for both bride and groom. In the
bride's column the clerk first wrote "Mündlich" and corrected it to "Mündig". **The last column
reads "D. z. Pr. Schütz", not "v. z."**; entry 1 of the 1820 marriages writes it out: "Der
zeitige Prediger Schütz" (the present pastor). Image has "Col. v. No" for both fathers and
"Unverehlicht". Page header translation says 1820; should be 1826. Typo: "verbaly".

Update, 27 December, pull request 15: no longer on the page: "verbally", "verbaly".

### frille/FRI-B-1820a.md

Birth: image reads "neun Uhr", not "neuen Uhr", and the bracket reads "(28ten März **Abends** 9
U.) zu Leeteln **No 13**". Baptism: "ein **und** dreißigsten", not "un".

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-B-1823a.md

The number in the Nro. column is 40; "39" is written outside the column at the left. Worth
checking on the full page which number is right. Image: "No 13 **in** Leeteln". Typos:
"twelfeth", "legitimage".

Update, 27 December, pull request 15: no longer on the page: "twelfeth", "legitimage".

### frille/FRI-B-1826a.md

"zwanzigten" should be "zwanzigsten". No other differences.

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-B-1828a.md

**The surname looks like "Blauke" or "Blaake" in all three places (child, father, sponsor), not
"Bleeke".** Compare the 1826 and 1830 entries, where "Bleeke" is clear. Suggest transliterating
as written and adding a note. Sponsor's name is abbreviated "Heinr."

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-B-1830a.md

**Birth date reads "Neunten (9t) Decbr.", not "Neunzehnten".** (Baptism on the 19th is
correct.) "Schul[ehrer?]" reads "Schulleh-rer", so no question mark is needed. The translation
row is largely still German (birth, "Ehelich", baptism).

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: corrected from the image.

### frille/FRI-B-1833a.md

**Second sponsor reads "Sophie Luise Caroline Friederike Steinmeÿer"; "Caroline" is left out**
in transliteration and translation. Typos: "Marche", "legitimage"; "aus Todtenhausen" left
untranslated.

Update, 27 December, pull request 15: no longer on the page: "Marche", "legitimage", "aus
Todtenhausen".

### frille/FRI-B-1835a.md

Baptism reads "**Ersten** (1) März", not "Einsten". Typos against the image: "Friedrike" →
"Friederike", "Leonoe" → "Leonore", "Maire Siemon" → "Marie Siemon", "Todtenhasuen" →
"Todtenhausen", "Frebruary" (some repeated in the translation, where "Zwanzigsten" is also
untranslated).

Update, 27 December, pull request 15: no longer on the page: "Leonoe", "Maire Siemon",
"Todtenhasuen", "Frebruary".

### german-evangelical-lutheran-and-reformed-church/CIN-B-1837b.md

**The "[symbols]" read "& ux." (*et uxor*, "and wife")**: "Carl Friedr. Bleke & ux. geb.
Niemans" = "Carl Friedrich Bleke and wife, née Niemann". The sponsor is a man, so Gev. is
"Gevatter", not "Gevatterin". Translation numbers the entry 24; it is 23. Typos: "Josephl",
"Freidrich", "deutschlische".

Update, 27 December, pull request 15: no longer on the page: "Josephl", "Freidrich",
"deutschlische".

### frille/FRI-B-1818a.md

**Baptism column: the last line reads "a. d. Pfarre" (*auf der Pfarre*, at the parsonage), not
"u. d. Pfarer" ("and the pastor").** Mother is "Christ**ine** Marie", not "Christian Marie".
Child's name is written "Henrich"; father "v. No 13". Image has "No 27 **in** Wietersheim" for
the sponsor.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: no longer on the page: "Christian Marie".

### frille/FRI-B-1821a.md

Baptism column: "18t" is crossed out and "13" written above; below stands **"a. d. Pfarre" (at
the parsonage), which is not transliterated**. Birth reads "Den siebenten (7t)", not "der
Siebensten". Mother is written "Schwiers". The table captions say "Carl Friederich"; the child
is Christian Friederich.

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-B-1823b.md

The number in the Nro. column is 30 (altered); "29" stands outside the column at the left, as
in the other 1823 entry (40/39). **The Record section says born 10 July; the image says 17
July.** "zwanzigten" should be "zwanzigsten"; image has "July".

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-B-1825a.md

A marginal note "NB. I" stands to the left of the entry and is not transliterated; it probably
marks an entry written out of order (47 follows 51). Image: "Viert (4)", "Col v. No 16",
"Fried: Wilh: Schildmeier" (not "Wilm:"). "dreißigten" should be "dreißigsten". The Record
section gives entry #15; the image shows 47. The title lacks the surname Bleeke.

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-D-1825a.md

Image has "**Eilften**" (older spelling of *elften*) and "Funfzehnten"; "Fünfzehten" is a typo.
"Colonist" in the translation is misleading: *Colon* here is a farm holder; the other pages
leave it as Colon. Typo: "Jarh".

Update, 27 December, pull request 15: no longer on the page: "Fünfzehten", "Jarh".

### frille/FRI-B-1828b.md

**The columns "Wohnort der Eltern" and "Tag der Taufe" are swapped in the entry row** (image
order: Leeteln, then the baptism date); check against the headings. "Chritine" should be
"Christine". Baptism: "(17t)".

Update, 27 December, pull request 15: no longer on the page: "Chritine".

### frille/FRI-B-1831a.md

Mother is "Christine Marie", not "Christein". Baptism reads "Ein und zwanzigsten", not "Eins
und zwanzigisten". Record section calls the child a son; should be daughter. "12 a.m. Uhr" in
the translation.

Update, 27 December, pull request 15: no longer on the page: "12 a.m. Uhr".

### frille/FRI-B-1833c.md

Image has "Morgs" (abbreviated). "zwanzigten" should be "zwanzigsten". **The translation row is
incomplete**: birth hour and place, the father's surname and farm number, and the mother's
surname are missing. Record section gives Nr. 28; the image shows 48; it also says "son" for a
daughter.

Update, 27 December, pull request 15: small corrections made on this page.

### german-evangelical-lutheran-and-reformed-church/CIN-B-1837a.md

**The mother's surname reads "Schriever", not "Schrie[we]"** (elsewhere she is Schwier).
**"[symbols]" reads "& ux." (*et uxor*, "and wife").** Typos: "deutschlische", "Germabn".

Update, 27 December, pull request 15: no longer on the page: "deutschlische", "Germabn".

### german-evangelical-lutheran-and-reformed-church/CIN-B-1840a.md

Transliteration agrees with the image. The label is CIN-B-1840b while the file is 1840a, and
this is a confirmation, not a baptism. Typos: "Freidrich" (title), "deutschlische".

Update, 27 December, pull request 15: no longer on the page: "Freidrich", "deutschlische".

### frille/FRI-B-1827a.md

**The father's farm number reads No. 16, not No. 11** (transliteration and translation); the
1830 entry also has 16. Image: "Christine Luise **Lenore** Krükkeberg aus **Beerenbusch**".
"Abenbds" should be "Abends".

Update, 27 December, pull request 15: no longer on the page: "Abenbds".

Update, 27 December, pull request 16: corrected from the image.

### frille/FRI-B-1830b.md

**"Morgs" is morning, so the birth was at 6 a.m., not p.m.** Baptism reads "Ersten (1t)", not
"Einsten". "Sieben and" should be "Sieben und".

Update, 27 December, pull request 15: no longer on the page: "Sieben and".

### frille/FRI-B-1833b.md

**Mother is "Christine Marie", not "Christian Marie".** (Worth a note on the page: the other
entries call her Christine Luise.) **"Ein[wohner?]" is the abbreviation "Einl.", *Einlieger***,
as in the 1827 and 1830 entries. Image: "Leno-re", "Ein und zwanzigsten", "Morgs", "Sieben und
zwanzigsten". Typo: "köngilich".

Update, 27 December, pull request 15: no longer on the page: "köngilich".

Update, 27 December, pull request 16: no longer on the page: "Christian Marie".

### frille/FRI-B-1836a.md

**Second sponsor reads most likely "Christian Kellermeier" (or "Kollermeier"), not
"Ko[hlm]eier".** Kellermeier occurs in the Frille register (1767, image 33). Father: "Blee-ke
Einl. beÿ N: 17", so "Bleeke", not "Bleke". Image has "Mittags". Record section gives Nr. 19;
the image shows 8.

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-B-1839a.md

**First sponsor reads "Heinrich Rösener"** (last letter abbreviated), not "[Röseme]". **Mother
is "Christine Luise", not "Christian Luise"**; image probably "von Beerenbusch". Father:
"Einl." for *Einlieger*. Image has "Abds", not "Abends". "zwanzigten" should be "zwanzigsten".
Typo: "fromu".

Update, 27 December, pull request 15: no longer on the page: "fromu".

Update, 27 December, pull request 16: no longer on the page: "Christian Luise".

### frille/FRI-B-1841a.md

Second sponsor probably reads "Christine Sophie **Kemenah**" (uncertain; the first letter could
also be H). Birth reads "**Siebten** (7) April", not "Sieben". Child is written "Lenore".
Father: "Einl." for *Einlieger*. "bei" untranslated; typo "twelveth".

Update, 27 December, pull request 15: no longer on the page: "twelveth".

### frille/FRI-B-1843a.md

Translation lists only one of the three sponsors. Record section says baptized 31 Dec. 1841;
should be 1843. Typos: "drießigsten", "Sophoe", "Chrsitine". 12 o'clock "Abds" is midnight;
"twelve (12) p.m." could be misread as noon.

Update, 27 December, pull request 15: no longer on the page: "drießigsten", "Sophoe",
"Chrsitine", "twelve (12) p.m.".

### petzen/PET-B-1710a.md

**"auf der" is clear (compare "auf Marienhaff" in the first entry of the page), so "aus/" can
be dropped.** The place reads "banstau" (the final u has its hook); the third letter could be n
or u. Image has "tauffen lassen", not "tauft lassen", and "der Gevatter". No translation is
given. Typo: "3nd".

Update, 27 December, pull request 15: no longer on the page: "3nd".

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-B-1712a.md

"ge[v?]." is certain: "gev." = Gevatterin (baptismal sponsor), so [???] in the translation is
"Sponsor: the father's mother". Translation: "Bleek from Evensen's" should be "Henrich Bleeck
from Evesen's"; "was ... baptized" word order.

Update, 27 December, pull request 15: no longer on the page: "Bleek from Evensen's".

### petzen/PET-B-1713a.md

**"[sein/sind] die Gevatterinnen [gew???]" reads "und sind die Gevatterinnen gewesen des /
Vaters Schwester auß Meißen"** ("the sponsors were the father's sister ... and the mother's
sister"). "taufft" reads "tauffen". Record text says 1714 while title and file say 1713; check
the year on the page. No translation is given.

### petzen/PET-B-1716a.md

Date reads "16**t**". "Geb[Gev]." is clearly "Gev." **"Höchersau" reads "Höckersau"**, as in
your note. "Töcherl[ein]" should be "Töchterl[ein]". Typo: "3nd".

Update, 27 December, pull request 15: no longer on the page: "3nd".

### petzen/PET-B-1718a.md

**The child's name is "Ilsabe" (long s), not "Ilhabe"**, also in the title. **The first
[uncertain] reads "Friederich" Hartmans; the second reads "wie auch"**: "Gev. Daniel Bruns,
Friederich Hartmans auß Eversen, wie auch Bleecken auß [Eversen, crossed out] Meißen
Ehefrauens". "Henirch" should be "Henrich". Translation: "getauft" untranslated.

Update, 27 December, pull request 15: no longer on the page: "Henirch".

### petzen/PET-B-1721a.md

Image has "Catharina" (not "Catharine"), "Töchterl." and "Meißen" ("Meißsen" is a typo).

Update, 27 December, pull request 15: no longer on the page: "Meißsen".

### petzen/PET-B-1723a.md

**Last line reads "gev. dessen Vater von Meißen"** ("sponsor: his father, from Meißen"), not
"gav. [dessen] Vater im Mei[ßen]". Image has "Henrich" and "Söhnlein" ("Söhnlien" is a typo).
Translation leaves out the child's name, Johann Daniel. Typos: "224th", "Translationn".

Update, 27 December, pull request 15: no longer on the page: "Söhnlien", "224th",
"Translationn".

### petzen/PET-B-1726a.md

Image has "Henrich", and "Br[aun]s" reads "Bruns" (compare Daniel Bruns, 1718). "Ehefrauen"
(plural) most likely after Bruns; the word in the last line is blotted, so your note is
reasonable. The Record section says image 132; the link and file say 136. Typos: "Annna",
"Translationn".

Update, 27 December, pull request 15: no longer on the page: "Annna", "Translationn".

### petzen/PET-B-1730a.md

**"gevattet" reads "gevatterin"**; "[j]unge" is clear, so brackets are not needed. Date "17t";
image has "Henrich". Typos: "Margarthe", "daugher", "Decembr" in the translation.

Update, 27 December, pull request 15: no longer on the page: "gevattet", "Margarthe",
"daugher".

### petzen/PET-B-1730b.md

**Wrong image: it shows the 1731 entries (Aswech and Krückeberg baptisms), not the Bleeck
baptism of 17 December 1730.** The page otherwise duplicates PET-B-1730a.md, which has the
right image, so it may be a leftover. Same "gevattet" error.

Update, 27 December, pull request 15: no longer on the page: "gevattet".

### petzen/PET-B-1746a.md

Image has "Henrich" throughout (father, child, sponsors), "Friederich" and "Nordtholtz";
"Gavatter" should be "Gevatter". "Meyer" is readable apart from the last letter. Typo: "17tj".

Update, 27 December, pull request 15: no longer on the page: "17tj".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1755a.md

**First sponsor reads "Wilhelm Scheve", not "Sch[ere]"** (the v matches the v in Evesen).
"getaift" should be "getauft"; "Eresen" should be "Evesen". A word ("und") is crossed out after
"getauft".

Update, 27 December, pull request 15: no longer on the page: "getaift", "Eresen".

### petzen/PET-C-1760a.md

Image has "Johan Henrich Bleke".

### petzen/PET-M-1770a.md

**Wrong image: petzen-band1b-img61.jpg shows the 7 November 1773 Kruckeberg marriage, not this
1770 marriage** (the text cites image 58). The right image is already in the folder:
petzen-band1b-img58.jpg. Against that image the transliteration agrees, except "copulirt" is
written "copuliret" and Heeßen is spelled as you have it. "from no. Evesen" lacks the number
11.

Update, 27 December, pull request 15: no longer on the page: "from no. Evesen".

### petzen/PET-B-1770c.md

"jünigsten" should be "jüngsten". Image has "Brudern" without umlaut; it is the dative
singular/plural after "von".

Update, 27 December, pull request 15: no longer on the page: "jünigsten".

### petzen/PET-B-1773a.md

"Moellern" is written after "Philippina" and crossed out (not mentioned). The word "des" is
missing in the original before "Johann Heinrich", so the transliteration is right. Image: "Anna
Engel" and "Christina" (not "Anne", "Christine"). Tables: "Phlippina", "Maarie", "Annne"; the
second sponsor lacks "Sophia". Record section has the name in another order (Anna Philippine
Maria).

Update, 27 December, pull request 15: no longer on the page: "Phlippina", "Maarie", "Annne".

### petzen/PET-B-1775a.md

Agrees with the image, apart from "Blecken" (child, father), "d 15ten" and "Töchterl." Typos:
"Meaining", "an Latin", "of of", "falling love", "gebohrens Töchter".

Update, 27 December, pull request 15: no longer on the page: "Meaining", "an Latin", "of of",
"falling love".

### petzen/PET-B-1775c.md

Image has "Die Gevatterin war" (singular), so translate "The godmother was". Marginal note
reads "† d: 4. Mai 1846". The mother is called Ilse Margarethe Elisabeth here but Anna Maria
Elisabeth in the other entries (correctly transliterated; worth a note). The word "des" stands
before "Johann Heinrich". Typos: "begotton", "Ilsee".

Update, 27 December, pull request 15: no longer on the page: "begotton", "Ilsee".

### petzen/PET-B-1776b.md

**"Mom[k/d]hoft" reads "Monckhoff"** (Mönckhoff; the same name is in entry 40 above).
**"ehelich Sohn" reads "eheleibl. Sohn".** "Penzen" should be "Peezen" (Petzen), in
transliteration and translation. Image has "Friderich" (not "Fridrich") and "Philippina".

### petzen/PET-B-1778b.md

Image has "Ernestina" (not "Ernestine"), "Ilsa" (not "Ilse") and "Septbr". Typos: "Belken",
":wq" left in the Record section, "geb.. Möllern".

Update, 27 December, pull request 15: no longer on the page: "Belken", ":wq", "geb.. Möllern".

### petzen/PET-D-1779a.md

"Sein Krankhiet was" should be "Seine Krankheit war". Image has "bößartige" and "d 10ten".
Typos: "image 2323" (file says 223), "illnes"; "was buried" twice.

Update, 27 December, pull request 15: no longer on the page: "Sein Krankhiet was", "image
2323".

### windheim/WIND-B-1831a.md

**"[?zehnten]" reads "achtzehnten"**, the 18th in words. "Buuck" is written "Buuk" throughout.
First sponsor reads "Charl. Dormanns" (Charlotte); Margr. Buuk's 44 is "n. 44" (house number).
**The translation has only the column headings; the entry row is missing.** The caption says
entry 128 for the transliteration; the entry is 12. The headings with [??] can be filled from
the 1833 page: "Laufende Nr." Typo: "translitration", "Sponsers".

Update, 27 December, pull request 15: no longer on the page: "translitration", "Sponsers".

### windheim/WIND-B-1833a.md

**House number is 78, not 109** (109 belongs to entry 130 below), in transliteration and
translation. **"[vierten?]" is certain: the day of birth in words ("vierten / 4ten Novbr."), so
the note about birth order should go.** "[?]" after Buuck is "Col." (Colon). **"[??sch ??ttog]"
reads "Past. Hartog" and belongs to the entry above** (128, the added statement on the father);
the remarks column for Buuk is empty. **"18 Januar 1831" is the birth date of the previous
child**, not part of the sponsors: the heading reads "Taufzeugen. Nachricht wann das vorige
Kind geboren ist". Other headings: "Laufende Nr.", "Wie lange die Eltern in der Ehe?", "der
wievielte Sohn / die wievielte Tochter" (last one uncertain). Sponsors: "n. 78", "n. 47" are
house numbers. Captions say entry 128; it is 129. Typo: "Janary".

Update, 27 December, pull request 15: no longer on the page: "Janary".

Update, 27 December, pull request 16: corrected from the image.

### windheim/WIND-B-1836a.md

**The translation table is a copy of the 1833 entry (Ernst Friedrich Conrad) and does not
belong here; there is no transliteration.** The image reads: "136. Sophie Wilhelmine Luise |
zwei u. zwanzigsten 22 November 11 Uhr Abends | ehel. | Ernst Dietrich Buuk, Col." ("65" stands
in the column to the left of 136). The Record section still has "pages ??" and Volume 4's
description.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: no longer on the page: "pages ??".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### kleinenbremen/KLE-B-1778a.md

Image has "Cathrina Elisabet" and a bracket before "(Niederhahne", probably an alternative or
farm name. Sponsor: "Ilsa Margretha Hartings, Diekmansche zu **Nammen**" is likelier than
"Ha[nna]" (uncertain). "Nahme des Eltern" and "der Kindes" look like slips for "der Eltern",
"des Kindes"; the headings are not in the image shown. The Family Relationships section is
empty.

### petzen/PET-M-1704a.md

**"D[e]k[h]..." reads approximately "Dekbahr"** (uncertain; perhaps Deckbergen). "und M. Anna"
could also be "W." (*Witwe*); compare other M and W on the full page. The date "15. t. 8br" is
October.

### petzen/PET-B-1679a.md

**The unread words can be filled: "Culeman zu Evessen, Sohn, Johan Tönnis, getaufft, den 30
Aprilis, gefattern, Tönnis Jäger, Hinrig Vogt zu Nammen, u: der Müller zu Nammen"** ("Culeman
at Evesen, son Johan Tönnis ... and the miller at Nammen"). The transliteration stands under a
heading "Translation". Typos: "The baptism of is", "Namnen", "followed my".

Update, 27 December: the typo "followed my" is gone.

Update, 27 December, pull request 15: no longer on the page: "The baptism of is", "Namnen".

### buchholz/BUC-B-1804a.md

**"[Alt] 25" reads "al. Arens" (*alias* Arens): father "Johann Dietr Kleinschmidt al. Arens,
Col. und Marg. Elis. geb. Kleinschmidts"**, and **the child's "[auf/aus?] [?????]" reads "al.
Arens."** too. So the family used a second (farm) name, Arens; "Col." (Colon) is his status.
**The marriage column reads "vid. Cop. N. 9 vom Jahr 1799"**: "see marriage no. 9 of the year
1799". Second sponsor "Henr. Herm. Kleinschmidt". The crossed-out words look like "[al.] Arens.
Der Großvater". Place reads "Großen Heerse". Entry number 9 stands above the place. Typos:
"Taufte", "illegitmate", "Trabe", "reisidence"; "ehelich" untranslated.

Update, 27 December, pull request 15: no longer on the page: "illegitmate", "Trabe",
"reisidence".

### petzen/PET-B-1696a.md

**The mother's second name reads "Ilsabeÿ", not "Elsbeÿ"**; the same form is clear in the first
entry of the page (Catharina Ilsabeÿ), so the note needs changing. Surname "Notmeÿers", father
"Kruckeberg". "unehelich gezeugtes". Image has "getauffdet" for "getauft" and "gefatter". **The
date may not be 2 February.** The image has "2" and a second character, possibly 24 or 27, and
the entries before and after are dated 24 February and 8 March. Worth checking on the full-size
page.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1727a.md

Year: the title and table say 1727, the Record section says 28 September 1728; one is wrong.
"Berenbsuch" should be "Berenbusch", "copuliet" should be "copuliret".

Update, 27 December, pull request 15: no longer on the page: "Berenbsuch", "copuliet".

### petzen/PET-B-1728a.md

The doubled "H" before "Herman Wiese" may be "H." for *Herr* or a false start; your reading "H
Herman" is fair. "Söhnlein", "getaufft gevattern". The translation leaves out the child's name,
Johann Friedrich. Typos: "Tönnnis", "Krücekberg", "labled", "baptims", "grammer". The note
about the "s": "Krückebergs" is genitive, as you say.

Update, 27 December, pull request 15: no longer on the page: "Tönnnis", "Krücekberg", "labled",
"baptims", "grammer".

### petzen/PET-B-1731a.md

**First sponsor reads "Rudolphina Mönckhoffs", not "Rudolpha Mönhkhoffs"** (transliteration,
tables). Fourth sponsor "Anna Margaretha". Father "Krückebergs" (genitive), "Henrich". Typos:
"getafut", "Rudolphian".

Update, 27 December, pull request 15: no longer on the page: "getafut", "Rudolphian".

Update, 27 December, pull request 16: no longer on the page: "Rudolpha Mönhkhoffs".

### petzen/PET-B-1733a.md

"getrauft" should be "getauft". Image has "Johan", "im Berenbusche", "Söhnl.", "Schäffer"; date
"6t" (not "6th"). "Jobst Hinrich" appears underlined or lined through in ink; worth a look at
the full image. "Krückeberg Hinrich of Berenbusch" in the Record section has a stray "Hinrich".

Update, 27 December, pull request 15: no longer on the page: "getrauft", "Krückeberg Hinrich of
Berenbusch".

### petzen/PET-D-1734a.md

**"[H?]" before Krückeberg and before Sieckmanns is most likely "It." (*Item*, "likewise"), not
an initial H.** So the father is only "Krückeberg", and the table, title text and translation
should drop "H.". The sign differs from the capital H and looks like the "It" sign in the 1741
burial entries. "begrab laß" reads "begrab[en] laß[en]". Typos: "Unamed", "Konfimierten",
"Ruldolphine".

Update, 27 December, pull request 15: no longer on the page: "Unamed", "Ruldolphine".

### petzen/PET-B-1736a.md

"tauft lassen" reads "tauffen laßen". The two letters are "BB."; "v. BB." as Berenbusch is
supported by "in B.B." in 1739. The introduction calls the child Anna Dorothea Elisabeth, but
the baptism has only Dorothea Elisabeth. Translation word order: "Krückeberg of Berenbusch had
a little daughter baptized, Dorothea Elisabeth".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1739a.md

**"[benamst?] [uncertain] [seina?] Gevatter Valsing" reads "benamset von / sein[em] Gevatter
Valsing"**: "named Johann Wilhelm by his godfather Valsing". "[in]" is clear. The entry begins
"d 11t hÿ". **The introduction says he was buried on 11 February 1739 at age 8¾; that is the
baptism date**, the burial link is 1747. Typos: "Berenbsuch", "imaage".

Update, 27 December, pull request 15: no longer on the page: "Berenbsuch", "imaage".

### petzen/PET-D-1741a.md

"&" between 13 and 15 is a dark sign, possibly "J" (Jahr) with a blot. "Dito" and "gleichfals".
Typos: "gleichfals (likewise)" is spelled two ways, "2 month", "translates a".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1741b.md

**The entry begins with "It." (*Item*, "likewise"), not transliterated.** "[blind] [??]
[gewesen?]" may read "blind v. elend gewest" ("was blind and wretched"; v. = und), uncertain.
**The sign after "6" is most likely the Reichsthaler sign: "jährl. 6 Rthl. genoßen"** (received
6 thalers a year). Typo: "Behrnbusch".

### petzen/PET-B-1741a.md

**"[genennet] von der Fr. Verwalterin Gaden zur Hökersau getauffet" means the child was named
Sophia Maria by Mrs. Gaden, that is, she was the sponsor, not the one who baptized.** The 6
December and 7 January entries on the same page use the same formula ("benamset von ...", "von
Landjäger Picht ... der Name gegeben"). Suggest: "a little daughter named Sophia Maria by Mrs.
Gaden, the steward's wife at Hökersau, was baptized". Image has "Kruckeberg" and "Töchterlein".
The heading "Transliteration" appears twice.

### petzen/PET-D-1742a.md

Image has "æt. 6 und 44 woch."; "Jahr" is not written, so it belongs in brackets. "eine
Tochter". Translation: "Ann Dorothea" lacks Elisabeth. Typo: "Janaury".

Update, 27 December, pull request 15: no longer on the page: "Ann Dorothea", "Janaury".

### petzen/PET-B-1744a.md

**"G[eorg] / Frerkings" most likely reads "sind gewes[en] / Freerkings"**: "The sponsors were
Freerking's ...", so there is no Georg. The small words above the line look like "v." (und)
before Ahldags and "Sohn" after it: "Freerkings v. Ahldags Sohn", so probably Ahldag's son
(uncertain). Then "Weiland in Behrenbusch". Suggest changing the godfather table and note too.
Typos: "ommitted", "Janmuary", "inifinitive", "meaing", "infinitive is benennt" (benennen), "it
is unclear word precedes", "It is might be".

Update, 27 December, pull request 15: no longer on the page: "ommitted", "Janmuary",
"inifinitive", "meaing", "it is unclear word precedes", "It is might be".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1746b.md

Image has "d. 26t", "Eleonor**a**" and "Bernbusch". "aus" untranslated.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1747a.md

Image has "Krükeberg" (child) and "Johan Henrich" (father). Otherwise correct.

### petzen/PET-B-1750a.md

Image has "Krükeberg" for the child. Otherwise correct.

### petzen/PET-C-1755a.md

**The heading says last four entries but only three are given; the first is missing: "Anna Ilsa
Margaretha Harmenings, Röcke".** Image has "Sophia Maria", "Bernb[usch]" and "Charlotta".
Record section says image 313; the file says 310.

### petzen/PET-D-1757a.md

**Three different burial dates: 28 January (transliteration, matches the image), 26 January
(table, introduction), 16 January (Record section).** Image has "Eleonora", "Bernbusch", and a
crossed-out word ("Nor", probably a started Nordholz) after "zu". The link for her baptism goes
to PET-B-1746a.md, which is Johann Heinrich Bleken; it should be PET-B-1746b.md.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-C-1757a.md

**First name's bracket reads "(Pichtsmeier)", not "Pühlsmeier"**; compare "Picht aus Nammen"
further down. Image has "Johan Henrich" (both), "Anthon", "Herman Henrich", "Eversen".

### petzen/PET-D-1757b.md

Image has "Bernbusch" and "Jahr" ("Jarhe" is a typo).

Update, 27 December, pull request 15: no longer on the page: "Jarhe".

### petzen/PET-M-1758a.md

**The table gives the marriage as 29 September 1758; the image and transliteration say 29
January.** Image has "Bernbusch", "Ilsa", "copuliret". Typos: "Margearethe", "Henirch".

Update, 27 December, pull request 15: no longer on the page: "Margearethe", "Henirch".

### petzen/PET-B-1759a.md

Image has "Gev." ("Gav." is a typo), "Johan Henrich", "Wiesen, Engelkings un[d]". Typos:
"Henirch", "Krückberg"; "and" inside the German text.

Update, 27 December, pull request 15: no longer on the page: "Henirch", "Krückberg".

### petzen/PET-D-1759a.md

Image has "Bernbusch", "Jahr". Typo: "Henirch".

Update, 27 December, pull request 15: no longer on the page: "Henirch".

### petzen/PET-M-1761a.md

Image has "Krükkeberg", "Seegers" and "copuliret". Typo: "Henirch".

Update, 27 December, pull request 15: no longer on the page: "Henirch".

### petzen/PET-C-1764a.md

**Entry 4 reads "Lohmeier", not "Hofmeier"; the word above it reads "Scheife[r]".** **Entry 5
is "Cord Pape", not "Carl Pape"** (compare the C-a-r-l of entries 3 and 6). "Petzen" is written
"Pezen" both times. In the translation Klodthacke is listed twice, once still in German, and
the caption is repeated.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1765c.md

**"ehelich Sohn" reads "eheleibl. Sohn".** Date reads "Mart." The marriage date in the note, 29
Sep. 1758, should be 29 January 1758 (see PET-M-1758a). Typo: "on on".

Update, 27 December, pull request 15: no longer on the page: "on on".

### petzen/PET-B-1767a.md

**The table gives the sponsor as Jobst Wilhelm Weiland; the image and transliteration say Jobst
Heinrich Weiland.** The transliteration agrees with the image. Translation: "from" is missing
before Berenbusch.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1771a.md

Image has "d 23ten" and "todtgebohrnes" (not "Todtgebohrens"). "d" untranslated.

### petzen/PET-D-1773a.md

**Last word is "worden", not "wurde".** "todtgebohrnes" (not "todtgebohrens"). Typos: "sone",
"Berenbush".

Update, 27 December, pull request 15: no longer on the page: "sone", "Berenbush".

### petzen/PET-D-1773b.md

**The husband is written "Johann Krückebergs"; "Heinrich" is not in the image** and should be
in brackets. **"alt worden 36 Jahr", not "alt wurde 36 Jahre".** "gestorben im Kindbette" (not
"in"), "hieselbst" (not "hierselbst"). The Transliteration heading is empty; the text stands
under "Translation".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1773a.md

**"Ilse" most likely reads "Jfr." (*Jungfer*, an unmarried woman's title): "mit Jfr Anna Maria
Elisabeth geb. Schækeln".** This would affect the bride's name in the tables, Record section
and translation; please check on the full-size image. "Wittwer" is written above a crossed-out
word ("Ehemann"). Image has "copuliret".

### petzen/PET-B-1775b.md

**The entry number is cut off at the left edge and ends in 9, probably 29, not 10** (7 February
is entry 7 and 17 December is entry 43 that year). Mother is "Anna **Maria** Elisabeth geb.
**Schekeln**". Translation: "Marie Elisabeth born Schekele" lacks Anna. Typos: "Trasnlation",
"begotton".

Update, 27 December, pull request 15: no longer on the page: "Trasnlation", "begotton".

### petzen/PET-C-1778a.md

Image has "Kruckeberg" without umlaut. Line 1 is "Johan Heinrich Ahldag aus Evesen", if you
want to fill it in. Typos: "Confimation", "translitered".

Update, 27 December, pull request 15: no longer on the page: "Confimation", "translitered".

### petzen/PET-B-1779b.md

Transliteration agrees with the image ("getaufft"; the month in the margin is readable as
"Mai"). The note links Hockers Aue to image 274; the linked page says image 279, and quotes the
godmother as "Margedalenna", "Hockerers". Translation: "April ... April" twice. Typo:
"adminstrator".

Update, 27 December, pull request 15: no longer on the page: "adminstrator".

### petzen/PET-C-1781a.md

Agrees with the image. Year heading "Confirmati aō 1781" could be added.

### petzen/PET-B-1782a.md

**First sponsor is "Johanna Sophia Magdalena Wilkeningen", not "Margdelena"** (table,
transliteration, translation). **"Tochter" is written above a crossed-out "Sohn"** (worth
noting). Image has "Sophia Charlotta" for the child and "Sophia Charlotta Röseners" for the
sponsor, "Kruckebergen" (not "Kruckenbergen"), "Peezen", "Hockers Aue". Translation:
"Krückenberg". Typos: "Baptsim", "Charolotte", "Enlgish".

Update, 27 December, pull request 15: no longer on the page: "Krückenberg", "Baptsim",
"Charolotte", "Enlgish".

### petzen/PET-C-1789a.md

**Image has "Christina Krückebergen", not "Christine Kruckenbergen".** Record section says page
415; the image shows page 405. Typos: "Domoinica", title "Confirmation Confirmation",
"Gestorbenden".

Update, 27 December, pull request 15: no longer on the page: "Domoinica", "Confirmation
Confirmation", "Gestorbenden".

### petzen/PET-M-1790a.md

**The date is "d 8ten Aug", not 2 August.** The digit is the same as the 8 of entry number 8
next to it (the "2"-like stroke is the "ten" ending). This affects the transliteration,
translation, table and Record section. Image has "Anna Catharina Sophia" and "copulirt". Typo:
"recorded are on page 5 on entry 8".

Update, 27 December, pull request 15: no longer on the page: "recorded are on page 5 on entry
8".

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-M-1790c.md

**The place reads "Meinsen", as in your table; "Meissen[faded, ambiguous]" and the Record
section ("Meissen No 4") should follow it, with No 41.** The death year of the groom is written
"22" with a correction below. "aus Berenbusch" reads "von Berenbusch"; date "12ten Octobr".

Update, 27 December, pull request 16: corrected from the image.

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1791a.md

**After "No" the number was left blank in the register** (bar over the o, no figure): suggest
"No [blank]" instead of "Noo". Mother is "Catharina Margaretha". "ergeugter" should be
"erzeugter". Typos: "One 25th Apr.", "Recrd", "wife Ehefrau".

Update, 27 December, pull request 15: no longer on the page: "ergeugter", "One 25th Apr.",
"Recrd", "wife Ehefrau".

### petzen/PET-C-1792a.md

**"Roefener" reads "Roesener"** (long s; the Rösener family). Image has "Carl Friderich
Gottlieb". "Peezen". Text says entry 3; it is entry 2. *Dominica* means "Sunday" (*dominica
dies*, the Lord's day), so the note can be answered. Quasimodogeniti is given here as 2nd
Sunday after Easter and on other pages as 1st; it is the first Sunday after Easter. Volume
title is only "V". Typo: "Domoinica".

Update, 27 December, pull request 15: no longer on the page: "Domoinica".

Update, 27 December, pull request 16: no longer on the page: "Roefener".

### petzen/PET-B-1792a.md

Image has "Christinen Philippinen Eleonoren" and "aus Evesen" ("Evensen" is a typo, also in the
translation). The farm number after "No" is not visible at the edge of the image. The note "10
was apparently written as 10 ... to write 10" makes no sense as it stands. Typos:
"Kruückeberg", "sheperd".

Update, 27 December, pull request 15: no longer on the page: "Evensen", "Kruückeberg",
"sheperd".

### petzen/PET-B-1793a.md

**"d [1?]ten geb. Tochter" is a birth date: "erzeugte und d 15ten geb. Tochter"** ("born on the
15th", probably of April), not "1st born daughter". The table row "1st daughter" should go.
**The mother's first name reads "Christina Sophia", not "Katherina Sophie".** (Elsewhere she is
Anna Catharina Sophia, so worth a note.) **"[gemeinsam?]" reads "gewesen"**: "Gevattern sind
gewesen". Third sponsor "Rinnen", listed twice in the transliteration. Typos: "Eloenora",
"Gevatttern", "Kruckenbergen", "Sophienée"; two lines left as "aus".

Update, 27 December, pull request 15: no longer on the page: "Eloenora", "Gevatttern",
"Sophienée".

Update, 27 December, pull request 16: no longer on the page: "Katherina Sophie".

### petzen/PET-D-1794a.md

**"Schwächgen[?]" reads "Schürckgen"** (the word is also in the burial just above that of 27
August 1773, for a three-day-old child). It is most likely the dialect word for convulsions in
children (*Schäuerchen*); the meaning is my inference, so please check Thode. "Heinrich
Cromers" is crossed out and "Krückebergs" written above it. Image has "Anna Catharina Sophia".
The translation is inside the same block as the transliteration. Typo: "illnes".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1794a.md

This page repeats the 1812 marriage, so the corrections listed under PET-M-1812a apply here
too: banns on "8ten 15ten u. 22ten März", "Jungfer", "der Beichtenden und des Küsters Crömer",
and no "[Sohn]" needed. The page title says "1794 ... Marriage", but it is about her birth.
"Benner" does not occur in this record.

Update, 27 December: the "Benner" note is removed.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-C-1795a.md

**First girl reads "Sophie Caroline Werner", not "Wagner".** Image has "Sophie" ("Söphie" is a
typo; the title and table have it too) and "Quasimodogeniti". "2nd Sunday after Easter" should
be 1st Sunday after Easter. Typo: "entried".

Update, 27 December, pull request 15: no longer on the page: "Söphie", "entried".

Update, 27 December, pull request 16: no longer on the page: "Wagner".

### petzen/PET-B-1798a.md

**The later note "cop. 10.10.24" (married 10 October 1824) above the child's name is not
transliterated.** Month is contradictory: the table says February 1798, the headings and the
text say January; please check on page 135. The mother is "Anne", not "Anna", Christine. The
translation table's last row still has the abbreviations. Typos: "Chritine", "Orstschaft",
"Margharethe", "House #er".

Update, 27 December, pull request 15: no longer on the page: "Chritine", "Orstschaft",
"Margharethe", "House #er".

### petzen/PET-B-1798b.md

Child is written "Christine Luise". Mother "Kathar: Sophie Krömer" agrees. The translation
gives the entry number as 3; it is 24; its caption names Anne Christine Eleonore, a copy of the
other page; heading says "Entry 14". "Gevatt[ron]" is "Gevattern", and "[au]s" is the usual
abbreviation for "aus". Typos: "Orstschaft", "Sophe".

Update, 27 December, pull request 15: no longer on the page: "Entry 14", "Orstschaft", "Sophe".

### petzen/PET-D-1801a.md

**"nachgelaßen, blindgebohrne Tochter" reads "nachgelaßene, blindgebohrne Tochter"** =
"surviving daughter, born blind". *Nachgelassene Tochter* normally means the daughter left
behind by a dead father, which supports your note that Jobst is a slip for the older Johann
Heinrich (†1759); it does not mean "belonging to the household", so the translation and that
sentence of the note could be changed. Place is written "Bärnbusch".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1802b.md

**"[geschwächt?]" is clear: "von ihm vor einigen Jahren geschwächt."** **The heading "Sh" reads
"Nr"** (house number), so the question about "Sh" is solved, here and in PET-M-1803a.md.
"Ortschaft" is "Ort" in both headings; "Baerenb:", "Philippine". The first table gives the
bride's place as Evesen; the image says Meinsen. Groom's status "Leibzüchter" agrees. Typos:
"sexaul", "ambigous", "idomatic", "premartial", "Widow" for Widower.

Update, 27 December, pull request 15: no longer on the page: "sexaul", "ambigous".

### petzen/PET-M-1803a.md

**"Sh" is "Nr" (house number)**, as above. Month is "Mart". "Jggs" is *Junggeselle*. The later
notes begin "geb." or "get." (not certain); 18.4.79 is the baptism date on your 1779 page, so
"get." makes sense. Typo: "Verzeiches".

Update, 27 December, pull request 15: no longer on the page: "Verzeiches".

### petzen/PET-B-1803a.md

Agrees with the image. "aus Meinsen" stands directly under Christine Ph: Techtmeÿer and ends in
her line, so it belongs to her (the bride of 1790 came from Meinsen), and the caution in the
note can go. "Fr" is *Frau* (Mrs.), not "Ms."

### petzen/PET-B-1803b.md

Agrees with the image ("Cathar: Soph: geb: Krömer"). Typo: "Gewattern".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1803c.md

Agrees with the image. "Fr" probably stands for both women (*Frauen* Kruckeberg and Weyland).
Typo: "Gewattern".

### petzen/PET-C-1805a.md

The Record section says image 192; the figure file is image 198. "geb Tegtmeiern" should be
"geb. Tegtmeiern". Column title "Mutter's Name" in the translation should be "Mother's Name".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1805a.md

**The bracketed word in the remarks is "Maurer" (mason), not "Mann":** "Er war ein stiller
treuer fleißiger Maurer ein recht nützliches Mitglied der Gemeine." The translation should read
"a quiet, loyal, hard-working mason", and the note's question about the occupation is then
answered. **The word before the last "Kruckeb:" is probably "verehl." (verehelichte, married
name)**, so the mother is Christine Rösener from Evesen, married name Krückeberg; the
translation now has "[geb.]", which is the opposite. The surname in the entry is written
"Krückeberg", not "Krickeberg" (title, Facts and transliteration). "Gemeinde" is written
"Gemeine". Typos: "Jarhe", "Totes" for "Todes", "Hinterbliebende" for "Hinterbliebene".

Update, 27 December, pull request 15: no longer on the page: "Jarhe", "Hinterbliebende".

### petzen/PET-C-1806a.md

**The confirmation date in the Facts, "20 March 30 1806", is garbled.** Easter 1806 was 6
April, so Quasimodogeniti was 13 April 1806. Typo: "Heinrch".

Update, 27 December, pull request 15: no longer on the page: "20 March 30 1806", "Heinrch".

### petzen/PET-B-1806a.md

**The note calls Carl Friedrich Gottlieb Krückeberg the "grandfather" and Jobst Heinrich "the
son".** He is only a sponsor here, and your other pages make him Jobst Heinrich's brother.
"Johan" is written "Johann" in the entry; "Leonore" is written "Lenore"; "Lutheraner
Confession" is "Lutherischer Confession". Translation: "Nov. 10. in Bärenbusch" should be "No.
10". Typos: "Phlippine", "Schoemaker", "Bärenbush"; "das 4ten Kind" should be "das 4te Kind".

Update, 27 December, pull request 15: no longer on the page: "Nov. 10. in Bärenbusch",
"Phlippine", "Schoemaker", "Bärenbush".

### petzen/PET-B-1807a.md

The transliteration is right except that "Leonore" is written "Lenore". The long note needs
correcting. **Hans Heinrich Wilharm's wedding to Anne Marie Philippine Blecke is given as both
8 May 1796 and 27 August 1797; the second is the wedding to her sister Sophie Ernestine.**
**"born on 10 April 1779" should be 10 April 1797, and "born 4 May 1883" should be 1783.** The
links PET-B-1783a and PET-B-1760a should probably be PET-B-1783c and PET-B-1760b. The last
sentence of the note breaks off ("We know this because their"). Typos: "Werkmesiter",
"Februray", "palce", "21th", "Together they had three daughters together", "Heinrich Wilharms
first wife".

Update, 27 December, pull request 15: no longer on the page: "born 4 May 1883", "We know this
because their", "Werkmesiter", "Februray", "palce", "21th", "Together they had three daughters
together", "Heinrich Wilharms first wife".

### petzen/PET-C-1811a.md

**The bracketed word in the heading "[Leÿß?/Leüß?]" is "Fürstl." (written "Füstl."):** "aus dem
Fürstl. Schaumbl. Lippl.", that is, "from the Princely Schaumburg-Lippe" (part of the parish).
The word "Kinder" after "Confirmirten" is left out. **The confirmation date is given as 14
April and as 7 April 1811; both are wrong.** Easter was 14 April 1811, so Quasimodogeniti, the
first (not second) Sunday after Easter, was 21 April. **The Record names the wrong girl,
"Chrisinte Louise"; this page is about Anne Christine Lenore.** Entry 19 is "Anne Marie
Elisabeth Stedings", and her mother is "geb. Wöbkings", not "Wöbklings". Entry 20 has "Lenore",
"Anne" (not "Anna") and "Tegtmeiers". Typos: "Heinrch", "Qadsimodogeniti", "Petzenm", "Wohort",
"Bermerkungen".

Update, 27 December, pull request 15: no longer on the page: "Chrisinte Louise", "Heinrch",
"Qadsimodogeniti", "Petzenm", "Wohort", "Bermerkungen".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-C-1811b.md

Same heading word: "Fürstl.", and "Kinder" is missing. **The confirmation date 7 April 1811
should be 21 April 1811.** The girl's surname is written "Kruckebergs". Typos:
"Quadsimodogeniti", "Wohort", "Bermerkungen", "Name of the Father Vaters", "Name of the Mother
Mutter", "Childs".

Update, 27 December, pull request 15: no longer on the page: "Quadsimodogeniti", "Wohort",
"Bermerkungen", "Name of the Father Vaters", "Name of the Mother Mutter", "Childs".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1812a.md

**The parents' house number in entry 32 (Weiland) is n. 31 in both columns; the "3[or: 31]" can
be resolved.** The last digit is overwritten, so a small doubt remains. The heading on page 245
reads "vom Jahr 1812", and page 244 "Geborne". "Leonore" is written "Lenore"; "Tönnies" and
"Charlotte" are correct as names, but the page has "Charolitte". The marriage sign before
13.3.03 is ⚭, not "cop." The caption says "December 1, 1812 Birth"; the birth was 2 December.
The second link to the mother's baptism, PET-B-1783a, should probably be PET-B-1783c. Typos:
"getaugt" (twice) for "getauft", "das 3ten Kind", "Krüeckeberg", "Carloline", "Bärebusch",
"Sieckmeirer"; in the translation of entry 32, "15th Decbr. 5 at 2 the morning" has a stray 5.
In the note, "The family could not have been born at no. 18" should probably say "The father".

Update, 27 December, pull request 15: no longer on the page: "Charolitte", "December 1, 1812
Birth", "getaugt", "Krüeckeberg", "Carloline", "Bärebusch", "Sieckmeirer", "The family could
not have been born at no. 18".

### petzen/PET-M-1812b.md

**The bride's third name is missing from the transliteration, translation and Facts: "Jungfer
Philippine Caroline Christine Krückebergs".** The word is "Jungfer", not "Jungfrau". The
question about "In" can be closed: it is a capital "In". The heading is "Kopulirte im
Kirchspiele Petzen". "Geburt u. Wohnort der Brat" should be "Geburts- u. Wohnort der Braut".
Colonus is "auf n. 11", not "aus n. 11". Typos: "Nordhotz", "Nordlotz" (Nordholz), "Jarhe",
"procalmiert", "Prädiger", "Papges", "22th". Both ages are given as 21, but the birth dates of
February 1792 make them 19 (groom) and 20 (bride); worth a short note.

Update, 27 December, pull request 15: no longer on the page: "Geburt u. Wohnort der Brat",
"Nordhotz", "Nordlotz", "Jarhe", "procalmiert", "Prädiger", "Papges", "22th".

### petzen/PET-M-1812a.md

**The third reading of the banns is "22ten März", not "28[29?]"; the three dates are successive
Sundays, 8, 15 and 22 March 1812.** The witnesses are "der Beichtenden und des Küsters Crömer"
(not "der Beichentende des Küster"): the people who had come to confession, and the sexton. The
1816 entry says the same in Latin form, "der Confitenten". "Jungfrau" is "Jungfer". "[Sohn]"
need not be supplied before "des verstorbenen", since "hinterlaßener Sohn" follows. "aus n. 10"
is "auf n. 10". Typos: "hinlerlaßener", "gestr.", "Prädiger", "15thn", "from.10", "proclamiert"
left untranslated, "bequesth", "leave hind", "survior", "explantion".

Update, 27 December, pull request 15: no longer on the page: "hinlerlaßener", "Prädiger",
"15thn", "from.10".

### petzen/PET-C-1816a.md

**The confirmation date is given as 31 March and 21 April 1816; the second is right** (Easter
was 14 April). **The Record says entry 16; it is entry 9 of the girls.** **Entry 10 is "Sophie
Louise Schmidts. Petzen n. 13"; Caroline Christine Jägers is entry 11.** The heading reads "der
am Sonntage Quasimodogeniti 1816 konfirmirten Kinder". Typos: "Quadsimodogeniti",
"Quadimodogeniti", "onm".

Update, 27 December, pull request 15: no longer on the page: "Quadsimodogeniti",
"Quadimodogeniti", "onm".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-M-1816a.md

**The second Facts block mixes up the two fathers:** it puts Johann Heinrich Krückeberg as the
groom's father in Röcke and Albrecht Klöpper as the bride's late father in Evesen. The first
Facts block is right. The Record section and page heading also appear twice, so the second
copies can probably be deleted. "Jungfrau" is "Jungfer"; "der zeitigen Prediger" is "dem
zeitigen Prediger"; "des zeiten Küsters" is "des zeitigen Küsters"; "hinterlassene" is written
"hinterlaßene"; "1st Decbr." is "1ten Decbr." A crossed-out note after the groom's baptism
date, probably "cop. 1.12.1816", is not mentioned. The caption says entry No. 1; it is No. 8.
The groom's age of 29 does not fit his baptism on 10 October 1790 (26). Typos: "Decmeber",
"Jungeselle", "verstorbeneen", "adrress", "later father" (late), "surving daugher", "Röckae",
"Factrs", "mo. 19".

Update, 27 December, pull request 15: no longer on the page: "Decmeber", "Jungeselle",
"verstorbeneen", "adrress", "later father", "surving daugher", "Röckae", "Factrs", "mo. 19".

### petzen/PET-C-1817a.md

**The page is 447, not 438 (Record section).** The unread word in entry 5 is "beÿ": "Caroline
Philippine Winckelhacken. Petzen beÿ n. 25"; the surname has "ck", not "d". Entry 6 is written
"Krückebergs" and entry 7 "Wilharms". "The 9th Mädchen" should be the 6th. The heading
"Mädchens" is on the page. Typos: "Qadsimodogeniti", "Quadimodogeniti", "ommited".

Update, 27 December, pull request 15: no longer on the page: "Qadsimodogeniti",
"Quadimodogeniti", "ommited".

### petzen/PET-C-1817b.md

**The confirmation date should be 13 April 1817, not 6 April, which was Easter Sunday.** The
page is 447, not 438. "The 9th Mädchen" should be the 12th. Entry 11 is "Röseners". Typos:
"Qadsimodogeniti", "Quadimodogeniti".

Update, 27 December, pull request 15: no longer on the page: "Qadsimodogeniti",
"Quadimodogeniti".

### petzen/PET-D-1819a.md

"Reinen-Neelhof" is a fair reading: "auf dem Reinen-Neelhof". (Uncertain: the Neelhof may be
the farm that gave its name to today's Neelhof area at Bückeburg, rather than a family name.)
The column heading includes "Religion" after "Stand", and it is "Ursach des Todes".
Brustkrankheit is simply "chest disease"; "pneumonia/consumption" is an interpretation. Typos:
"ißt" for "ist", "Nachmmittags", "penumonia", "daugher", "Philippiine", and missing space after
"Krückebergs;".

Update, 27 December, pull request 15: no longer on the page: "Nachmmittags", "penumonia",
"daugher", "Philippiine".

### petzen/PET-C-1820a.md

**The Facts date 2 April 1820 is Easter Sunday; Quasimodogeniti was 9 April 1820.** The
abbreviation at the end of the heading is "Schaumbl." (Schaumburgischen). Entry 2 reads
"Ahldag", not "Alldag". The title word "Verzeichniß" above the heading is left out. Typos:
"Quasidmodgeniti", "Quasimodogentiti", "Sonday".

Update, 27 December, pull request 15: no longer on the page: "Quasidmodgeniti",
"Quasimodogentiti", "Sonday".

### petzen/PET-C-1821a.md

**The note says Quasimodogeniti 1821 was 8 April; the Facts say 29 April. The Facts are right**
(Easter was 22 April). The translated heading says page 448 and leaves out "Quasimodogeniti
Sunday"; it should be 449. Typos: "Quasidmodgeniti", "Confrimation".

Update, 27 December, pull request 15: no longer on the page: "Quasidmodgeniti", "Confrimation".

### petzen/PET-D-1822a.md

The transliteration is right in content. The caption says entry 1; it is entry 5. The Record
says "pages 652 and 652" (653). In the note, the link to PET-B-1744a is in AsciiDoc form
("xref:PET-B-1744a.adoc[...]") and will not work in MyST. The cross-reference for Leibzüchter
gives the marriage of 1791 with a link to PET-M-1790e; the year should be checked. Typos:
"Liebzüchter", "24tne", "Monten" (Monaten), "Wittver" (Wittwer), "Vestorbene", "Begräbnises",
"Ursaches Todes", "Hinterbliebende", "Bemerkerungen", "Survivors's", "Surivors", "most
plausible location" (the most), title of Record "Krückeberg Death in 1822".

Update, 27 December: the link to PET-B-1744a is fixed. The other points are still open.

Update, 27 December, pull request 15: no longer on the page: "pages 652 and 652",
"Liebzüchter", "24tne", "Monten", "Vestorbene", "Hinterbliebende", "Bemerkerungen", "Surivors",
"Krückeberg Death in 1822".

### petzen/PET-D-1822b.md

**The month of the widow's death can be read as "May" (8 May 1849);** it is in another hand and
slightly uncertain. The cause is "Krämpfen u. Blutsturz", not "Krämpsen". "aus n. 10" is "auf
n. 10". The captions of both tables name Johann Heinrich; the entry is for Jobst Heinrich. The
Record says "pages 654 and 654" (655). In the note, the sentence "In territories like
Schaumburg-Lippe, small villages such as Berenbusch did not have independent guilds. Instead:"
breaks off. Typos: "Witve", "nachmittages", "24tn", "OCt.", "Hemorrhanging",
"Schusteramtsmeiter", "Vestorbene", "Begräbenises", "Hinterbliebende", "Bemerkerungen", "widow
4 children" (widow and 4 children).

Update, 27 December, pull request 15: no longer on the page: "pages 654 and 654", "In
territories like Schaumburg-Lippe, small villages such as Berenbusch did not have independent
guilds. Instead:", "24tn", "OCt.", "Hemorrhanging", "Schusteramtsmeiter", "Vestorbene",
"Begräbenises", "Hinterbliebende", "Bemerkerungen", "widow 4 children".

### petzen/PET-M-1822a.md

**The opening sentence is for another marriage: it says 12 March 1822 and names Johann Heinrich
Klöpper as the widower.** It should be 12 May 1822 and Friedrich Wilhelm Drifftmeier.
"Jungfrau" is "Jungfer". The heading is "Kopulirte im Kirchspiele Petzen", and the column title
is "Geburts und Wohnort". Typos: "Marraige", "vom dem", "Jhr", "Iin the year)", "Prädiger";
"Dri[ff]tmeier" can lose its brackets.

Update, 27 December, pull request 15: no longer on the page: "Marraige", "Iin the year)",
"Prädiger".

### petzen/PET-M-1826a.md

**"Jungfer" is written above the bride's name and is missing from the transliteration.** The
column title is "Name, Religion u. Geburtsort der Braut" (no "Wohnort"). The heading is
"Kopulirte im Kirchspiele Petzen". Translation: "proclaimed in the church at on" lacks
"Petzen". Typos: "Philippiine", "Chrisitine", "poages", "Prädiger", "son an principal heir".

Update, 27 December, pull request 15: no longer on the page: "proclaimed in the church at on",
"Philippiine", "Chrisitine", "poages", "Prädiger".

### frille/FRI-M-1833a.md

**The page still carries the text of the 1826 Bleeke marriage (you have a TODO there). The
image, entry 1 of 1833, reads:** groom Christian Friedrich Kellermeÿer, Col. v. No 18 in
Päpinghausen; father Johann Heinrich Kellermeÿer, Col. v. No 18 in Päpinghausen (verstorben;
the word in brackets is hard to read); 29 J.; Mündig; Unverehlicht; bride Sophie Luise
Krückeberg von No 10 in Berenbusch; father Johann Heinrich Krückeberg, Col. v. No 10 in
Berenbusch; 30 J.; Mündig; Unverehlicht; Vier und zwanzigsten (24) Februar; Schütz. The page
heading must be changed to 1833 as well; the Record and the source link should be checked
against the right volume (1831 to 1845). "Mündig" means "of age", not "verbally".

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: no longer on the page: "verbally". The page is now in the
new section "Krückeberg in Frille".

### wallensen/WAL-B-1822a.md

The heading reads "Name der Eltern u Gevattern". The third sponsor is "Heinrich Mühle". The
second is "Wilh. Ohlbotters Fr." and the fourth "Friedrich Daus Fr.", where "Fr." is probably
"Frau", so the sponsors would be their wives (uncertain). "Marhencke" is legible without
brackets. The caption says Entry 13; it is No. 74. Typos: "Krüeckeberg", "Thuste" (written
"Thuest"), "parishs".

Update, 27 December, pull request 15: no longer on the page: "Krüeckeberg", "parishs".

### petzen/PET-B-1741c.md

**The sponsor is the mother's sister: "Gevattrin d. Mutter schwest. von Meiß.", not "d Mutter
[hies.] von Meissen".** The translation should be "godmother: the mother's sister from Meißen".
The place is "in N.", which the clerk uses beside "in R."; probably Nordholz and Röcke. The
word is "Vagd" (Vogt). "[recently?]" can go. Typos: "Gevattnen", "daugher".

Update, 27 December, pull request 15: no longer on the page: "daugher".

### petzen/PET-C-1754a.md

The transliteration is right. In the translation, "aus Röcke" is left untranslated;
"Pichtsmeiers Evesen" is a house name, and "[house]" is a fair reading.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1814a-link.md

"Werkmeistern" is written "Werckmeistern". The age is "73. Jahren". Typos: "Leibzuchterin",
"Wermeister", "daugher", "Jnanuary", "surivors", "3 verheÿrathet Töchter" (verheÿrathete),
"26th Abends 8:30 p.m.".

Update, 27 December, pull request 15: no longer on the page: "Leibzuchterin", "Wermeister",
"daugher", "Jnanuary", "surivors", "26th Abends 8:30 p.m.".

### frille/FRI-B-1742a.md

The transliteration is right in content; "Catherina" is written "Catharina". The Record says
entry #450; the transliteration has 45, and the number itself is cut off in the image. The
title has "Ann Maria" for "Anna Maria".

Update, 27 December, pull request 15: small corrections made on this page.

### frille/FRI-B-1798a.md

**The mother is "Catharine", not "Catherine".** An "u." stands between the two sponsors.
Otherwise correct. Typo: "occured".

Update, 27 December, pull request 15: no longer on the page: "occured".

### frille/FRI-B-1694a.md

**Wrong image: the page shows frille-band1-img131.jpg (the 1742 Schäkel baptism). The right
image, frille-band1-img67.jpg, is in the folder.** Read from that image: "15 Dom: Jub: den 29
Apr: hat der Schäfer in pepinghausen, Johan Vaelsing, sein Söhnlein Johan Hinrich taufen
lassen." So the surname is written "Vaelsing" and the child is "Johan Hinrich"; "seines
Söhnlein" should be "sein Söhnlein". Typo: "followed my".

Update, 27 December: the right image is now on the page. The spellings "Vaelsing" and "Johan
Hinrich", "seines" and "followed my" have not been changed.

Update, 27 December, pull request 15: no longer on the page: "followed my".

Update, 27 December, pull request 16: corrected from the image.

### frille/FRI-D-1757a.md

Correct. The link in the Record, "[image 384, entry #48](FRI-D-1757a)", is not in the {ref}
form used on other pages. Typo: "sheperd".

Update, 27 December: the link and the typo are fixed.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1700a.md

**The bracketed words can be resolved: "Schaper [or Scheper] auf dem Höckersau und Anna
Elisabeth Beckers aus Evessen den 23 Sept. copuliert".** "[aus] dem" should be "auf dem". The
surname Beckers is supported by the later baptisms. "Anna" is partly under the paper patch. The
translation lacks the day: "on Sept [1700]" should be "on 23 Sept. [1700]". The note about
Julian dates is not needed for September 1700, after the change. "Schäfter" should be
"Schäfer"; typo: "followed my".

Update, 27 December: the note about Julian dates is removed.

### petzen/PET-B-1701a.md

**The sponsor is "Jaust Beckers" (Jost Becker), the child's grandfather, not "[Faust? B??]";**
the last letters, perhaps "Beckers sen." or "Beckers Fr.", are cut off at the edge and
uncertain. "Das Schepers" is "Des Schepers" (genitive: "the shepherd's little daughter").
"Höckersau" is written "Hökersau" and "getauft" is "getaufet". Typos: "Schäfter", "from of",
"sheperd".

Update, 27 December, pull request 15: no longer on the page: "Schäfter", "from of", "sheperd".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1703a.md

**The bracketed words are right: "Gevatter des Schepers seine Schwester", the shepherd's
sister.** "Das Schepers" is "Des Schepers" in both places. "Schäfter" should be "Schäfer".

### petzen/PET-B-1706a.md

The transliteration is right in content. Spelling on the page: "Höckersauw", "Beckerß",
"Dochter", "laßen". Typo: "sheperd".

Update, 27 December, pull request 15: no longer on the page: "sheperd".

### petzen/PET-B-1709a.md

**"Wohn" should be "Sohn" ("Schwieger Sohn ein Sohn taufen lassen").** The translation section
is empty. Spelling on the page: "Schäffer", "Beckerß", "Nahmenß". Typos: "sheperd", "We known",
"HEnirch".

Update, 27 December, pull request 15: no longer on the page: "sheperd", "We known", "HEnirch".

### petzen/PET-B-1712b.md

No image on the page. "getauf" is probably "getauft"; "Anthon" becomes "Anton" in the
translation.

### petzen/PET-C-1713a.md, petzen/PET-C-1716a.md

Both transliterations are right; the village is written "Eversen", as this clerk always does.
PET-C-1716a gives the image as 103, but the figure file is image 299. Typo: "MAria".

### petzen/PET-B-1716b.md

Correct in content. Typo: "3nd entry" (also in PET-B-1720a). PET-B-1720a has no transliteration
errors.

Update, 27 December, pull request 15: no longer on the page: "3nd entry".

### petzen/PET-B-1720a.md

Correct; "auf" is written "auff". Typo: "3nd".

Update, 27 December, pull request 15: no longer on the page: "3nd".

### petzen/PET-D-1725b.md

"das Schäfers" should be "des Schäfers". The entry begins "den 11 April"; the number 18 is not
visible in the image. Typos: "Valhsing" (title and Record), "Häckersau", "neé", and "The ...
burial ... was bureid".

Update, 27 December, pull request 15: no longer on the page: "Valhsing", "Häckersau", "neé".

### petzen/PET-D-1725c.md

The surname is in the genitive, "Vahlsings", and the place is "auß Eversen". You are right that
the entry stops there without a name or "begraben". Typos: "10 August April 1725", "likley",
"bureid".

Update, 27 December, pull request 15: no longer on the page: "10 August April 1725", "likley",
"bureid".

### petzen/PET-M-1728a.md

"Schäfter" should be "Schäfer". Typos: "shepard", "Henirch".

Update, 27 December, pull request 15: no longer on the page: "shepard", "Henirch".

### petzen/PET-D-1731a.md

**The word is "Vorwerck" (outlying farm), not "Vorwerde", and "auß dem" is "auff dem":**
"gewesener 32 Jähriger Schäfer auff dem Hochgräfl. Vorwerck Höckersau". The note's heading and
its explanation of "Vorwerde" should be changed to match, and the translation is better as "for
32 years shepherd on the count's outlying farm Höckersau". A repeated "Jähriger" is crossed out
on the page. **The Record says 3 Jan. 1730; it is 1731,** and its reference label is
PET-D-1730a.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1731b.md

**The unread place is "Eversen" (Evesen); the first letter is blotted, the rest is clear.** The
sponsor's husband is "Wilhelm Waltemaden" (probably the local name Waltemathe; the ending is
uncertain), not "Waltenraden". "Get." should be "Gev." Typos: "Wilehm", "Translatation".

Update, 27 December, pull request 15: no longer on the page: "Wilehm", "Translatation".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1732a.md

**"aus der Höckersau" is "auff der Höckersau"** (shepherd at, not from). The child is "Johann
Henrich", and the father "Jobst Henrich". The Record says image 144; the file is image 146.
Typos: "Heinch", "Protestent".

Update, 27 December, pull request 15: no longer on the page: "Heinch", "Protestent".

### petzen/PET-C-1746a.md

No image on the page. "Evesem" should probably be "Evesen", as in the title.

Update, 27 December, pull request 15: no longer on the page: "Evesem".

### petzen/PET-B-1747a.md

**Wrong image: the page shows petzen-band1a-img146.jpg, the 1732 baptism, so the 1747
transliteration could not be checked.** I did not find a 1747 Vahlsing image in the folder. The
Record says image 144, which is also from the 1730s. Typos: "Valhsing", "Nordhold",
"Protestent"; the sponsor table has the second sponsor under "From".

Update, 27 December, pull request 15: no longer on the page: "Valhsing", "Nordhold",
"Protestent".

Update, 27 December: finished. The page now shows the right image (image 174, right page), and
the image number and the citation link are corrected.

### wiedensahl/WIED-B-1670a.md

**The sponsor is "Hinrich Van Haren" (von Haren), not "Heinrich [Pa.?] Harm".** The entry reads
"Johan Vahlsing den 6 Februarij, ein Kindt getaufft so Hinrich Arendt genan[t] dessen Gefatter
ist gewes[en] Hinrich Van Haren. p." So "dieser" is "dessen", and the child is "Arendt", not
"Arends". Typo: "followed my".

Update, 27 December, pull request 15: no longer on the page: "followed my".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-M-1812d.md

**The groom's village is "Stemmen", not "Nammen"; the Facts give Evesen for his father, which
is also wrong.** The banns were read at "Petzen u. Obernkirchen", not "Oberkirchen". "Eversen"
is written "Evesen". The death note is "†1846". The caption says entry 3; it is No. 4. The
bride is not called "Jungfer", which fits the remark about her daughter.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: no longer on the page: "Nammen".

### petzen/PET-M-1780a.md

The surname is written "Warckmeister". The bracket "[ein] Jgs" is "e. Jgs." = "ein Junggesell".
The title and Record add "Elisabeth" to the bride's name, but the entry has only "Ilsa Maria".
Typos: "Jungeselle", "Wittve".

Update, 27 December, pull request 15: no longer on the page: "Jungeselle".

### petzen/PET-B-1783c.md

**The entry number is 22, not 24, and the godmother is "Ilsa Margaretha Bruns", not "Ilse
Margarethe Brauns".** The child is "Philippina Eleonora". Typos: "Phlippina" (title, Record and
transliteration), "daugther", a stray "117" at the end of the note; the translation drops
"Heinrich" from the father and "Ilse" from the godmother.

Update, 27 December, pull request 15: no longer on the page: "Phlippina", "daugther", "117".

Update, 27 December, pull request 16: no longer on the page: "Ilse Margarethe Brauns".

### petzen/PET-D-1798a.md

**The Record gives the death as October 17, 1801; the title and the table have 7 October
1798.** "Dumpf": the translation "stupor" is doubtful. In German death records Dumpf (Dampf,
Dämpfigkeit) normally means shortness of breath, asthma; please check Thode. "Leibzüchter" is
abbreviated "Leibz." on the page.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1814a.md

This page has the same text and image as PET-D-1814a-link.md; the same corrections apply. One
of the two could be dropped if it is only a link target.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1648a.md

The transliteration is right; "die" belongs to the Latin "eodem die", and "gefattere." is
"gefattern". Typos: "ans Weiland's", title and Record have empty places ("of unspecified",
"from  is").

Update, 27 December, pull request 15: no longer on the page: "of unspecified", "from  is".

### petzen/PET-D-1650a.md

Correct except the spelling "Altarmann" (church elder); the first name is written "Wölkken".
Title: "of not specified".

Update, 27 December, pull request 15: no longer on the page: "Wölkken", "of not specified".

### petzen/PET-B-1651a.md

Correct; the place is written "im beerenbusche". Title and Record have empty places ("Daughter
of  Baptism", "from  is").

Update, 27 December, pull request 15: no longer on the page: "Daughter of  Baptism", "from
is".

### petzen/PET-D-1674a.md

Correct. The Record section holds no text. Typo: "followed my".

Update, 27 December: the typo "followed my" is gone.

### petzen/PET-M-1675a.md

**The first name is partly lost at the binding; the visible ending could belong to "Johan"
(uncertain). It does not look like "Wolter".** An "u:" (und) follows Weilandt. The month cannot
be read in the image, so the Record's "12 November 1675" should be marked uncertain, as in the
transliteration.

### petzen/PET-D-1676a.md

**The unclear first name ends in "-tert"; with the 1676 baptism beside it, "[Wol]tert Weilandes
Mätigen" is very likely, so the father is Wolter Weiland.** The surname is "Weilandes", not
"Wilandts" (also in the title).

### petzen/PET-B-1676a.md

**The father's name is written "Woltert Weilandes".** The day could be 27 or 29; 27 August 1676
was a Sunday, which favours 27. "von den [Riesen?]" remains uncertain. The Facts table leaves
out "Eleonora". Typo: "of holding" (or holding).

Update, 27 December, pull request 15: no longer on the page: "of holding".

### petzen/PET-D-1678a.md

**The brackets can be resolved: "[Wolt]ert Weilandt ein kleines Mätigen von 6 Wochen den 24 Feb
begraben".** "[alt?]" is "von". It is very likely the Anna Margaretha baptized on 20 January
1678 (PET-B-1678a), five weeks earlier. The surname form "Woltert" matches PET-B-1676a. Title:
"of not specified".

Update, 27 December, pull request 15: no longer on the page: "of not specified".

### petzen/PET-B-1678a.md

The bracketed name is uncertain: it begins with "R" and ends in "-meisters", but seems too
short for "Rödemeisters"; an occupation or another name is possible. "Miersche" seems to have
more letters, perhaps "Meiersche" (the Meier's wife). The place is written "Nordtholtze".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1679a.md

Correct. "Peeten" is "Peetzen"; the letter is a tz (also in the title and Record). Typos:
"followed my", "weeeks".

Update, 27 December: the typo "followed my" is gone.

Update, 27 December, pull request 15: no longer on the page: "weeeks".

### petzen/PET-B-1679b.md

**The unread name before Ahldags looks like "Hans" or a similar short name at the binding
(uncertain); "Ahldags" is clear.** "[Komeister?]" may be "Homeister", an old form of Hofmeister
(steward), which fits an estate like Höckersau; the place at the edge remains uncertain. The
name is written "Cordt Hinrig". Typo: "[Komiester?]at/on".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1680a.md

**"Krüs:er" is "Krüger" (innkeeper), not furrier; the same innkeeper is a sponsor in 1679 and
1684.** **The day may be 25, not 21:** the last digit has the raised flag this clerk writes on
a 5 (compare "25 Martij" in PET-D-1683a); it is overwritten, so uncertain. "[Bradschader?]"
remains uncertain. The last sponsor looks like "Dähne" rather than "Däher" (uncertain). Typos:
"Thee dates", "followed my", "Getaufen".

Update, 27 December: the typos "Thee dates" and "followed my" are gone.

### petzen/PET-D-1683a.md

"Weiland:sche" is "Weilandische"; "Peten" is "Petzen". Otherwise correct. Typo: unclosed
quotation mark in the translation.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1684a.md

**The sponsors can mostly be read: "der Krüger zu Petzen, Hegeman, Hermering [or Hermerding],
Wedeking, der Mejer zu Selliendorff, sindt alle gefatter worden".** They are separate people,
divided by commas. The endings of Hegeman and Hermering, and the place Selliendorff (Sülbeck?
Seggebruch? not identified), are uncertain.

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-M-1687a.md

**The unread words are "zu Eversen": "Anna Catharina Bormans zu Eversen den 7 Maji
copuliret".** So the bride was from Evesen, and Hans Weiland came from Meinsen. This agrees
with her burial in 1712 (PET-D-1712a). Typo: "followed my".

Update, 27 December: the typo "followed my" is gone.

### petzen/PET-D-1688a.md

Correct; the surname is written "Weilandes". The Record section holds no text. Typo: "followed
my".

Update, 27 December: the typo "followed my" is gone.

### petzen/PET-D-1693a.md, petzen/PET-D-1694a.md, petzen/PET-D-1697a.md

The transliterations are right. "Februar" (1693) is "Februarij", and Evesen (1697) is written
"Eversen". The translation is empty in PET-D-1694a. Empty places remain in the 1693 title and
Record ("of  Burial", "from  is").

### petzen/PET-B-1699a.md

No image on the page, so the text was not checked. The Record says "The May 9, 1699, baptism of
entry is found"; the child's name is missing. The image link points to the page itself.
"Weÿlandt" in the Facts, "Weilandt" in the entry. Typos: "Transliteraion", "sand-pit of sand
hallow".

Update, 27 December, pull request 15: no longer on the page: "The May 9, 1699, baptism of entry
is found", "Transliteraion", "sand-pit of sand hallow".

### petzen/PET-B-1702a.md

**The child's first name is "Jaust" (Jost), so Jaust Hinrich; the same clerk writes "Jaust
Beckers" in 1701.** The brackets in the title, Facts, Record and translation can go. Typos:
"[Just?]t", "[J?unst]", "Wielandt", "Bernbusch" in the title.

Update, 27 December, pull request 15: no longer on the page: "[Just?]t", "Wielandt",
"Bernbusch".

### petzen/PET-M-1702a.md

Correct; the place is written "auf dem berrenbusche".

### petzen/PET-B-1705a.md

The transliteration is right. "[Mey]" is not in the image, so say where the month comes from
(an earlier entry on the page?). Your note about the missing sponsor is right.

### petzen/PET-D-1706a.md

Correct in content. The place is written "Everßen", while the title has "Eveßen".

### petzen/PET-B-1708a.md

Correct in content. The surname is "Weylandt". "tauft lassen" is "taufen lassen".

### petzen/PET-M-1708a.md

**"Fuhr Kind" is "Huhr Kindt" (Hurkind, a child born out of wedlock).** This clerk's H looks
like a T or F; compare his "Höckersau". The translation "illegitimate child" is right in sense.
"[sint]" can lose its brackets.

### petzen/PET-B-1710b.md

**"no." is Latin nomine, "by name", which answers the note: "der Apothecker gesell von Minden,
nomine Johan Georg Dahm".** **The second sponsor is "Johann Dehne", not "Deher".** The Record
says image 117 and links to PET-B-1710a.md; the file is image 118. The Record sentence lacks
the child's name ("The baptism of  is on"). Typos: "3nd", "what preciesly what".

Update, 27 December, pull request 15: no longer on the page: "The baptism of  is on", "3nd",
"what preciesly what".

Update, 27 December, pull request 16: no longer on the page: "Deher".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1711a.md

**The sponsor is "Mönckhoff", not "Möchkhoff" (four places).** "Gavaterinnen war" is
"Gevatterinnen waren". Typos: "Berenbsuch", "Berenbush".

Update, 27 December, pull request 15: no longer on the page: "Berenbsuch", "Berenbush".

### petzen/PET-C-1711a.md

Correct; written "Weÿlandts auß Eversen".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1712a.md

Correct; the village is written "Eversen". Typo: "1712. marriage".

### petzen/PET-D-1712a.md

Correct. The Record says image 132; the file is named image 131.

### petzen/PET-B-1714a.md

**The bracketed "[Hans?]" is the verb "hatt": "den 2 Novembr hatt Johann Weÿlandt auß Nammen
ein Sohn tauffen laßen".** The father is therefore simply Johann Weÿlandt; delete "Hans" from
the Facts and the translation. The sponsor is written "Brandt". Typos: "tauft laßen",
"Henirch", "Getaufen".

Update, 27 December, pull request 15: no longer on the page: "Henirch".

### petzen/PET-B-1715a.md

Correct in content; "Gevater Großvater" is "Gev. der Großvater". Typo: "Getaufen".

### petzen/PET-D-1717a.md

**The entry has the number 28 in front of it.** "Pooccks" is "Poocks". In the Record, "Po[w?]k"
should be "Poock". "weisen Ruhr" is "weißen Ruhr". There is a TODO in bold on the published
page.

### petzen/PET-B-1718b.md

**"[mitlere?]" is confirmed: "mitlere Tochter" (middle daughter).** "Harmans" is "Hartmans", as
you have it in the Facts; the translation should be "Hartman". The title has "Catherina", the
entry "Catharina".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1718b.md and PET-B-1718c.md (links)

The label on PET-B-1718b is "PET-B-1718c" and on PET-B-1718c "PET-B-1718d", so the image link
on the second page opens the first. The same happens with PET-B-1789c, whose link opens
PET-B-1789a.

### petzen/PET-D-1718a.md

**The image number is given as 1367; it should be 136.** The place is "Berenbusch", not
"Bernebusch". The note says the day of the 1680 baptism cannot be deciphered, while PET-B-1680a
gives 21 December (I read perhaps 25; see there). Either way it agrees with the age at death.
Typo: "Berenbsuch" (title).

Update, 27 December, pull request 15: no longer on the page: "Bernebusch", "Berenbsuch".

### petzen/PET-B-1718c.md

**"Seel." (the late) is written above the line and is missing: "den 1t Maÿ ist Seel. Hanß
Henrich Weÿlandts auß Berenbusch filig posthumus getaufft".** "wurde" at the end is "worden".
The child is named only "Henrich", so the title and Facts should not call him "Hanß Henrich".
The baptism of the father is given once as 21 and once as 22 December 1680, and his burial as 2
February 1718 without "Julian". Typos: "Determing", "Henirch", "Bernebusch".

Update, 27 December, pull request 15: no longer on the page: "Determing", "Henirch",
"Bernebusch".

### petzen/PET-M-1718a.md

The bride is from "der Cammer" ("auß der Cammer"). Otherwise correct.

### petzen/PET-M-1720a.md

Correct; the village is written "Eversen".

### petzen/PET-B-1723b.md

**The entry number is 8, not 7** (this clerk's 8 looks like "c8"). The surname is "Weÿlandts",
the father "Hinrich". The Record names the child "Henrich"; he is Herman Henrich. Typos:
"Henirch", "Translationn".

Update, 27 December, pull request 15: no longer on the page: "Henirch", "Translationn".

### petzen/PET-M-1723a.md

**"[Perte?]" is longer than that and ends in "-arten": "Marten" or "Harten" is possible.**
Uncertain; the first letter is faint.

### petzen/PET-D-1725a.md

**The words are "von der Sandkuhl"; "der" is missing.** The entry has a number in front,
probably 21. The Record has two dates: "The 25 April 1725  February 1718 burial record". Typo:
"Weÿlanadt".

Update, 27 December, pull request 15: no longer on the page: "The 25 April 1725  February 1718
burial record", "Weÿlanadt".

### petzen/PET-D-1727a.md

Correct. Typos: "ahllow", "Friedirch", "Ulsabeir", and in the Record "is of".

Update, 27 December, pull request 15: no longer on the page: "ahllow".

### petzen/PET-D-1728a.md

**The Record says 24 October; the entry and the transliteration have 14 October.** "Den 14. d.
Octobr." is "Den 14t. Octobr.".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1728b.md

**The place is "Frille": compare the F in "Frau" elsewhere in this hand; a G would look
different.** "copuliret" at the end is missing from the transliteration.

### petzen/PET-B-1729a.md

**The day is the 8th, not the 6th: "den 8t Maÿ".** The Record has 8 May 1729, which was a
Sunday; the transliteration and translation should be changed to match. **The paragraph about
the burial gives its year as 1735 and as 1737, and works out a birth on 4 Feb. 1731; from 4
November 1735, 6 years and 39 weeks lead back to about February 1729.** See PET-D-1735a, where
another daughter fits better.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-M-1730a.md

Correct in content; "Everen" is "Eversen". The last sentence of the note breaks off ("a soldier
in the palace guard at Bückeburg,"). Typos: "Berenbsuch", "Schumaburg".

Update, 27 December, pull request 15: no longer on the page: "Berenbsuch", "Schumaburg".

### petzen/PET-B-1730c.md

**The translation heading says "Transliteration" a second time.** "Bleecke älteste Tochter" is
"Bleecken älteste Tochter" (Bleecke's eldest daughter). The name is spelled "Margarthe
Elisabet" in the Facts and the Record.

Update, 27 December, pull request 15: no longer on the page: "Margarthe Elisabet".

### petzen/PET-B-1731c.md

Correct in content; "Weÿlandt" is "Weÿlandts" and "aus Evesen" is "auß Eversen". Typo:
"Translatation".

Update, 27 December, pull request 15: no longer on the page: "Translatation".

### petzen/PET-M-1731a.md

Correct. Typos: "Henirch" (title, Record, transliteration, translation), "Berenbush".

Update, 27 December, pull request 15: no longer on the page: "Henirch", "Berenbush".

### petzen/PET-B-1732b.md

Correct; the surname is "Weÿlandts".

### petzen/PET-B-1732c.md

The transliteration is right. **The title says Berenbusch; the record says Evesen.**

### petzen/PET-B-1732d.md

**"[Schloss?] Soldat" is confirmed: "Schloß Soldaten zu Bückeburg".** "aus der Höckersau" is
"auff der Höckersau". Typos: "Han Hermann", "Novenber", "daugher".

Update, 27 December, pull request 15: no longer on the page: "Han Hermann", "Novenber",
"daugher".

### petzen/PET-M-1734a.md

**The bride is "Cohmeiers", not "Cohmiers".** The place is written "Behrenbusch". Typo:
"Berenbush".

Update, 27 December, pull request 15: no longer on the page: "Berenbush".

### petzen/PET-D-1735a.md

The transliteration is right as far as the edge of the page allows; the end of the age is cut
off. **This child is probably the Margaretha Elisabeth, daughter of Hans Hermann Weiland and
Ilse Maria Vahlsing, baptized on 7 February 1730 (PET-B-1730c).** Name, father and his being a
soldier all fit; her real age on 4 November 1735 was 5 years and 39 weeks, so the clerk's 6 may
be a slip (or "in her 6th year"). PET-B-1729a should then no longer be linked to this burial.
Typos: "Weilnd", empty caption "Burial of".

Update, 27 December, pull request 15: no longer on the page: "Weilnd".

### petzen/PET-B-1736b.md

The transliteration is right; "Gewatter" is "Gevatter". Note that "Weiland" among the sponsors
and "Mönckhof" are separated by a blot only. **The Record says image 1153; it should be 153.**
**It also says baptisms "for 1737" begin on image 152; from the page date this should be
1736.** Typos: "Octover", "Hrnrich", "sheperd", "Godfater".

Update, 27 December, pull request 15: no longer on the page: "for 1737", "Octover", "Hrnrich",
"sheperd", "Godfater".

### petzen/PET-C-1736a.md, PET-C-1737a.md, PET-C-1740a.md, PET-C-1743a.md, PET-C-1745a.md

No image on these pages. Typos: "residenece" (1736), "Norholz" (1737, 1743). In 1749 and 1707
the place is missing ("from  is").

### petzen/PET-B-1737a.md

**Both brackets can be resolved. "noie" is nomine, "by the name of". The word above the line is
"Seel.": "und Seel. Pichtsmeyers Sohn", the son of the late Pichtsmeyer.** The child is written
"Henrich Wilhelm". Typos: "Henirch", "Pichtsmeyers son".

Update, 27 December, pull request 15: no longer on the page: "Henirch".

### petzen/PET-B-1738a.md

**The last words are right: "und einer über den Berg her", "and one from over the hill".**
"Friderich. Wilhelm gettatter" is "Fridrich Wilhelm gevatter".

Update, 27 December, pull request 15: no longer on the page: "Friderich. Wilhelm gettatter".

### petzen/PET-B-1738b.md

**The note that no Weiland is the father should be withdrawn. The entry reads: "d 27t Maÿ
Weiland von Evesen so Böd[eker] Cohmeyers tochter hat tauffen laßen ein Töchter[lein]".** "So
Cohmeyers tochter hat" means "who has Cohmeyer's daughter (as wife)". This matches the marriage
of Johann Friderich Weiland and Anna Maria Elisabeth Cohmeiers of Evesen on 7 October 1734
(PET-M-1734a). The blotted word before Cohmeyers is probably "Bödeckers" (cooper), which would
also explain the "Bodeckers daselbst Schwiegersohn" of 1741 (PET-B-1741b). The first sponsor is
"Struckmansche" (Mrs. Struckmann), not "[Streckmensch]". "Ahldag Fr." is "Ahldagsche von N.H.
Amtsdieners Fr.". The Facts table is empty. Typos: "not appear to a child", "This records", "a
image editor", "proceed" (precede), "immediatly", "adminitrative".

Update, 27 December, pull request 15: no longer on the page: "not appear to a child", "This
records", "a image editor", "proceed", "immediatly", "adminitrative".

### petzen/PET-B-1740a.md

Correct; "Bormann Fr." is written "Bormannsche", and "noie" is nomine ("by the name of"). The
Record says "in Evesen"; the entry says Nordholz. The Facts table heads the godmother
"Godfathers". The note "as lodgers?" is a guess, not in the record. Typo: "Feburary".

Update, 27 December, pull request 15: no longer on the page: "in Evesen", "Godfathers",
"Feburary".

### petzen/PET-B-1740b.md

**"[nennen?]" is confirmed: "tauffen u. nennen laßen".** The village is written "Eversen". The
Facts give Gerd Henrich Bormann as "Godmother"; he is a godfather.

Update, 27 December, pull request 15: no longer on the page: "Godmother".

### petzen/PET-B-1741b.md

The transliteration is right. **"Bodeckers" may be the trade (cooper) rather than a surname, so
that the father-in-law is the cooper Cohmeyer (see PET-B-1738b); this would make the father
Johann Friderich Weiland.** The last word, after "Behrnbusch", stays unread. Typo: "at least on
other brother".

Update, 27 December, pull request 15: no longer on the page: "at least on other brother".

### petzen/PET-D-1741c.md

Correct. Typos: "Behrnbuschein" (Behrenbusch ein), "Wilehlm"; "beerdig laßen" is "beerdigen
laßen".

Update, 27 December, pull request 15: no longer on the page: "Wilehlm".

### petzen/PET-B-1744b.md

**The uncertain first sponsor is very probably "Rödemeistersche" (Mrs. Rödemeister of Nordholz,
a family named in several other entries).** The word is overwritten. "benahmet" is "benahmset".
Typos: "Wieland", "Baptsim", "Bormanshce".

Update, 27 December, pull request 15: no longer on the page: "Wieland", "Baptsim",
"Bormanshce".

### petzen/PET-M-1745a.md

No image on the page. **This is the same marriage as PET-M-1745b, where the image shows the
bride's name as "Rüsten", not "Rüser"; one of the two pages could go.** The date in the Facts
is "14 Feb1. 745".

Update, 27 December: the page now has its image, and the duplicate PET-M-1745b is deleted. The
date "14 Feb1. 745" is still to be corrected, and the bride's maiden name is still given as
"Rüser".

Update, 27 December, pull request 15: no longer on the page: "14 Feb1. 745".

### petzen/PET-B-1745a.md

**Here too the note about an unmarried Weiland daughter is mistaken. The entry reads: "Weiland,
zu Peetzen, so Rüsten tochter hat und beÿ denen Alten in der Leibzucht sich auffhält, ein
töchterlein tauffen laßen, Sophia Margareta genannt von der Hardtmanschen als der gevatterin in
Evesen".** That is: Weiland of Petzen, who is married to Rüst's daughter and lives with the old
people in the retirement house, had a little daughter baptized. "zu Peetzen" is added above the
line. This fits the marriage of Henrich Weiland and Sophia Elisabeth Rüsten in February 1745
(PET-M-1745b) and the 1747 baptism (PET-B-1747c). The translation is missing, and the Facts
table still has the placeholders a, b, c. Typos: "Sophi Margaret", "aushält".

Update, 27 December: settled. The note is removed, and the translation is added. The word
before "tochter" is hard to read, so the page gives it as "[rusten? probably a surname,
possibly Rust]"; the reading "Rüsten" above was too certain. The typo "Sophi Margaret" in the
Record is still there.

Update, 27 December, pull request 15: no longer on the page: "Sophi Margaret".

### petzen/PET-B-1745b.md

The transliteration is right. **The title and the entry say Evesen, but the Record says
Peetzen, image 170, with a link to PET-B-1745a; the file is image 171.** Typos: "Henirch",
"Locaility".

Update, 27 December, pull request 15: no longer on the page: "Henirch", "Locaility".

### petzen/PET-M-1745b.md

**The bride's maiden name is "Rüsten" (Rust), written above the line, not "[Rösner?]"; and "in
Nammen" is missing: "Sophia Elisabeth Rüsten verwitwete Bünten in Nammen copulirt".** So she
was the widow of Bünte of Nammen. This fits the sponsor Johan Henrich Rust in 1747.

Update, 27 December: this page has been deleted, because PET-M-1745a has the same marriage.

### petzen/PET-D-1745a.md

**The boy is "Friderich Wilhelm", not "Henrich Wilhelm".** The name is struck out at the end of
the line and written again above it. The age is "2 Jahr 16" and probably a W for Wochen, at the
edge. The title and Record need the same change. The day is blotted, so 28 is uncertain. Typos:
"Henirch", "Wilhem".

Update, 27 December, pull request 15: no longer on the page: "Henirch", "Wilhem".

### petzen/PET-M-1746a.md

No image on the page. The same marriage is on PET-M-1746b. The translation has "Sabine", the
entry "Anna Sabine", and leaves out "of Evesen".

Update, 27 December: the page now has its image, "Sabine" is corrected to "Sabina", and the
duplicate PET-M-1746b is deleted. The translation still leaves out "Anna" and "of Evesen".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1746b.md

**The bride is "Anna Sabina Breiers", not "Breiners".**

Update, 27 December: this page has been deleted, because PET-M-1746a has the same marriage.

### petzen/PET-B-1747b.md

Correct. Typo in the title and Facts: "Charolotta".

Update, 27 December, pull request 15: no longer on the page: "Charolotta".

### petzen/PET-B-1747c.md

Correct; the first sponsor is "Friederich Waterman". **The Record still has placeholders: "The
???? baptism of ?? ??  Weiland".** The godfather Rust fits the mother's maiden name
(PET-M-1745b). Typo: "Henirch".

Update, 27 December, pull request 15: no longer on the page: "The ???? baptism of ?? ??
Weiland", "Henirch".

### petzen/PET-D-1747b.md

**"Mstr." is not deleted in the record; the stroke through the letters is the usual
abbreviation mark, as in "Jgfr". Write "Meister Harm Henrich Weiland"** and add "Master" to the
translation.

### petzen/PET-D-1747c.md

**The image ends before this entry, so the transliteration could not be checked.** It is the
same crop as in PET-D-1747b; it needs to extend further down. Typo: "beedigen" (beerdigen).

Update, 27 December, pull request 15: no longer on the page: "beedigen".

### petzen/PET-D-1747d.md

"Weiland" is "Weilands", "Evesen" is "Eversen", "Monats" is "Monath". The stated age, 5 months
2 weeks, does not fit the baptism on 5 April 1747 (7 months); worth a note.

### petzen/PET-B-1748a.md

**"P[?]etzen" is simply "Peetzen".** Typo: "Gavattern"; "Baptism and Confirmed" (Baptisms and
Confirmations).

Update, 27 December, pull request 15: no longer on the page: "Baptism and Confirmed".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-D-1748a.md

**The age is 10 years, not 18: "10 Jahr".** This fits the baptism of Sophia Margareta Weiland
on 27 May 1738 (PET-B-1738b) and confirms that Johann Friederich Weiland was that child's
father. Typos: "daugher", "Joahnn", "Joh,".

Update, 27 December, pull request 15: no longer on the page: "daugher", "Joahnn".

### petzen/PET-M-1749a.md

The transliteration is very good. "keine Folgerungen" is written "keinen Folgerungen" and "bey
dem" is "bey den". Title: "herman".

Update, 27 December, pull request 15: no longer on the page: "herman".

### petzen/PET-B-1749a.md

**"Alday" is "Aldag".** The Record repeats "baptism of Johann Henrich Weiland". The Facts have
the columns out of step: "Daughter" holds "Evesen", and "Falsing" is "Fahlsing".

Update, 27 December, pull request 15: no longer on the page: "Daughter", "Falsing".

### petzen/PET-B-1749b.md

**The image cuts off the line with the sponsors; the fuller image
petzen-band1a-img179-right.jpg is in the folder and confirms "Stahlhut Sen., Sassenberg u
Brand".** So the "TODO: Check Safferberg" can be removed. "Krugers" is "Krügers". **The
translation names the father Johan Henrich; he is Johan Herman.** Typo: "senrior".

Update, 27 December, pull request 15: no longer on the page: "senrior".

### petzen/PET-B-1750b.md

"Philippine" is "Philippina"; "Evesen" is "Eversen". **The caption says 1950.** Typos:
"Baptsim", "Margarte".

Update, 27 December, pull request 15: no longer on the page: "Baptsim", "Margarte".

### petzen/PET-B-1751a.md

**The title names Philippina Margareta; the child is Anna Sophia Maria.** The caption says
1951. The godmother is written "Maria Eliesabeth Brüggemans". Typos: "Baptsim", "Brügemann",
"Feruary".

Update, 27 December, pull request 15: no longer on the page: "Baptsim", "Brügemann", "Feruary".

### petzen/PET-D-1751a.md

Correct; the surname is "Weilands". Typos: "APril", "IlsabeyWeiland".

Update, 27 December, pull request 15: no longer on the page: "APril", "IlsabeyWeiland".

### petzen/PET-D-1751b.md

Correct; the place is written "Bernbusch". The line below, "38 begraben", is the total of
burials for 1751 and not part of the entry. Typo: "Berenbsuch".

Update, 27 December, pull request 15: no longer on the page: "Berenbsuch".

### petzen/PET-D-1752a.md

The age reads "1 J. 8", with the last unit lost at the edge. In the translation, "Wilhelm" is
missing from the father's name. **She is probably the Anna Sophia Maria baptized on 14 February
1751 (PET-B-1751a), who would have been one year and nearly three weeks old;** the figure after
"1 J." may be worth another look on the original scan.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1753a.md

**The Facts give the marriage as 29 April 1755; it is 1753.** The village is written "Eversen",
the bride "Steinmans", the date "Apr."

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1753a.md

**The title and Facts add "Maria", which is not in the record: "Anna Soph. Elies."** "Fahlings"
is "Fahlsings" (Vahlsing's daughter); the Facts have "Fuhlings". **"HalbkofHofs Dorothea
Elies." is more likely a person's surname with first names than "of the half-cottager holding"
(uncertain), and "und des Vaters halb Schwester" is a further sponsor, not a description of
her.** Typos: "unior", "Tocher", "Pichtmeier".

Update, 27 December, pull request 15: no longer on the page: "Fuhlings", "Tocher".

Update, 27 December, pull request 16: no longer on the page: "Maria".

### petzen/PET-M-1753b.md

**The Facts give the marriage as 3 November 1746; it is 7 June 1753.** The bride is "Anna Ilsa
Margaretha Mönchhofs"; the place is "Bernbusch" and "Eversen". The Record sentence is broken
("the marriage of ... was married to"). Typo: "Mönchhhofs".

Update, 27 December, pull request 15: no longer on the page: "Mönchhhofs".

### petzen/PET-B-1753b.md

**The unclear word after Steding is "fil9", that is filius: "Hermen Henrich Steding filius zu
Eversen", Steding the son.** **"Pichtmeier, Mönchhof's son" in the translation should be
"Pichtmeier Mönchhof's son"** (one person, as in your Facts). "getaufft" is "getauft".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1753c.md

This page repeats PET-M-1753b (same marriage, almost the same image). One could be dropped.
"Margarathe" is "Margaretha". Typo: "7tJunii".

### petzen/PET-B-1754a.md

Correct in content; "Weiland" is "Weilands", "Heinrich" is "Henrich".

### petzen/PET-B-1754b.md

**The caption says "1758 Baptism of Jobst Heinrich Weiland"; it should be 1754 and Anna Ilse
Margaret.** The child's name is abbreviated "Margaret." (Margaretha), the surname "Weilands",
the place "Bernbusch".

Update, 27 December, pull request 15: no longer on the page: "1758 Baptism of Jobst Heinrich
Weiland".

### petzen/PET-C-1754b.md

**The word in brackets is "Kohmeiers", not "Hofmeiers".** It is the name of the farm or of the
mother's family (Cohmeyer), so "son of the estate steward" is wrong. He is probably a son of
Johann Friderich Weiland and Anna Maria Elisabeth Cohmeiers (PET-M-1734a).

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1755c.md

"Northoltz" is "Nordholtz". Typo: "Spetember".

Update, 27 December, pull request 15: no longer on the page: "Spetember".

### petzen/PET-B-1756a.md

**The translation calls the father "Henrich Ludowig"; the entry has "Ludowig Weiland".** Typos:
"Wieland" in the transliteration, "Februar", "HenrichLudowig Wilhelm" (no Wilhelm in the
entry).

Update, 27 December, pull request 15: no longer on the page: "Wieland", "HenrichLudowig
Wilhelm".

### petzen/PET-B-1756b.md

Correct. "auus" is the Latin "avus" (grandfather); worth writing "avus" or adding a note.

### petzen/PET-D-1756a.md

Correct; the village is written "Eversen". The burial says 12 hours, the baptism one hour
(after the baptism). Typos: "Studen", "of Evesen of Evesen" in the title.

Update, 27 December, pull request 15: no longer on the page: "Studen", "of Evesen of Evesen".

### petzen/PET-B-1758a.md

**The Facts table has the father and his residence exchanged.** **The first two lines of the
translation are still in German.** The sponsor is "Jobst Hen. Weiland Sander zu Bernb.": this
is Jobst Henrich Weiland on the Sander farm, one person, as in the burial of October 1758
(PET-D-1758a).

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1758a.md

Correct. Record: "image resume at 181". The note about Sanders is right; it can be stated more
firmly, since Weiland "von Sanders Stette zu Bernbusch" is named in 1751 (PET-D-1751b). **The
note about "Sanders" is never closed (three backticks are missing), so the translation is drawn
into it.**

Update, 27 December, pull request 15: no longer on the page: "image resume at 181".

### petzen/PET-B-1760a.md

**A later note in the margin is not mentioned: two marriage signs, "1. ⚭ 90" and "2. ⚭ 96" (the
figures are faint).** They probably give his marriages of 1790 and 1796. The Facts tables are
empty. Typo: "Jobt".

Update, 27 December, pull request 15: no longer on the page: "Jobt".

### petzen/PET-B-1760c.md

"Busche[s?]" is "Buschen". Typos: "Chrsitina", "Tocher".

Update, 27 December, pull request 15: no longer on the page: "Chrsitina", "Tocher".

### petzen/PET-D-1760a.md

"alter 82 Jahr" is "alters 82 Jahr". Otherwise correct.

### petzen/PET-D-1761a.md

No image on the page. The same burial is on PET-D-1761c. The second heading "Transliteration"
should be "Translation". The Record calls 14 October the death; this is a burial register.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1761b.md

Correct in content; written "Friderich", "Junii". The heading "Transliteration" appears twice.
Typos: "theright-hand", "hallow", "Henirch".

Update, 27 December, pull request 15: no longer on the page: "theright-hand", "hallow".

### petzen/PET-D-1761b.md

"Catharine" is "Catharina"; "Bünte Stett" is "Bünten Stett:" (Bünte's place). This is where
Johann Henrich Weiland married the widow Bünte in 1748.

### petzen/PET-D-1761c.md

Correct. If he is the Jobst Heinrich who was "Jaust Hinrich" in PET-B-1702a (27 October 1702),
the age fits (nearly 59).

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1761d.md

Correct; the date is "25t" (not "25th"), and the surname "Weilands". Empty places in the title
and Record ("Weiland of  Burial", "from  is").

Update, 27 December, pull request 15: no longer on the page: "Weiland of  Burial", "from  is".

### petzen/PET-B-1762a.md

**The title says 1760; the record is of 1762.** The village is written "Ephesen" both times, as
in the 1761 marriage. The Facts tables are empty.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1763a.md

**The bride's place is "Meißen" (written with ß), not "Meisen".** The Record section holds no
text.

### petzen/PET-B-1764a.md

No image on the page. **The same baptism, from the same image 208, is on PET-B-1765a; 1764 is
the likelier year. The Record says 2 February; the entry has 26 February.** The note breaks off
after "his family live". The label is "PET-M-1764a" and the citation gives two sets of years
("1641-1784 1785-1827").

Update, 27 December, pull request 15: no longer on the page: "1641-1784 1785-1827".

### petzen/PET-B-1764b.md

**The transliteration has "wurde der Mutters Bruder Mönckhoff oder Jägers"; the entry has "war
der Mutter Bruder Mönckhoff oder Jäger".** "ehelich" is "eheleibl." (as in all this clerk's
entries). **The Record says 22 Aug 1764; the entry is of 22 January.** The superscript is
broken: "22{sup|`t` Jan".

Update, 27 December, pull request 15: no longer on the page: "22{sup|`t` Jan".

### petzen/PET-D-1764a.md

Correct in content; written "Friederichs Weilands". The Record says "image resume at 188"; the
file is image 189. Typo: "Augusut".

Update, 27 December, pull request 15: no longer on the page: "Augusut".

### petzen/PET-D-1764b.md

Correct; "eheliche" is "eheleibl." You are right that the house number was left blank. She is
probably the Anna Maria baptized on 1 September 1754 (PET-B-1754a), who would have been 10.

### petzen/PET-D-1764c.md

**The date is 11 November, not 12.** The page shows two ones of the same shape. The Record and
translation need the same change.

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-B-1765a.md

**The year is probably 1764, not 1765.** The entry is on image 208, the same image as the
baptism of 22 January 1764 (PET-B-1764b), while February 1765 is on image 210 (PET-B-1765b).
The father's marriage and her age at burial in August 1767 also fit 1764 better. Please check
the year at the top of the page. **The Record gives the date as February 2 and the child as
Anna Sophia Maria; the entry has 26 February and Anna Philippina Sophia.** "eheliche" is
"eheleibl.", "Wobking" is "Wobkings", "Pichtsmeiser" is "Pichtsmeier". Typo: "Gavattern".

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1765b.md

Correct in content; "ehelicher" is "eheleibl." **"Altarman" is a church elder or churchwarden,
not an "altar attendant"** (you have "elder" in PET-D-1650a). The Record lacks the child's name
("baptism of Weilands").

Update, 27 December, pull request 15: no longer on the page: "altar attendant", "baptism of
Weilands".

### petzen/PET-B-1765d.md

**The transliteration and translation belong to another record, the baptism of Jobst Heinrich
Krückeberg.** The image reads: "d 24ten Novembr. Johan Ernst Ludewig Weilandt des Ludewig
Weilands Schneiders und Schweinhirten in Röcke eheleibl. Sohn. Gevatter waren Nerge der
Bauermeister in Pezen, und Ernst Meier aus Röcke." In English: "On 24 November, Johann Ernst
Ludewig Weilandt, legitimate son of Ludewig Weiland, tailor and swineherd in Röcke. Godfathers
were Nerge, the village headman in Petzen, and Ernst Meier of Röcke." So the title should say
Röcke, not Berenbusch, and lacks the surname. The Facts table is empty.

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-M-1765a.md

Correct; the spelling is "Schweinhirtens und Einliegers".

### petzen/PET-D-1767a.md

Correct; "ejuso:" is "ejusd:" (ejusdem). The surname is cut off at the edge ("Weilan"). The
Record says image 192; the file is image 194. "April 15 of the same month" says the month
twice.

Update, 27 December, pull request 15: no longer on the page: "April 15 of the same month".

### petzen/PET-D-1767c.md

"ist" is missing: "d 2t Aug: ist Anna Philippina Sophia Weilandts". "eheliche" is "eheleibl."
The stray "Ja" after "3 3/4 Jahr" can be deleted.

### petzen/PET-B-1768a.md

The transliteration is right. In the pastor's sentence, "von meiner Ehefrau" means she gave the
name, as godmother; "by whom" is the right one of your two choices. The Record says "baptism of
Ludewig Weiland"; it is the baptism of his daughter Johanna Sophia. Typo: "Chrisine".

Update, 27 December, pull request 15: no longer on the page: "baptism of Ludewig Weiland",
"Chrisine".

### petzen/PET-C-1768a.md

No image on the page. **The title and Record are about Ilse Margaretha Weilands, but the
transliteration and translation read "Friederich Wilhelm Weiland aus Berenbusch", apparently
copied from another page.** The access date lacks its year.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1768a.md

**The Record says 5 June 1678; it is 1768** (the label is PET-D-1678b as well). The
transliteration is right.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1769a.md

**"der Res:" is "der Rel:", that is relictus, "the widower".** His first wife had been buried
on 19 March 1769 (PET-D-1769a). Add "the widower" to the translation. "Jgf." is "Jfr"
(Jungfer). **The Facts give the bride's residence as Pezen; the entry says Nordholz No. 6.**
The Record section holds no text.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1769a.md

Correct; "Mar." is "Mart". Typo: "Deerbeerg".

### petzen/PET-B-1770a.md

**"ist getauft" does not belong to this entry; it is an insertion above the first line of the
next one ("Eodem die ist getauft des Jobst Heinrich Weilands ...").** The remark in the bracket
is only "3 Monate zu früh". **It probably means three months too early after the wedding of 16
July 1769 (six months before the birth), not a premature baby; please reconsider the Facts and
the translation.** "Anne Marie" is "Anna Maria". The Record has empty places ("The , 1770,
baptism of Weiland").

Update, 27 December, pull request 15: no longer on the page: "The , 1770, baptism of Weiland".

### petzen/PET-B-1770b.md

**"ist getauft" is inserted above the line and is missing here: "Eodem die ist getauft des
Jobst Heinrich Weilands ... Sohn".** "Margarethe" is "Margaretha". **"von der Kammer" is most
likely the village of Cammer, written "der Cammer" in your 1718 marriage too (PET-M-1718a), not
the fiscal chamber.** That note is set in a plain block and has a typo ("9of"). Typo:
"Berenbsuch".

Update, 27 December, pull request 15: no longer on the page: "9of", "Berenbsuch".

### petzen/PET-B-1770d.md

The transliteration is right. "after Wöbking's daughter" in the translation should be "by" (the
sponsors gave the name). Typos: "Christia", "lodge at", "a Wöbkings place".

Update, 27 December, pull request 15: no longer on the page: "Christia", "lodge at", "a
Wöbkings place".

### petzen/PET-B-1770e.md

**The third sponsor's husband is "des Bauermeisters Altmeiers" (village headman), not
"Baumeisters" (master builder).** Change the translation and the Facts. "ol:" (olim, or perhaps
al:, alias) is rendered "formerly"; for farm names "also called" fits better. The Record says
image 230; the file is image 232. Typo: "Mararetha" (title and Record).

Update, 27 December, pull request 15: no longer on the page: "Mararetha".

Update, 27 December, pull request 16: no longer on the page: "Baumeisters".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-M-1770b.md

The transliteration is right in content; "geshwächeten" is "geschwächeten". Typos: "Notdholz",
"Berenbush".

Update, 27 December, pull request 15: no longer on the page: "geshwächeten", "Notdholz",
"Berenbush".

### petzen/PET-D-1770b.md

**Wrong image: the page shows petzen-band1b-img201-weiland1.png (the burial of Hermann
Heinrich, PET-D-1770a). The right image, petzen-band1b-img202-weiland1.png, is in the folder.**
Checked against it, the transliteration is right, except "ehelicher" for "eheleibl."

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-D-1770c.md

Correct. **"Schürckgen" is translated here as "febrile illness", but as "convulsions" in
PET-D-1767c; choose one.** Convulsions (of small children) seems the better one, but I have no
dictionary proof. The age of 24 weeks does not quite match the birth on 21 January 1770 (22
weeks).

### petzen/PET-B-1771a.md

Correct in content; "Taufe" is "Tauffe". Typos: "Wilands", "Wiland" in the translation, a
missing space in "[Heeßen]Ehefrau".

Update, 27 December, pull request 15: no longer on the page: "Wilands", "Wiland",
"[Heeßen]Ehefrau".

### petzen/PET-D-1771b.md, petzen/PET-D-1771c.md

Both transliterations are right ("eheliche" in 1771c is "eheleibl."). "Brustkranckheit" is
"chest disease"; "pneumonia" is an interpretation.

### petzen/PET-B-1772a.md

Correct. Typos: "Tocther", "and and".

Update, 27 December, pull request 15: no longer on the page: "Tocther", "and and".

### petzen/PET-B-1772b.md

Correct. **The sponsor sentence is missing from the translation ("The godfather was Albrecht
Stahlhut of Röcke").** The Record says image 235; the file is image 237. Typo: "and and".

Update, 27 December, pull request 15: no longer on the page: "and and".

### petzen/PET-D-1772a.md

**"Auszufrung" is "Auszehrung" (consumption).** "aus Evesen No. 20" is "aus Evesen sub No. 20".

### petzen/PET-B-1773b.md

**The father is "Friederich Wilhelm Weiland", not "Wilhelm Weilandt".** "Kuhlmann" is
"Kuhlemann". The mother is indeed written "Anna Catharina" here, while all other entries have
Anna Maria; probably the clerk's slip and worth a note. The Record has empty places ("baptism
record of for appears").

Update, 27 December, pull request 15: no longer on the page: "baptism record of for appears".

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-D-1773c.md

**"dieselbst" is "hieselbst": buried here, not "there".** "Mar:" is "Mart:" and the surname
"Weilands". Title and Record: "of not given", "image resume 208"; the entry gives Evesen.

Update, 27 December, pull request 15: no longer on the page: "of not given", "image resume
208".

### petzen/PET-D-1773d.md

Correct. He fits the Johann Friderich Weiland of Evesen who was widowed in 1764 (PET-D-1764a).

### petzen/PET-D-1773e.md

Correct in content; "ehelicher" is "eheleibl." This is probably the child baptized as Heinrich
Tönnies Friderich Wilhelm on 19 September 1773 (eight weeks earlier); the first name differs.
"Schürckgen": see PET-D-1770c. Typo: "Friderih"; empty place in the title.

Update, 27 December, pull request 15: no longer on the page: "Friderih".

### petzen/PET-M-1774a.md

**"Ise" is not a name but "Jfr" (Jungfer): "mit Jfr Anna Philippina Margaretha Rusts".** So the
bride is Anna Philippina Margaretha Rust; change the Record and translation. **The title says
Evesen; the entry says Nordholtz.**

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: no longer on the page: "Ise".

### petzen/PET-B-1774a.md

Correct. "Record of Christina Eleonora Weiland for appears" has a stray "for".

Update, 27 December, pull request 15: no longer on the page: "for".

### petzen/PET-C-1774a.md

No image on the page. "Jost" in the title, "Jobst" in the entry; "Berembusch" should be
checked.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1775d.md

Correct in content; "Unzuchte" is "Unzucht", "Ilse" is "Ilsa".

### petzen/PET-D-1775a.md

"Weilandts" is "Weilandt". "Engbrüstigkeit" is shortness of breath or asthma (you have
"shortness of breath" in PET-D-1814a); "emphysema" is too specific.

### petzen/PET-D-1775b.md

**The burial year needs checking: the parents married on 24 April 1774 and the entry is on
image 216, after the burial of February 1775 on image 214, so January 1776 is more likely than
January 1775.** The Record says 2 January; the entry says 16 January. The page abbreviates more
than your text shows ("Soph. Phil: Eleon:", "Wilh:", "11t W."). "eheliche" is "eheleibl."

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-M-1776a.md

**The bride's surname is "Aßwehs" (or "Asswehs"), as in the baptisms of 1776 and 1778, not
"Astwehs".** The Record gives Peezen "no. 6"; the entry has no number.

Update, 27 December, pull request 16: no longer on the page: "Astwehs".

### petzen/PET-B-1776a.md

**The entry number is 37, not 27.** **The Record says 1777; it is 1776.** "Kuhlmann" is
"Kuhlemann"; "Alfmeier" (PET-B-1770e has "Altmeier") should be spelled one way: the third
letter looks like f or t in both. **"zu früh" probably means too soon after the wedding: they
married on 5 May 1776 and the child was baptized on 10 November, six months later.**
"Amtsdiener" is a bailiff or court usher, rather than a "district officer".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1777a.md

"getauft" is "getaufft". The bracket "[W/M]eiland" in the Facts can be "Weiland". Typo:
"Frideridch".

Update, 27 December, pull request 15: no longer on the page: "[W/M]eiland", "Frideridch".

### petzen/PET-B-1777b.md

**The entry number is 39, not 29.** **The father is only "Johann Heinrich Weiland" here;
"Wilhelm" belongs to the child.** The sponsor is "Sieckmeier". "Rust" is "Rusts". Typo:
"erzeuter".

Update, 27 December, pull request 15: no longer on the page: "erzeuter".

### petzen/PET-B-1778a.md

**"Penzen" is "Peezen" (Petzen), so the note "likely meaning Petzen" can go.** The mother is
"Christina Ilsabei geb. Stedingen", not "Stediegen"; the translation has "Stediege". "Söhnlein"
is written over another word, perhaps "Töchterlein". Typos: "todtgeborhren", "Isabein".

Update, 27 December, pull request 15: no longer on the page: "Stediegen", "Stediege",
"todtgeborhren".

### petzen/PET-B-1778c.md

**The mother's name is "Aßwehs", not "Astwehs".** The rest is right. Typo: "Elonora".

Update, 27 December, pull request 15: no longer on the page: "Elonora".

Update, 27 December, pull request 16: no longer on the page: "Astwehs".

### petzen/PET-D-1778a.md

**The day is 27 July, not 17.** The Record and the baptism entry have 27; the transliteration
and translation have 17.

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-D-1778b.md

Correct; "eheliche" is "eheleibl." There is a stray full stop in "illness. and was".
"Schürckgen": see PET-D-1770c.

Update, 27 December, pull request 15: no longer on the page: "illness. and was".

### petzen/PET-B-1779a.md

Correct in content; "Catharine" is "Catharina". Typos: "getrafut", "Gevaterin", "31th",
"Baptims"; the translation leaves out the godmother's second name, Margaretha.

Update, 27 December, pull request 15: no longer on the page: "getrafut", "31th", "Baptims".

### petzen/PET-M-1779a.md

Correct. The Record has "Catharine", the entry "Catharina". Your translation of "geschwächt"
differs from that in PET-M-1770b ("impregnated"); the birth of their son in April 1775
(PET-B-1775d) shows she had in fact had a child by him.

### petzen/PET-D-1779b.md

Correct; "ehelicher" is "eheleibl."

### petzen/PET-D-1779c.md

Correct. The entry number may be 21 cut off at the edge rather than 2 (the next month has 7 in
another section, so please check on the full page). She is the child baptized on 24 February
1768 (PET-B-1768a). Title and Record: "of no residence given".

Update, 27 December, pull request 15: no longer on the page: "of no residence given".

### petzen/PET-D-1779d.md

Correct. If she is Sophia Elisabeth née Aßweh (PET-M-1776a), a link would help.

### petzen/PET-D-1779e.md

Correct; "eheliche" is "eheleibl." "Schürckgen": see PET-D-1770c.

### petzen/PET-C-1779a.md

No image on the page. The title has "Johann Heinrich Ludowig", the entry only "Heinrich
Ludowig".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1780a.md

"Cathrina" is "Catharina"; "Stätte" is "Stäte".

### petzen/PET-B-1781a.md

Correct; the title and Facts have "Ernestine", the entry "Ernestina". "geb." is missing before
the mother's surname in the translation. Typo: "Philippinea".

Update, 27 December, pull request 15: no longer on the page: "Philippinea".

### petzen/PET-B-1781b.md

"Christina" is written "Christinen". Otherwise correct.

### petzen/PET-M-1781a.md

"Ludawig" is "Ludowig"; the o is overwritten, and the same man is "Ludowig" in PET-B-1782b. The
bride is "Stedingen" in the translation and "Steding" in the Facts. The baptism of their son on
24 March 1782 shows she was pregnant at the wedding.

### petzen/PET-B-1782b.md

**The marginal date is "cop. 22.4.04", that is 22 April 1804 (a Sunday); the translation says
April 22, 1807.** "gest." is a safe reading. An "NB." stands above the marginal dates. Typos:
"MArch", "Gavatter".

Update, 27 December, pull request 15: no longer on the page: "MArch".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1783a.md

"aus" is missing before "Peezen No. 5"; "Christina" is "Christinen". Typos: "getafut",
"begotton". (Three other pages link to this one by mistake for Philippina Eleonora Werkmeister,
whose page is PET-B-1783c.)

Update, 27 December, pull request 15: no longer on the page: "getafut", "begotton".

### petzen/PET-B-1783b.md

**The second sponsor is from "Neesen" (a village near Minden), not from Peezen as the Facts
table says; the "[?]eesen" can be filled in with fair confidence.** "ol: Edlern" is "al:
Edlern". Word order: "erzeugter Sohn getaufft. Die Gevattern waren" ("Der Gevattern" is a
slip). Typos: "Catharain", "begotton", "SChultze", "Elisbeth".

Update, 27 December, pull request 15: no longer on the page: "Catharain", "begotton",
"SChultze", "Elisbeth".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1783d.md

Correct. "aus Evesen No. 20" belongs in the Record after "Weiland of". Typos: "Augst",
"Heinirch".

Update, 27 December, pull request 15: no longer on the page: "Augst", "Heinirch".

### petzen/PET-B-1784a.md

Correct; "Tönnis" is "Tönnies". The Record still has blanks for date, name and place. Typo:
"apprenctice".

Update, 27 December, pull request 15: no longer on the page: "apprenctice".

### petzen/PET-M-1784a.md

The bride is "Ilsabe" (or "Ilsabei") in the entry but "Else" in the Facts. "Meisen" is
"Meißen". The entry number at the margin may be 7 rather than 2 (uncertain). The house number
at the edge may be 38 rather than 30 (uncertain). **The link "1745 marriage" goes to
PET-B-1783a, a baptism; it should go to a 1745 marriage page (PET-M-1745a?).** Translation:
"Weiland Bünte" for the father should show that Weiland is struck out. Typo: "Wilhelmn". The
better link for the Bünte name is the marriage of Johann Henrich Weiland to the widow Bünte in
1748 (PET-M-1748a), as your 1748 family page already says.

Update, 27 December, pull request 15: no longer on the page: "Wilhelmn".

### petzen/PET-B-1784b.md

Correct. Typo: "bpatism".

Update, 27 December, pull request 15: no longer on the page: "bpatism".

### petzen/PET-D-1784a.md

The place is written "Nordtholtz"; the title and Record have "Notdholtz". Translation: the
entry number 5 is missing.

Update, 27 December, pull request 15: no longer on the page: "Notdholtz".

### petzen/PET-D-1784b.md

Correct. This is the child baptized on 12 April 1784 (PET-B-1784a). Title and Record: "of not
specified". "Schürckgen": see PET-D-1770c.

Update, 27 December, pull request 15: no longer on the page: "of not specified".

### petzen/PET-M-1785a.md

Correct; "Weiland" is "Weilandt" and "Wittve" is "wittwe". The month is not in the crop, so the
page should give it. The widow's name is spelled the same way here as in PET-B-1785a, where you
read "Scheifer"; one reading should be used for both. "Scheisen" or "Scheißen" fits better than
"Scheifer" (uncertain). The note on the line over the n should say "Watermans".

### petzen/PET-B-1785a.md

**"zu früh" is written under the entry and is missing from the page. It fits: the parents were
married earlier in 1785 (PET-M-1785a) and the child was baptized on 10 July.** "Scheifer" ends
in -en; see PET-M-1785a. "aus" is missing before "Meinsen gebürtig". Typos: "Philippiine",
"Philippine Louis", "Wilehlm", "Phlippine", "Tochteer". Note: Friederich Wilhelm is a
"Canonier" in the marriage record.

Update, 27 December, pull request 15: no longer on the page: "Philippiine", "Wilehlm",
"Phlippine", "Tochteer".

### petzen/PET-B-1785b.md

"Todt" here is the adjective "tot" (dead), not "Tod" (death); the bracketed note should say
"older spelling of tot". "Barnemanns" is "Bornemanns"; "Catherine" is "Catharina". Typos:
"23th", "Katheine"; the title has the surname in the wrong place.

Update, 27 December, pull request 15: no longer on the page: "23th", "Katheine".

### petzen/PET-B-1789a.md

**The Record gives 20 September 1789; the entry has 20 February.** "ihr gebohrner Sohn" is "ihm
gebohrner Sohn" (born to him). "namens" is "nemlich". The sponsor reads "Alffmeyer" rather than
"Altmeyer". "[sub?]" is correct: "auf den Hofe sub No. 2". In the Facts table the father and
the occupation are in each other's columns, and the sponsor listed is the twin sister's; this
child's sponsor was Alffmeyer. The twin link goes to PET-B-1789c but should go to PET-B-1789b.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

Update, 28 December: the sponsor is now "Al[l?]fmeyer" in the transliteration and "Alfmeyer" elsewhere, which replaces the reading "Alffmeyer" above.

### petzen/PET-B-1789b.md

**The last words are "zu früh", not "zu fünf"; the translation "in a household of five [or: at
No. 5]" should be removed.** The clerk used the same note under PET-B-1785a. "des Schusters"
reads "des sel. Schüßlers", the late Schüßler (a bowl maker), rather than "Schusters" (sel. is
fairly likely, not certain). "Meyer" in the translation is not in the entry. The date is only a
dash, meaning the same day. The father and the occupation are in each other's columns. The
Record link has the anchor "PET-B-1789c"; please check it.

Update, 27 December, pull request 15: small corrections made on this page.

Update, 27 December, pull request 16: no longer on the page: "zu fünf", "in a household of five
[or: at No. 5]".

### petzen/PET-B-1789c.md

**The clerk first wrote "Johann Heinrich", struck it out and wrote "Christina Maria" above it;
the page does not mention this.** Otherwise correct; "Catherine" is "Catharina". The Record
link points to the label PET-B-1789a; please check it. Typo: "24zen", "Gavatterin"; the
translation keeps "d 24th May" and "born Bornemans".

Update, 27 December, pull request 15: no longer on the page: "24zen".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1790b.md

**The place is "Peezen", not "Penzen", both times; the note about "Penzen" and the "[sic]" can
go.** The names are "Eleonora Lowisa", "Philippina" and "Möllern". The first digit of the date
is blotted: it may be a deleted digit (5 May) or 15 or 25 May (uncertain; the neighbouring
entries should settle it). "ware" is "war". The translation has "Johann" for "Johanna" and
"aus" for "of". The page has no Record section.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1790b.md

The bride's surname reads "Mostin" (long s and t), not "Mohtin". "Berenbush" is "Berenbusch".
The first note, about "+1849" and Tegtmeyern, does not belong to this entry. The sentence "are
recorded are on pages 4 and 5" has a word too many.

Update, 27 December: the note about "+1849" and Tegtmeyern is removed.

Update, 27 December, pull request 15: no longer on the page: "Berenbush".

### petzen/PET-M-1790d.md

**The place is written "Meißen" with a clear ß, not "Meisen". That speaks for Meißen near
Minden: in PET-B-1785a the same clerk writes "Meinsen" with an n.** The note that calls Meinsen
"more likely" should be reconsidered. "[H?]arren" is a safe "Harren". "copuliert" is
"copulirt". Typo: "Margarthea".

Update, 27 December, pull request 15: no longer on the page: "Margarthea".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1790a.md

Correct; "Sophie Maria" is "Sophia Maria" and "Mönchhoffs" looks like "Monckhoffs". "al." is a
safe reading, so the last point of the note can go. "Pichtmeier" and "Pichtsmeiersche": the
entry has an s.

### petzen/PET-C-1790a.md

Correct. The image description mentions Christina Krückebergen of Berenbusch in 1789, which
belongs to another page. The link "ANNO 1790 entry 8" points to the page itself.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1790e.md

**The page heading in the image is "Getrauete 1791", so the marriage took place on 20 November
1791, not 1790; title, file name and text need the new year.** It is on page 7, not page 6.
"[bisheriger?]" is correct. "copuliert" is "copulirt", "Eod em" one word, "Eisbergen" is
"Eißbergen", "Weiland" is "Weilandts". Translation: the groom is "Tellermann", not "Teller";
"window" for "widow".

Update, 27 December: "Tellermann" and "widow" are fixed in the translation. The year and the
other points are still open.

Update, 27 December, pull request 16: no longer on the page: "copuliert", "Eod em".

### petzen/PET-M-1802a.md

**The bride's place in the entry is "Evesen", No. 21; the transliteration has "Meinsen".** The
"[?]" after Petzen is "Einlieger" (lodger). "in Meissen" is "aus Meißen". The text calls the
bride "Sophie Margaretha"; the entry has "Anne Marg:". "Petzen" is written "Pezen". Worth
checking: the bride of Johann Heinrich Weiland of Evesen No. 21 in 1790 (PET-M-1790d) was also
an Anna Margaretha from Meißen, there called Harren; she may be this widow (a guess). Typo:
"Abrecht".

Update, 27 December, pull request 15: no longer on the page: "Sophie Margaretha", "Abrecht".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-M-1804a.md

**The date over entry 3 is "am 22ten April"; the tables have 11 November, which belongs to
entry 6. The Record is right.** "Louise" is "Luise"; "Röcke" is "Röke"; "Petzen" is "Pezen".
The heading reads "Name des Bräutigams", "Name der Braut". His baptism page (PET-B-1782b)
carries the same marriage date in the margin. Typo: "Wilhem".

Update, 27 December, pull request 15: no longer on the page: "Wilhem".

Update, 27 December, pull request 16: no longer on the page: "Louise".

### petzen/PET-M-1804b.md

Correct. The heading reads "Name des Bräutigams", "Name der Braut".

### petzen/PET-B-1805a.md

**The Record calls the child "Philippine Sophie"; the entry has "Philippine Caroline".** The
translation turns the names round ("Caroline Philippine"). "aus Nro." is "auf Nro." "Wülpe" is
"Wülpke". Typos: "Kuhlmannm", "Tocher", "Confesion"; the heading "Sex Birth Order" is unclear.

Update, 27 December, pull request 15: no longer on the page: "Philippine Sophie", "Caroline
Philippine", "Kuhlmannm", "Tocher", "Confesion".

### petzen/PET-D-1806a.md

**"Ein Wittver" is "Eine Wittwe".** "aus Nro. 21" is "auf Nro. 21". "Engbrütigkeit" is
"Engbrüstigkeit", tightness of the chest or asthma; "emphysema" is too specific. "Nacht" is
"Nachts". Typos: "begraden", "8 1/2 Jahr" left in the translation, "lodger und".

Update, 27 December, pull request 15: no longer on the page: "begraden", "lodger und".

### petzen/PET-D-1806b.md

"Mittags" is missing before "12 Uhr", so she died at noon. "aus Nro. 28" is "auf Nro. 28";
"Weiland" is "Weilands". Translation: "1 widow" should be "1 widower". Typos: "Einliegars",
"begraden", "21th".

Update, 27 December, pull request 15: no longer on the page: "Einliegars", "begraden", "21th".

### petzen/PET-D-1807a.md

Correct. Typo: "Philipiine".

Update, 27 December, pull request 15: no longer on the page: "Philipiine".

### petzen/PET-M-1808a.md

**The "[unclear phrases]" read "später verehel: Wilkening No: 27 in Röcke": the daughter
Philippine later married Wilkening. That is her marriage of 31 May 1812 on PET-M-1812c, which
deserves a link; the Facts line that she "might be living at no. 27" should change.** The house
number looks like 27 here and 21 there; one of them needs a second look. The clerk first wrote
another bride's details (Anna Marie Bahe, 29 years old, daughter of Carl Wilhelm Bahe) by
mistake, struck them out and wrote the right ones above; the page does not say so. In the
corrected text the bride is the "dritte" (third) legitimate daughter, and the mother is
"Charlotte gebornen Meiers". "ein Witwe" is "ein Witwer"; "aus No. 28" and "aus Nr. 21" are
"auf"; "der Beichenden" is "der Beichtenden". A first illegitimate child of the same couple is
on PET-B-1784a. Typos: "Phlippine", "21th", "chruch", "The groom father".

Update, 27 December, pull request 15: no longer on the page: "Phlippine", "chruch".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1808a.md

**The German transliteration has the English words "landlady[wife] from n. 4"; the entry reads
"Hausfrau auf n. 4".** "[D]öpking" is a safe "Döpkings". "Catharine" is "Cathrine". "des 2ten
Kind u. 2ten Tocher" is "das 2te Kind u. 2te Tochter". The mother's surname differs from record
to record: Drinkuth in 1804, 1811 and 1815, Hahn in 1805, Döpking in 1808; a note would help
the reader. Typos: "Hasufrau", "Geburtsrt", "daugher", "29th" in the German.

Update, 27 December, pull request 15: no longer on the page: "landlady[wife] from n. 4",
"Hasufrau", "Geburtsrt", "daugher".

### petzen/PET-B-1809a.md

**The sponsor is "Sophie Lenore Hoffs", not "Leonore Hohts".** The child is "Wilhelmine Lenore"
in the entry, "Leonore" in title and Record. "des 3te Kind" is "das 3te Kind"; "Colonus aus n.
31" is "auf n. 31". "Schmöë" may be "Schmöe" (uncertain). The heading "Pages 201 and 211"
should be 210 and 211. Typo: "Caroliine".

Update, 27 December, pull request 15: no longer on the page: "Pages 201 and 211", "Caroliine".

Update, 27 December, pull request 16: corrected from the image.

### petzen/PET-B-1811a.md

"des 3ten Kind u. 3ten Tochter" is "das 3te Kind u. 3te Tochter"; "Anne Catherine" is "Anne
Cathrine"; "Kirches" is "Kirche". Two more sponsors, Wilhelmine Monckhoffs n. 5 and Caroline
Wobkings n. 2, are struck out; the page does not mention them. On the right-hand page the clerk
wrote the parents in the heading row by mistake and struck them out, so the headings for
father, mother and residence are your additions.

### petzen/PET-M-1811a.md

**The marriage was on 17 March 1811, not 10 March: "u. kopulirt d. 17t März in der Kirche zu
Petzen" (17 March 1811 was a Sunday, two weeks after the last banns).** Correct this in the
Facts, Record, both tables. The words "in der Kirche zu Petzen" are missing. "Konfitenten" is
"Confitenten", people who had come to confession. The bride may be the child baptized on 10
July 1785 (PET-B-1785a): name and age fit. "The bride might have been pregnant": "geschwächt"
says only that they had had relations; the note of the entry is not about a pregnancy. Typos:
"procalmiert", "Bräütigams", "Phillipine", "commuincants", "son the late".

Update, 27 December, pull request 15: no longer on the page: "procalmiert", "Bräütigams",
"Phillipine", "commuincants", "son the late".

Update, 27 December, pull request 16: no longer on the page: "Konfitenten".

### petzen/PET-B-1812b.md

**The small note by Carl Friedrich Gottlieb Krückeberg reads "get. 18.4.79", baptized 18 April
1779, not a death on "March 18, 1879"; the {important} box should be rewritten.** Two further
small notes are missing: "get. 4.5.83" by the mother and "∞ 13.3.03" between them (married 13
March 1803). They agree with your pages on this couple. "n. 3 [or: 31]" is a safe 31. "getaugt"
is "getauft", "das 3ten Kind" is "das 3te Kind". The heading on page 245 is "vom Jahr 1812".
Translation: "15th Decbr. 5 at 2 the morning" has a stray 5. Typos: "Charolitte", "getstorben".

Update, 27 December, pull request 15: no longer on the page: "March 18, 1879", "getaugt",
"Charolitte", "getstorben".

### petzen/PET-M-1812c.md

**The entry number is 6, not 1. The banns were read on 3, 10 and 18 May, not March.**
"Jungfrau" is not in the entry; the bride is given with no title, which fits the last column.
"geschwächt" is a safe reading, so "[uncertain]" can go: the bride had had relations with the
groom before. "der Beichentende" is "der Beichtenden". "Schneider from n. 21" is "Schneider auf
n. 21"; the number may be 27 (see PET-M-1808a). The father's name is missing from the groom's
cell in the translation. Typos: "procalmiert", "Brat", "Bräutigum", "Einliengers", "zears",
"31rd", "prescence", "bride war", "Jarhe".

Update, 27 December, pull request 15: no longer on the page: "Schneider from n. 21",
"procalmiert", "Brat", "Bräutigum", "Einliengers", "zears", "31rd", "prescence", "bride war",
"Jarhe".

Update, 27 December, pull request 16: no longer on the page: "Jungfrau", "[uncertain]", "der
Beichentende".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1815a.md

**The Record says "Heinrich Wilhelm Weiland" and "entry 17"; the entry has "Friedrich Wilhelm"
and number 1.** "des 5ten Kind 4ten Tochter" is "das 5te Kind u. 4te Tochter". "Cathrine" in
the entry, "Catharine" elsewhere. Typos: "Geburtsrt", "daugher".

Update, 27 December, pull request 15: no longer on the page: "Heinrich Wilhelm Weiland",
"Geburtsrt", "daugher".

### petzen/PET-D-1815a.md

**The cause of death "Schürchen" and the age "1 Jahr u. 6 Monate" belong to entry 2, Christine
Philippine Röseners (surname uncertain), on the next line. Entry 1, the stillborn girl, has
only dashes in these columns.** Take both out of the transliteration and the translation.
Typos: "Ursaches Todes" ("Ursach des Todes"), "Vestorbene", "Jannuary", "Wilhlem", "daugher".

Update, 27 December, pull request 15: no longer on the page: "Vestorbene", "Jannuary",
"Wilhlem", "daugher".

Update, 27 December, pull request 16: no longer on the page: "Schürchen", "1 Jahr u. 6 Monate".

### petzen/PET-B-1815b.md

"Catharine" is "Cathrine"; "Luth. Conf." is missing after "Wülpke"; "des 6ten Kind u. 2ten
Sohn" is "das 6te Kind u. 2te Sohn". Worth a note: the heading "unehelich" (illegitimate)
stands above entry 36 on the same page, but entry 36 and this entry 37 both give parents living
together and an older line of children, so they look like late additions under that heading,
not illegitimate births (my reading; uncertain). This bears on Steve's question in
next-todo/weiland-cluster-research.md. The note says "Image 82"; please check the link target.
Typo: "Wilehlm", "Geburtsrt".

Update, 27 December, pull request 15: no longer on the page: "Wilehlm", "Geburtsrt".

### petzen/PET-B-1819a.md

No image on the page. "pages 288-2897" should be 288-289. "des 7ten Kind u. 3ten Sohn" is
presumably "das 7te Kind u. 3te Sohn", as on the other pages of these years. The death note of
8 March 1849 is missing from the translation. Typos: "Kichenbuch", "Geburtsrt".

Update, 27 December, pull request 15: no longer on the page: "pages 288-2897", "Kichenbuch",
"Geburtsrt".

### petzen/weiland-family-groups/1687-hans-evesen.md

The first wife's place in the 1687 entry is Evesen (see PET-M-1687a). This supports the link
between the Meinsen groom and the Evesen family.

### petzen/weiland-family-groups/1730-hans-hermann.md

Correct as it stands: it takes the 1735 burial for Margaretha Elisabeth, which PET-B-1729a
should follow.

### petzen/weiland-family-groups/1731-jobst-henrich.md

The boy buried in 1745 is "Friderich Wilhelm", not a second "Henrich Wilhelm" (PET-D-1745a).

### petzen/weiland-family-groups/1734-johann-friderich.md

**The images settle two of the open points. The 1748 burial gives the age as 10, not 18, which
fits the 1738 baptism. The 1738 entry says that Weiland had Cohmeyer's daughter as his wife.**
The 1754 confirmation reads "Kohmeiers", not "Hofmeier's", so Friederich Wilhelm fits here too.
"Bodecker" in 1741 may be the trade of cooper. The mother is "Cohmeiers", not "Cohmiers".

### petzen/weiland-family-groups/1745-henrich.md

**The bride is "Rüsten" (Rust).** The baptism of Sophia Margareta on 4 April 1745
(PET-B-1745a), listed among the unplaced records in index.md, names a Weiland of Petzen married
to Rüst's daughter, and so probably belongs to this couple.

Update, 27 December: the page still has the note "Two pages record this one marriage; the
second reads the bride's maiden name as '[Rösner?]'." The second page is deleted, so the note
can go.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/weiland-family-groups/1761-friedrich-wilhelm-no20.md

**The widow remarried on 20 November 1791, not 1790 (PET-M-1790e). Her husband therefore died
between January 1790 and November 1791.**

Update, 27 December, pull request 16: corrected from the image.

### petzen/weiland-family-groups/1776-johann-heinrich-no21.md and 1802-albrecht.md

**The 1790 bride is from "Meißen", not Meinsen, and the 1802 widow, née Vogt, is "aus Meißen"
and lived at Evesen No. 21. The place and the house now agree, which strengthens your idea that
they are one woman.** Both surnames, Harren and Vogt, are clear in the images, so neither is a
misreading; one may be a farm name (a guess). The note that the 1790 Facts give No. 24 is out
of date.

### petzen/weiland-family-groups/1781-heinrich-ludowig-jr.md

**The marginal marriage date is 1804, not 1807.** The baptism of Lowisa Charlotta is given as
12 October 1784; her page has 31 October.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/weiland-family-groups/1785-friedrich-wilhelm-watermann.md

**Philippina Louise married on 17 March 1811, not 10 March.**

Update, 27 December, pull request 16: corrected from the image.

### petzen/weiland-family-groups/1789-jobst-heinrich.md

The later note in the 1808 marriage ("später verehel: Wilkening") confirms that Philippine is
the Philippine Louise who married in 1812.

### petzen/weiland-family-groups/1790-jobst-heinrich-berenbusch.md

The bride's name reads "Mostin", not "Mohtin" (also in index.md).

### petzen/weiland-family-groups/1804-friedrich-wilhelm-drinkuth.md

**"Hahnen" (1805) and "Döpkings" (1808) are clearly written; they are not misreadings.** The
first child is "Philippine Caroline"; her burial in 1807 (PET-D-1807a) and that of the
stillborn girl in 1815 (PET-D-1815a) are missing from the table. The note about "2 December
1808" is out of date: the page now says 1804.

Update, 27 December, pull request 15: no longer on the page: "2 December 1808".

### petzen/weiland-family-groups/1804-friedrich-wilhelm-lauen.md

**The conflicts are settled by the images: the margin of 1782 has 1804, and the 1809 entry says
"3rd child and 1st daughter", not 3rd daughter.** That leaves two older sons and agrees with
"4th child, 3rd son" in 1812.

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-B-1760b.md

**The Record gives 29 August; the entry has 27 August.** "Berenbusch" is written "Bernbusch",
"Friedrich" is "Friederich", "Petzen" is "Pezen". The heading "Images of Marriage Record"
should be "Baptism Record", and the label is "PET-M-1760b". In the Facts the date of 2 May 1843
is called the burial; the margin has only †, a death.

Update, 27 December, pull request 15: no longer on the page: "Images of Marriage Record".

### petzen/PET-M-1796a.md

**The Record gives the bride's house as "No 19"; the entry has 11.** The place is a safe
"Bärenbusch": the clerk struck out "Evesen" and wrote "Bärenbusch" below it, so the † note can
say so. "Jfr" is "Jgfr". Typo: "Berenbuscha". The German table has the English heading "Bride's
Name".

Update, 27 December, pull request 15: no longer on the page: "Berenbuscha".

### petzen/PET-B-1797a.md

**The sponsor is "Johann Heinerich Bruns", not "Brands".** "Heinrich" is spelled "Heinerich".
Typos: "digitial", "Orstschaft", "Name der Sponsors", link "https:archion.de".

Update, 27 December, pull request 15: no longer on the page: "digitial", "Orstschaft", "Name
der Sponsors", "https:archion.de".

Update, 27 December, pull request 16: no longer on the page: "Brands".

### petzen/PET-D-1797a.md

The transliteration is correct. **The link on "Hans Heinrich Wilharm" goes to PET-B-1779a; it
should go to PET-B-1797a. The link on "died on 11 April 1797" goes to the marriage page
PET-M-1797a.** The headings of the English table are still German. Typo: "fo".

Update, 27 December, pull request 15: small corrections made on this page.

### petzen/PET-M-1797a.md

**"died on 11 Arpil 1779" should be 11 April 1797.** Transliteration correct ("Heinerich").
"who on died on" has a word too many. "Strongly implies" sisters is a fair inference, not
proof; the baptisms could settle it.

Update, 27 December, pull request 15: no longer on the page: "died on 11 Arpil 1779".

### petzen/PET-B-1798c.md

Correct. Typos: "Gavattern"; "The baptism record Anne Marie" lacks "of".

Update, 27 December, pull request 15: no longer on the page: "The baptism record Anne Marie".

Update, 27 December, late evening: spelling, sponsors, places or links corrected on this page.

### petzen/PET-B-1810a.md

**The title and Record call the child "Carl Heinrich"; the entry has "Carl Friedrich Wilhelm".
The first sponsor is "Christian Friedrich Horstmann", not "Hartmann".** The Record says image
112; the image file is 113. "aus n. 11" for the father and "wohnen aus no. 11" are "auf n. 11".
"19.5.33" and "5.6.74" could be written out in the translation. Typo: "Fahter"; "Religion u."
and "11. Uhr" remain in the English.

Update, 27 December, pull request 15: no longer on the page: "Carl Heinrich", "Fahter".

Update, 27 December, pull request 16: no longer on the page: "Hartmann".

### derived-church-records/FS-CFK.md

The source is typed. The transliteration writes out abbreviations without saying so ("ehel.",
"u. sr.", "ev. luth.") and has "Krückeberg" for the typed "Krueckeberg". **In the paragraph on
Luise Dorothea Weiland the typescript has "Evesen" both times; the page has "Evensen" and
"Even."** Typo: "evangelishes". "Pede vacanti" is so typed, but it is probably a copying slip
for "sede vacante" (the post being vacant); a [sic] would help. "22 miles" to Bergkirchen is
probably 22 kilometres (please check). "Familenschein" should be "Familienschein". In the
quoted title a closing quotation mark stands without an opening one.

Update, 27 December, pull request 15: no longer on the page: "evangelishes", "Familenschein".

### records/emigration/jhk-aug-25-1849-emigration-notice.md

The transliteration is correct apart from "Forderun- gen", where the line-end hyphen should go.
The section heading in the image is "Bekanntmachungen". Translation: "Krückelberg", "September
September"; the names Höcker and König are missing. Typo: "sale proceed".

Update, 27 December, pull request 15: no longer on the page: "Krückelberg", "September
September".

### records/emigration/wilhelm-weiland-aug-25-1849-emigration-notice.md

**The buyer is "Colon Wöbking No 2", not "Wöbling".** The notice prints "Wailand" and "in
Ernsen", evidently misprints for Weiland and Evesen; the transliteration corrects them silently
and should show them with [sic]. "zur Anmeldung selben" is "zur Anmeldung derselben"; "An-
trag" is "Antrag". The heading is "Bekanntmachungen". Typo: "Weilands's".

Update, 27 December, pull request 15: no longer on the page: "Weilands's".

### next-todo/weiland-cluster-research.md

The link for "1811 – 3rd, daughter" goes to PET-B-1808a and should go to PET-B-1811a; the 1808
row has no link. The commented table gives the parents of the 1777 child as "Friedrich Wilhelm
Weiland & Annae Catharine Drinkuth", who are his wife and himself. "1785-1724" should be a
later end year. "Nov 5, 1949" should be 1849. Typos: "Fridirich", "belive", "abbrevuated",
"sectsion", "actaul", "captain" for "caption", "marraige", "Wilhalm", "Berverly", "Ancesry",
"perspective family group" for "prospective".

Update, 27 December, pull request 15: no longer on the page: "Fridirich", "belive",
"abbrevuated", "sectsion", "actaul", "captain", "marraige", "Wilhalm", "Berverly", "Ancesry".

## Pages with nothing to correct

FRI-M-1792a, PET-D-1711a, PET-M-1737a, PET-D-1746a, PET-M-1748a, PET-D-1759b, PET-D-1767b,
PET-D-1770a, PET-D-1782a, PET-D-1784c.
