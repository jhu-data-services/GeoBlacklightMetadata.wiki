### Appendix C
#### Deriving descriptions from MARC records:

If deriving description from a MARC record, concatenate the following components together if available to create the description. Expand abbreviations if possible. This may be done with a script.

 Description = *title component* + *summary component* + *scale component*.
 See below on how to formulate each component.

*Title component:*
- Concatenate fields below in the following order:
  - 245 field, subfields $a +$b: Title
  - 260/264, subfield $c: Date of Publication
    - Do not add questionable publication dates. Remove all copyright symbols.
  - 246 field(s), subfield $a: Varying Form of Title
  - 250 field(s): Edition Statement

*Summary component:*
- Concatenate fields together in the following order. Skip any field(s) that will not be relevant or coherent in a digital context.
  - 520 field(s): Summary note
  - 500 field(s): General note
  - 505 field(s): Formatted contents note
  - 515 field(s): Numbering peculiarities note
  - 525 field(s): Supplement note
  - 59x field(s): Local JHU notes

*Scale component:*
- Select one of the following to comprise the scale component:
  - 255 field, subfield $a: Cartographic Mathematical Data
  - 507 field:  Scale Note for Graphic Material

***Example 1:***

*MARC fields:*

245 $a Plan of Baltimore & vicinity : b| showing the proposed routes for bringing water from the Jones and Gwynns Falls & the Patapsco River /
246 $a Plan of Baltimore and vicinity
255 $a Scales of feet and miles [ca. 1:24,000].
500 $a Relief shown by hachures and soundings.
500 $a "Lith. by A. Hoen & Co. ... Baltimore."
500 $a Identifies actual and proposed water resources, storage facilities, pipes and conduits, as well as roads and buildings in Baltimore and north and west of the city.

*JHU-GMAP description:*

Plan of Baltimore & vicinity: showing the proposed routes for bringing water from the Jones and Gwynns Falls & the Patapsco River, 1853. Relief shown by hachures and soundings. Identifies actual and proposed water resources, storage facilities, pipes and conduits, as well as roads and buildings in Baltimore and north and west of the city. Scales of feet and miles, approximately 1:24,000.

*Explanation:*

Did not include 246, as it does not differ greatly from main title. Did not include second 500 field as it would not make sense out of context. Removed brackets from field 255, and expanded abbreviation “ca.” to approximately.

***Example 2:***

*MARC fields:*

245 $a Virginia, Marylandia et Carolina in America septentrionali Britannorum industria excultae /
255  $a Scale of German miles (Milliaria Germanica) [ca. 1:2,000,000].
260 $c [1759?]
500 $a Hand colored.
500 $a Relief shown pictorially and by hachures. Depths shown by soundings.
500 $a From Homann Erben's Atlas geographicvs maior exhibens tellurem. 1753-1759 [i.e. 1781; v. 1, 1759].
500 $a Described in William P. Cumming's The southeast in early maps as first appearing in J.B. Homann's Atlas novus, 1714.
500 $a Also covers New Jersey, Southern Pennsylvania, and New York City region.
500 $a Includes engraved ill. around title.

*JHU-GMAP description:*

Virginia, Marylandia et Carolina in America septentrionali Britannorum industria excultae. Hand colored. Relief shown pictorially and by hachures. Depths shown by soundings. Described in William P. Cumming's The southeast in early maps as first appearing in J.B. Homann's Atlas novus, 1714. Also covers New Jersey, Southern Pennsylvania, and New York City region. Includes engraved illustrations around title. Scale of German miles (Milliaria Germanica), approximately 1:2,000,000.

*Explanation:*

Did not include third 500 field due to lack of clarity. Expanded abbreviation “ill.” to "illustration" in last 500 field. Removed brackets from field 255, and expanded abbreviation “ca.” to approximately.
