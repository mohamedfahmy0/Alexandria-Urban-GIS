# Alexandria Urban GIS Mapping and Spatial Analysis

**A practical GIS project | Alexandria Governorate, Egypt**

This project demonstrates a GIS workflow for organizing, analyzing, and mapping urban geospatial data across the administrative sections of Alexandria Governorate.

## Project Overview

The work brings together administrative boundaries, building footprints, road networks, and selected thematic attributes to create district-level GIS outputs. The project workflow uses ArcGIS Pro and QGIS for data preparation, spatial analysis, and cartographic production.

## Objectives

- Prepare an organized GIS workspace for Alexandria Governorate.
- Work with governorate and section-level administrative boundaries.
- Acquire building and road data from OpenStreetMap using QuickOSM.
- Integrate spatial and non-spatial attributes using shared feature identifiers where available.
- Organize attributes and domains for consistent data management.
- Examine the distribution of buildings and hospitals by administrative section.
- Produce clear thematic maps and individual section layouts using QGIS Atlas.

## Workflow

### 1. Administrative Boundaries

- Retrieved administrative-boundary data from an ArcGIS REST service.
- Identified the Alexandria Governorate record using the `Gov_name = 'Alexandria'` attribute filter.
- Prepared the administrative data for section-level mapping and analysis.

### 2. Urban Data Acquisition

- Used the QuickOSM plugin in QGIS to obtain OpenStreetMap-derived building and road features for the study area.
- Reviewed and organized the downloaded spatial layers before analysis.

### 3. Data Integration and Management

- Connected tabular/XML attributes to spatial features using matching IDs where available.
- Organized attribute fields and configured domains to support consistent data entry and classification.
- Maintained clear layer organization for subsequent analysis and map production.

### 4. Spatial Analysis

- Prepared section-level views for the administrative sections of Alexandria.
- Examined building and hospital distribution by section.
- Used attribute summaries and spatial layer organization to support comparison between sections.

### 5. Cartographic Production

- Designed thematic maps using appropriate symbology and map scales.
- Used QGIS Atlas to generate separate map layouts for individual administrative sections.
- Prepared map outputs intended to make the spatial patterns easier to interpret.

## Software and Tools

| Tool | Use in the project |
|---|---|
| ArcGIS Pro | Administrative-boundary data access and GIS data preparation |
| QGIS | Spatial data management, analysis, and cartographic production |
| QuickOSM | Acquisition of OpenStreetMap-derived buildings and roads |
| QGIS Atlas | Automated section-by-section map layouts |
| XML / tabular data | Attribute integration using shared IDs where available |

## Project Outputs

Add the actual project materials to this repository as they are prepared for public sharing:

- `maps/` — final map exports (PNG or PDF).
- `screenshots/` — selected screenshots of the GIS workflow and outputs.
- `docs/` — methodology, data dictionary, and project notes.
- `project-files/` — optional, cleaned project files with relative paths and no private or unavailable source data.

Only publish materials that you have permission to share. Do not upload personal information, confidential field data, credentials, or large raw datasets unnecessarily.

## Data Sources and Attribution

- **Administrative boundaries:** ArcGIS REST administrative-boundary service used in the project.
- **Buildings and roads:** OpenStreetMap-derived data acquired through QuickOSM.

When redistributing or displaying OpenStreetMap-derived data, include appropriate attribution (for example, **© OpenStreetMap contributors**) and follow the applicable Open Database License (ODbL) requirements. Retain source dates and dataset lineage in the project documentation when available.

## Notes and Limitations

- OpenStreetMap feature coverage and attribute completeness may vary by location and by the date of extraction.
- Counts and thematic summaries should be interpreted in the context of the source data and the date of acquisition.
- Any linked tabular records depend on the availability and consistency of the matching ID fields.
- The repository should contain only checked, shareable project materials. Source geodatabases and project files should be reviewed for data licensing, broken paths, and private information before publication.

## Author

**Mohamed Fahmy**  
Geography student, Alexandria University  
Interested in GIS analysis, urban mapping, spatial data management, and geospatial automation.

- [LinkedIn](https://www.linkedin.com/in/mohamed-fahmy-a1983b366/)
- [GitHub Profile](https://github.com/mohamedfahmy0)
