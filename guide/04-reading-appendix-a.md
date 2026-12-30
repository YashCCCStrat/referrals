# Reading Appendix A (Collison Estate DCP)

Appendix A, *Property specific land budget* (printed pages 26–30), lists every property in the DCP area and the land
each one gives for DCP projects.

## The columns

| Group | Columns |
|---|---|
| Property | Property ID, land description, gross developable area (ha) |
| Transport | Land to be acquired for intersections (IN01, IN02, IN03, IN04, RD02); land to be acquired for roads (RD01, RD02, RD04) |
| Community and education | Community facility (CI01) |
| Open space | Unencumbered open space (OS01, OS02); encumbered open space (a column with no project ID, between OS02 and DR01) |
| Drainage | Land to be acquired for drainage (DR01 to DR10) |
| Result | Net developable area (ha), NDA as a % of the property |

Two points to note:
- **RD02 appears under both intersections and roads.** Read the group heading, not only the ID.
- The open space columns are part of the land budget. They are **not** DCP projects: open space is secured through
  Clause 53.01 (DCP p. 16).
- **OS01 and OS02 are both unencumbered open space.** Together they make up Table 2's *Open Space land (Clause 53.01)*,
  1.9017 ha.
- **Encumbered open space has its own narrow column with no project ID**, between OS02 and DR01. Its heading is printed
  sideways. Its total, 0.0315 ha, is Table 2's *Land required for encumbered open space*. A value in this column is
  easy to read as OS02 or DR01.

## The trap: empty cells

Most cells are empty. When the table is copied out of the PDF, or read quickly, the empty cells disappear, and a value
can look as if it sits in the wrong column. The first row shows the problem:

> 1 · 1 Garden Street · 0.8109 · 0.0006 · 0.0774 · 0.7329 · 90.4%

That is GDA 0.8109 ha, two land figures and an NDA of 0.7329 ha. From the text alone you cannot tell which projects the
0.0006 ha and 0.0774 ha belong to.

## Method

1. **Open the PDF**, not a copied table. Find the property by its ID and address.
2. **Read across the row** and note each value with the column heading above it.
3. **Check the column with a control property.** Pick another property you know gives land for the same project, for
   example one shown on the plan next to the same channel or road. Confirm its value sits in the same column.
4. **Check the arithmetic.** GDA less all land columns should equal the NDA. If it does not, re-read the row. Do not
   correct the printed figure. Record any mismatch in Contribution-Projects `docs/GAPS_AND_MISMATCHES.md`.
5. **Cross-check the map.** The project should front or cross the property on the plan's map, or in the Contribution
   Projects app.
6. **Compare with the application.** Note any difference between the printed area and the plan of subdivision, and ask
   for it to be explained or corrected.

## Areas: hectares and square metres

Appendix A is in hectares, to four decimal places. Plans of subdivision are usually in square metres. 1 ha = 10,000 m²,
so 0.0500 ha = 500 m². Small differences often come from rounding or from the survey. Say what the difference is, and
let the applicant explain it.
