A number of issues regarding bibliographic quality are caused by automated import using DOIs. These guidelines provide instructions for periodic cleanup.

## Author names
`Configuration -> Biblio Settings -> Authors`
1. Check the `Highlight possible duplicates` box. Duplicate authors should be merged. Keep the most complete version of the name.
2. Scan all authors for names in ALL CAPITALS and edit to Title Case.
3. `List orphaned` - these names should be deleted.

## Keywords
`Configuration -> Biblio Settings -> Keywords`

1. Search page for ';'. These are keywords that have been entered with ';' as the separator rather than ','. Replace with ','.

2. Scan for duplicates and merge.

3. Convert all keywords that are not proper nouns to lower case.

### Keyword standardisation
To prevent numerous synonymous terms some keywords are standardised when they are unambiguously equivalent. The items below are examples.

4. e.g. `vocalisation, animal` -> `animal vocalisation` (no need for comma)

5. e.g. `animal vocalisation` -> `animal vocalisations` (plural equivalent to singular; generally prefer plural)

6. e.g. `Aus bus n. sp.` -> `Aus bus` (aim to be general; keep `new species` as separate keyword if applicable)

7. e.g. `vibration communication` -> `vibrational communication` (prefer good grammar)

## Applying changes
Updates using the current bibliographic interface do not automatically update Apache Solr. This results in incorrect terms appearing on the http://bio.acousti.ca/biblio page. This is fixed by:

1. `Content -> Biblio -> View`

2. Select all biblio entries (click check box next to `Title` then `Select all rows in this view`)

3. Chose the `Save content` operation from the dropdown box

4. `Execute`

5. `Confirm`

## Authorship of biblio nodes
1. `Content -> Biblio -> View`

2. Select `Contributor` from filter dropdown and `Add Filter`

3. Enter `Scratchpad Team` in `Contributor` field and `Apply Filter`

These were probably added by Ed Baker - and should be assigned to his account.

5. Select all matched nodes.

6. From the `Operations` dropdown select `Change the author of content`

7. `Execute`

8. Select `Edward Baker` (or another user if the content was uploaded by them)

9. `Next`

10. `Confirm`