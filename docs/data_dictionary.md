# Data dictionary

The semantic model contains ten tables: eight source or embedded tables and two calculated tables. Model measures are listed with their host table.

| Table | Fields | Measures and role |
|---|---|---|
| Article | SectionID, PageID, Heading, Markdown | Hardness for Object; stores article sections and page associations. |
| Artifacts | ArtifactID, Name, DateRaw, OlderBP, MidBP, YoungerBP, Latitude, Longitude, Material, Representation, ImagePath, SourceRow, Material Display, Hardness, Object Name Display | Artifact Count, Midpoint BP, Older BP, Younger BP, Years Before Agriculture; stores selected archaeological objects and derived display fields. |
| Conjecture | Discoveries | Hypothetical N; stores the observed-discoveries input for the rarity illustration. |
| MaterialHardness | Material, Hardness, Hardness Bar | Eight material categories and their assigned hardness values used by the hardness comparison. |
| Pd | Probability | Discovery-probability values. |
| Pi | Probability | Recognition-probability values. |
| Ps | Probability | Survival-probability values. |
| RarityCurve | Combined probability, Hypothetical population | Calculated probability curve for the rarity illustration. |
| RoadCategory | RowID, Category | Eligible Category Rows, Category Share; category observations used by geographic analysis. |
| RoadLocality | RowID, Longitude, Latitude, Locality, Low, Mid, High, SiteType, Country, CategoryRaw | Eligible Localities, Undated Localities; locality, date, coordinate, and category observations used by geographic analysis. |

## Field notes

- Material Display is a presentation field derived from Material.
- Object Name Display supplies abbreviated object labels used in report visuals.
- Hardness and Hardness Bar in MaterialHardness support the material comparison.
- RarityCurve Combined probability is formatted as a percentage.
- The probability tables are separate so their values can be selected independently.
- Artifact and road datasets are embedded in the project model. Supporting source files are also included under `data/source/`.
