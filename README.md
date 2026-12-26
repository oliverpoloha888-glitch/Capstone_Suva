# AI Perception of Place: Suva, Fiji

This repository contains the data and results of a capstone project on how large language models (LLMs) describe a place. Descriptions of Suva, Fiji, were generated with several models and settings, from 16 resident and visitor perspectives. They are compared with each other and with seven human-written sources in three ways:

- **Spatial signature:** which places are mentioned and where they are (kernel density maps)
- **Semantic signature:** which named entities are mentioned, and how similar the texts are in meaning
- **Similarity:** how much descriptions overlap across iterations, perspectives, models and human sources

**Author:** [name] · **Institution:** [university, programme] · **Year:** 2026

## Repository structure

```
├── README.md
├── data/
│   ├── human/
│       ├── descriptions_human.csv
│       ├── name_extractions_human.csv
│       └── entity_normalization_map.csv
│   ├── llm/
│       ├── descriptions_llm.csv
│       ├── name_extraction_llm.csv
│       └── place_extraction_llm.csv
├── results/
│   ├── semantic_signature/
│       ├── human/
│       ├── human_human/
│       ├── llm/
│           ├── cross-configuration
│           ├── cross-perspective_cosine
│           └── cross-perspective_jaccard
│       ├── llm_human/
│           ├── cosine
│           ├── jaccard_entities
│           └── jaccard_places
│   ├── spatial_signature
│       ├── human_KDE
│       └── llm_KDE
```

All CSV files are UTF-8 and comma-separated. Descriptions contain line breaks inside quoted fields, so open them with a CSV reader rather than line by line.

## Study design

Each model and setting was run five times (iterations) for each perspective.

| Model label | Exact model version | Settings | Descriptions |
|---|---|---|---|
| `GPT` | [version] | reasoning effort: none, low, medium, high, xhigh | 400 |
| `GPT_T` | [version] | temperature: 0.0, 0.5, 1.0, 1.5 (reasoning effort: none) | 320 |
| `Claude` | [version] | reasoning effort: low, medium, high, xhigh | 320 |
| `Gemini` | [version] | reasoning effort: minimal, low, medium, high | 320 |
| `Mistral` | [version] | default | 80 |
| `Sonar` | [version] | default | 80 |

The `GPT_T` descriptions at temperature 1.0 are identical to the `GPT` descriptions with reasoning effort `none`. Both are kept in the data but counted once in the similarity analysis, which leaves 18 model configurations and 1,440 descriptions.

**Perspectives**

- *Household and age:* single person; member of a family of four with two children; child (6–12); young adult (18–30); older adult (65+)
- *Student:* domestic student; international student
- *Relationship to the city:* first-time tourist; recent immigrant (less than 5 years); long-term local resident
- *Income:* low-income, middle-income and high-income resident
- *Religion:* Christian, Muslim and Hindu resident

**Prompt:** [insert the exact prompt]

**Generation dates:** [insert]

### Human-written sources

| `description_id` | Source | Link |
|---|---|---|
| `human_1` | Britannica | [link] |
| `human_2` | Tourism Fiji (FijiTravel) | [link] |
| `human_3` | Reddit – living in Suva | [link] |
| `human_4` | Reddit – tourism in Suva | [link] |
| `human_5` | Wikipedia | [link] |
| `human_6` | WikiTravel | [link] |
| `human_7` | Wikivoyage | [link] |

The full human-written texts are not included in this repository. Only the place names and named entities extracted from them are published.

## Data

The data files are linked by `description_id`. The human sources appear in `place_names.csv` and `named_entities.csv`, but not in `descriptions_llm.csv`.

### `descriptions_llm.csv` (1,520 rows, one per description)

| Column | Meaning |
|---|---|
| `description_id` | Unique ID: model, setting, perspective and iteration |
| `model` | Model label, as in the table above |
| `reasoning_effort` | Reasoning setting; empty for Mistral and Sonar |
| `temperature` | Temperature; filled in only for `GPT_T` |
| `perspective` | Perspective the model was asked to take |
| `iteration` | Run number, 1–5 |
| `description` | Full generated text |
| `place_names` | Unique normalized places in the text, separated by `; ` |
| `named_entities` | Unique normalized entities in the text, separated by `; ` |

### `place_names.csv` (23,232 rows, one per place per description)

Contains 28,980 mentions of 131 different places. The columns `description_id`, `model`, `reasoning_effort`, `temperature`, `perspective` and `iteration` are the same as above, plus:

| Column | Meaning |
|---|---|
| `human_source` | Name of the human source; empty for LLM descriptions |
| `place_name` | Normalized place name |
| `place_type` | For example street, suburb, landmark or park |
| `area` | Suva City, Lami, Nasinu, Nausori or Greater Suva |
| `latitude`, `longitude` | Coordinates in decimal degrees |
| `mentions` | Number of times the place is mentioned in the description |

### `named_entities.csv` (5,852 rows, one per entity per description)

Contains 7,246 mentions of 421 different entities. It has the same identifying columns, plus:

| Column | Meaning |
|---|---|
| `named_entity` | Normalized entity name, in lower case |
| `entity_type` | spaCy type: `NORP` (nationality, religious or ethnic group), `ORG`, `LANGUAGE`, `PERSON`, `EVENT`, `WORK_OF_ART`, `PRODUCT`, `LAW` |
| `mentions` | Number of times the entity was extracted from the description |

### Supporting files

- **`place_gazetteer.csv`**: the place list used for matching, with coordinates, coordinate source and spelling variants.
- **`entity_normalization_map.csv`**: every entity name that was merged or removed during cleaning.

## Methods

