# Data notes

## GRID3 Nigeria operational LGA boundaries

\-Source: https://data.grid3.org/datasets/GRID3::grid3-nga-operational-lga-boundaries/about

* downloaded: 4/9/2026
* 775 features, Polygons
-columns: ID\_0(Integer), ISO (text), NAME\_O (text), ID\_1(integer), NAME\_1(text), ID\_2(integer), NAME\_2(text), TYPE\_2(text), ENGTYPE\_2(text), NL\_NAME\_2(text), VARNAME\_2(text)
* No nulls in NAME\_O
-Covers my LGA fully
* COMPLETENESS: good and falls in the right places. compared my own LGA: covers the entire area.
* POSITIONAL: boundaries align well with satellite imagery, no systematic offset visible
* ATTRIBUTE: 100% carry surface tag, and each LGA can be separated.
* FITNESS: adequate for analysis purposes.

\##OSM roads, extracted via QuickOSM
-Query: highway=\* within ETI-OSA LGA
-Extracted: 14/9/2026
-13,674 features, lines
-Columns: text and integer

* Coverage looks good in the whole area, sparse at the edge due to water
* COMPLETENESS: good in built-up area. compared my own street: all the roads are present. Sparse at the edge due to water.
* CURRENCY: most edits are recent. All roads are present
* POSITIONAL: roads align well with satellite imagery, no systematic offset visible
* ATTRIBUTE: only 18% carry surface tag, so paved and unpaved cannot be separated reliably
* FITNESS: adequate for access analysis in the built-up area. Not adequate for a paved-road question.



\##GRID 3 Nigeria Health facilities

* Source:https://data.grid3.org/datasets/GRID3::grid3-nga-health-facilities-v2-0/about
* Downloaded: 4/9/2026
* 51,022 features, points
* columns: globalid(text), nhfr\_uid(integer), nhfr\_facil(text), country(text), iso(text), state(text), lga(text), lga\_name\_d(decimal), ward(text), ward\_name\_(decimal), facility\_n(text), facility\_1(text), ownership(text), ownership\_(text), facility\_1(text), facility\_2(text), latitude(decimal), longitude(decimal), geocoordin(text), last\_updat(text)
* No nulls
* Covers my LGA fully
* COMPLETENESS: good in the LGA. compared my own street: not all hospitals are present.
* CURRENCY: most edits are not recent. All hospitals are present
* POSITIONAL: hospitals align well with satellite imagery, no systematic offset visible
* ATTRIBUTE: only 80% carry ownership and facility type, so primary health center and primary health clinic can be separated reliably. Also, government and profit can be separated reliably
* FITNESS: adequate for access analysis in the LGA.



\##GRID 3 NGA settlement extents V4.1

* Source:- GRID 3 NGA settlement extents V4.1 https://data.grid3.org/datasets/GRID3::grid3-nga-settlement-extents-v4-1/about
* Downloaded: 28/9/2026
* 5537 features, polygon
* columns: fid(integer), block\_id(text), country(text), iso(text), block\_area\_sqm(decimal), block\_perimeter(decimal), block\_neighbor\_count(decimal), building\_count(integer),block\_area\_min(decimal), block\_area\_max(decimal), block\_area\_sum(decimal), block\_area\_median(decimal), block\_area\_stdev(decimal), block\_area\_percentage(decimal), extent\_type(text), mgrs\_code(text), ndvi\_mean(decimal), evi\_mean(decimal), gbuilding\_max\_height(decimal), gbuilding\_mean\_height(decimal), blocks\_per\_settl\_extent(decimal), building\_count\_density\_quantile\_rank(decimal), building\_max\_area\_quantile\_rank(decimal), building\_count\_density(decimal), bd\_class(text), ma\_class(text), composite\_class(text)
* No nulls
* Covers my LGA fully
* COMPLETENESS: good in the LGA. compared my own street: all settlements are present.
* CURRENCY: most edits are recent, August 2026. All settlements are present
* POSITIONAL: settlements align well with satellite imagery; no systematic offset visible
* ATTRIBUTE: 100% carry ownership and extent type, so built-up area, small settlement area, and hamlet can be separated reliably.
* FITNESS: adequate for access analysis in the LGA.



\##CRS and preparation

* All source layers arrived in EPSG:4326
* Study area: Eti-Osa LGA, extracted from GRID3 Nigeria operational LGA boundaries
* All layers clipped to the study area, then reprojected to EPSG:32631 (UTM 31N)
* Area Check: Eti-Osa LGA 180.67km2, matches published figure
* Working files in project, raw files untouched

