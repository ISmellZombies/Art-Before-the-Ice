# Technical documentation

## Project format

The powerbi directory contains the editable Power BI project file and its paired report and semantic-model directories. Keep the three PBIP components together when moving or opening the editable project. The PBIX is a separate single-file copy.

The report pages use native Power BI report definitions. Embedded image resources are stored under the report StaticResources directory. Semantic-model definitions use TMDL and embedded Power Query expressions. The model calculated tables are defined in DAX.

## Portability

The PBIP artifact references its report using a relative project path. The package excludes local Power BI cache and settings files, source-tree backups, temporary PDF exports, and historical project archives. Report image resources travel inside the paired report directory. The included research inputs are stored under data/source.

## Contents

- powerbi/ contains PBIX and editable PBIP project with report and semantic model.
- assets/report-pages/ contains one 300-dpi JPEG for each report page, rasterized from Power BI PDF export.
- assets/artifact-photographs/ contains seven source photographs corresponding to the focus-object collection.
- data/source/ contains curated source datasets and the master-list workbook.
- docs/study.md contains the completed article.
- docs/ contains methodology, data dictionary, calculations, sources and validation records.