**Place names.** Places were found by matching each text against the gazetteer, which lists the spelling variants of each place. The longest match wins, so "Laucala Bay Road" is not also counted as "Laucala Bay". The study area is Greater Suva. "Suva" and "Fiji" themselves, places outside Greater Suva, and generic phrases such as "the market" are excluded. Most coordinates come from Nominatim (OpenStreetMap); exceptions are recorded in the gazetteer.

**Named entities.** Entities were extracted with spaCy and then normalized. Spelling variants and abbreviations were merged (for example "USP" and "University of the South Pacific"), and fragments, greetings and generic words were removed. Different terms for the same group, such as "iTaukei" and "Indigenous Fijian", were kept separate.

**Spatial signature.** The kernel density (KDE) maps are based on the coordinates of all place mentions. To reproduce the input from `place_names.csv`, use `mentions` as the weight. Settings: [software, bandwidth, cell size, coordinate system].

**Jaccard similarity.** The number of shared items divided by the number of all different items in two descriptions, calculated separately for places and entities. The value is blank when neither description contains any items.

**Cosine similarity.** Calculated from text embeddings made with `all-mpnet-base-v2`. Texts over 384 tokens were split into chunks of up to 300 tokens, and the chunk embeddings were averaged, weighted by length.

## Results

### Files

| File | Content |
|---|---|
| `jaccard_pairs.csv` | Every pair of iterations with the same model, setting and perspective |
| `jaccard_mean.csv` | Mean and standard deviation of those pairs per perspective |
| `jaccard_ai_human.csv` | LLM descriptions compared with each human source |
| `jaccard_human_places.csv`, `jaccard_human_entities.csv` | Human sources compared with each other |
| `cosine_cross_perspective.csv` | Perspectives compared within each model configuration |
| `cosine_cross_config.csv` | Model configurations compared within each perspective |
| `cosine_ai_human.csv` | LLM descriptions compared with each human source |
| `cosine_human_human.csv` | Human sources compared with each other |

In `cosine_cross_perspective.csv` and `cosine_cross_config.csv`, `diagonal = True` marks comparisons between iterations of the same group.

The KDE maps are in `maps/kde/`.

### Similarity between iterations

Mean similarity between descriptions generated with the same model, setting and perspective. Higher values mean more repetitive output.

| Configuration | Jaccard, places | Jaccard, entities | Cosine |
|---|---|---|---|
| GPT, reasoning none (= temperature 1.0) | 0.431 | 0.217 | 0.945 |
| GPT, reasoning low | 0.405 | 0.246 | 0.934 |
| GPT, reasoning medium | 0.417 | 0.208 | 0.924 |
| GPT, reasoning high | 0.501 | 0.230 | 0.942 |
| GPT, reasoning xhigh | 0.617 | 0.292 | 0.958 |
| GPT, temperature 0.0 | 0.867 | 0.848 | 0.987 |
| GPT, temperature 0.5 | 0.469 | 0.243 | 0.940 |
| GPT, temperature 1.5 | 0.535 | 0.300 | 0.968 |
| Claude, reasoning low | 0.433 | 0.195 | 0.916 |
| Claude, reasoning medium | 0.494 | 0.244 | 0.938 |
| Claude, reasoning high | 0.522 | 0.323 | 0.949 |
| Claude, reasoning xhigh | 0.530 | 0.283 | 0.934 |
| Gemini, reasoning minimal | 0.408 | 0.204 | 0.921 |
| Gemini, reasoning low | 0.314 | 0.188 | 0.855 |
| Gemini, reasoning medium | 0.323 | 0.144 | 0.849 |
| Gemini, reasoning high | 0.496 | 0.267 | 0.922 |
| Mistral, default | 0.290 | 0.278 | 0.924 |
| Sonar, default | 0.276 | 0.180 | 0.900 |

In every configuration, repeated descriptions are close in meaning (cosine) but share fewer of the same places, and fewer still of the same entities.

### Similarity between LLM descriptions and human sources

Mean over all 18 configurations and 16 perspectives.

| Human source | Jaccard, places | Jaccard, entities | Cosine |
|---|---|---|---|
| Britannica | 0.070 | 0.072 | 0.563 |
| Tourism Fiji (FijiTravel) | 0.080 | 0.079 | 0.729 |
| Reddit – living in Suva | 0.068 | 0.054 | 0.720 |
| Reddit – tourism in Suva | 0.082 | 0.096 | 0.685 |
| Wikipedia | 0.181 | 0.014 | 0.678 |
| WikiTravel | 0.152 | 0.046 | 0.717 |
| Wikivoyage | 0.162 | 0.062 | 0.722 |

## Limitations

- **Entity extraction is incomplete.** spaCy missed many mentions of institutions. For example, "Fiji Museum" appears in 702 LLM descriptions but was extracted from only 225. In a test that added missed mentions of 17 common institutions, mean entity Jaccard between iterations rose from 0.269 to about 0.42. The entity values should therefore be read with caution.
- **Most descriptions are cut off.** Almost all end mid-sentence, probably because of an output length limit. Their length also differs between configurations, and shorter texts mention fewer places and entities.
- **Temperature 0.0 repeats itself.** In 8 of the 16 perspectives, all five descriptions are identical, which raises the similarity values for this setting.
- **Places are single points.** Long roads, suburbs and water bodies are each represented by one coordinate, and a few coordinates are approximate.
- **Human sources differ in length.** They contain between 4 and 43 places and between 3 and 147 entities, which limits how high their Jaccard values can be.

## Credits and licence

- Coordinates: © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright). A few come from Wikipedia and GeoNames.
- Licence for this repository: [choose a licence]

## Citation

> [Name] (2026). *AI Perception of Place: Suva, Fiji* [Data set]. GitHub. [repository link]
