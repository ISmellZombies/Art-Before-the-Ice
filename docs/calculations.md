# Supporting calculations

## Material hardness comparison

The report calculated table assigns a single study value to each of eight materials:

| Material | Hardness |
|---|---:|
| Chalk | 3.0 |
| Chlorite | 2.5 |
| Fired clay | 2.5 |
| Limestone | 3.5 |
| Mammoth bone | 2.5 |
| Mammoth ivory | 2.5 |
| Sandstone | 6.5 |
| Serpentine | 2.5 |

The report uses the Hardness and Hardness Bar fields to compare material categories. The values are the study model assignments.

## Archaeological rarity illustration

The current semantic model defines:

N_original = N_observed / (Ps × Pd × Pi)

where Ps, Pd, and Pi are selected survival, discovery, and recognition probabilities. The default observed discoveries value is seven. The RarityCurve table contains 100 points, one for each combined probability from 1% through 100%, with hypothetical population 700 / percentage-point. The curve illustrates the inverse relationship. It does not establish empirical archaeological probabilities or actual prehistoric production volumes.

## Chronological comparisons

Artifact date fields OlderBP, MidBP, and YoungerBP are preserved in the model. The report presents the seven selected objects within the broader 50,000–20,000 BP study window and relates that window to the approximate emergence of agriculture around 12,000 BP.
