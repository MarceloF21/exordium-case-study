# Exordium · Can a signed screening report omit a match?

**Marcelo Farez · Financial compliance · Technical case study**

A reviewer receives a signed sanctions screening report that says there were no matches. The signature verifies. How could the reviewer check whether the search actually returned every qualifying record?

A signature authenticates the signed content. A separate check is needed to establish whether the report includes every result required by a particular search rule.

## Worked example

Consider three fictional records, a fixed dataset and an illustrative inclusion threshold of 85 out of 100. The same rule applies to every record.

| Record | Score | Required in the report? |
|---|---:|---|
| A | 96 | Yes |
| B | 87 | Yes |
| C | 72 | No |

The expected set is **A and B**. If the producer signs a report listing only A, the signature can still verify. Recomputing the expected set and comparing record identifiers reveals that B is missing.

| Signed report | Signature check | Independent comparison |
|---|---|---|
| A and B | Pass | Both required records present |
| A only | Pass | B missing |
| No matches | Pass | A and B missing |

## Application to sanctions screening

In my independent project, I used a fixed snapshot of the U.S. Treasury’s OFAC Specially Designated Nationals list containing **19,391 records and 44,013 names and aliases**. The demonstration compares a complete report with signed reports that omit a qualifying result.

The reviewer needs the same source snapshot, search input, matching rule and threshold. If any of those inputs cannot be established, the reviewer should record that limitation before drawing a conclusion.

## Limits

Completeness applies only to the specified dataset and rule. It cannot establish identity, guarantee current list coverage or resolve a compliance decision. A potential match still needs human review.

This public summary uses fictional scores. The implementation remains private. The project is independent of my employer.

[More research by Marcelo Farez](https://github.com/MarceloF21)
