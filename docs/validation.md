# Validation record

## Report-page images

- The existing Power BI report was exported through Power BI Desktop's native Export to PDF command.
- The export contains all 16 report pages.
- Each PDF page was rasterized into its own JPEG at 300 dpi and quality 92.
- Page proportions were retained. Fifteen pages are portrait and the chronology page is landscape.
- The images show the complete report canvases without Power BI controls or editing panels.
- The 16 images were checked together for page presence and rendered report content.

## Package files

- The page manifest and Power BI page navigation contain 16 pages.
- The README embeds each of the 16 page images in page order using relative paths.
- Every README file and image link resolves inside the package.
- The PBIP project file points to its report directory, and the report and semantic-model directories are included beside it.
- The packaged report definitions and semantic-model files match the current project by SHA-256.
- The completed article copy matches the current project article by SHA-256.
- The semantic model contains ten tables, eight source or embedded tables and two calculated tables.
- Local cache, settings, backup, and temporary files are excluded.
- Source datasets, photographs, and supplied attribution and provenance information are retained.

## Power BI package

- The PBIX was created from the existing live report in the single Power BI instance.
- The PBIX contains the report definition, semantic model, 16 page definitions, and registered image resources.
- Opening the packaged PBIX in that same instance displayed 16 page tabs. No additional Power BI instance was launched.
