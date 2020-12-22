## Metadata Elements - Summary Table

| **Field name***   | URI                   | Required | Repeatable | Type      | Controlled Vocabulary                                        |
| ----------------- | --------------------- | -------- | ---------- | --------- | ------------------------------------------------------------ |
| [Bounding Box](#Bounding-Box)      | solr_geom             | x        |            | String    |                                                              |
| [Description](#Description)       | dc_description_s      | x         |           | String
| [Format](#Format)            | dc_format_s           | x        |            | String    | [GeoBlacklight Format Controlled Vocabulary](https://github.com/geoblacklight/geoblacklight/wiki/Format-values) |
| [Geometry Type](#Geometry-Type)     | layer_geom_type_s     | x        |            | String    | [Geometry Type Controlled Vocabulary](https://github.com/geoblacklight/geoblacklight/wiki/Geometry-type-values) |
| Identifier        | dc_identifier_s       | x        |            | String    |                                                              |
| [Provenance](#Provenance)        | dct_provenance_s      | x        |            | String    |                                                              |
| Rights            | dc_rights_s           | x        |            | String    | "Public" or "Restricted"                                     |
| Schema Version    | geoblacklight_version | x        |            | String    | "1.0"                                                        |
| [Slug](#Slug)             | layer_slug_s          | x        |            | String    |                                                              |
| [Spatial Coverage](#Spatial-Coverage)  | dct_spatial_sm        | x        | x          | Array     | [GeoNames](https://www.geonames.org/)                        |
| [Subject](#Subject)           | dc_subject_sm         | x        | x          | Array     | [ISO Topic Categories](https://airtable.com/shrAftLyILyjheDZx); [Library of Congress Subject Headings](https://airtable.com/shrwU7SjndL5chKcs)   |
| [Title](#Title)             | dc_title_s            | x        |            | String    |                                                              |
| [Type](#type)              | dc_type_s             | x        | x          | String    | [GeoBlacklight Type Values](https://github.com/geoblacklight/geoblacklight/wiki/Type-values) |
| [Creator](#Creator)           | dc_creator_sm         |          | x          | Array     | [Library of Congress Name Authority File](http://id.loc.gov/authorities/names.html) |
| [Date Issued](#Date-Issued)       | dct_issued_s          |          |            | String    |                                                              |
| Is Part Of        | dct_isPartOf_sm       |          | x          | Array     |                                                              |
| Language          | dc_language_sm        |          | x          | Array     |                                                              |
| [Layer ID](#Layer_ID)          | layer_id_s            |          |            | String    |                                                              |
| [Modified Date](#Modified-Date)     | layer_modified_dt     |          |            | Date-time |                                                              |
| [Publisher](#Publisher)         | dc_publisher_sm       |          | x          | Array     | [Library of Congress Name Authority File](http://id.loc.gov/authorities/names.html) |
| References        | dct_references_s      |          |            | String    |                                                              |
| [Solr Year](#Solr-Year)         | solr_year_i           |          |            | Integer   |                                                              |
| Source            | dc_source_sm          |          | x          | Array     |                                                              |
| Suppressed        | suppressed_b          |          |            | Boolean   |                                                              |
| [Temporal Coverage](#Temporal_Coverage) | dct_temporal_sm       |          | x          | Array     |                                                              |
