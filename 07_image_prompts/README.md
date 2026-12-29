# 7. Image prompts

Prompts given to GPT-5.5, Gemini 3.1 Pro and Claude Opus 4.8 in the zero-shot evaluation of the nine image tasks. The models received the original Turkish texts; the English translations are for reference.

- [Image prompt – I1 Disaster type](llm_i1_disaster_type.md)
- [Image prompt – I2 Assessability (earthquake)](llm_i2_earthquake.md)
- [Image prompt – I2 Assessability (flood)](llm_i2_flood.md)
- [Image prompt – I2 Assessability (storm)](llm_i2_storm.md)
- [Image prompt – I2 Assessability (fire)](llm_i2_fire.md)
- [Image prompt – I3 Damage level (earthquake)](llm_i3_earthquake.md)
- [Image prompt – I3 Damage level (flood)](llm_i3_flood.md)
- [Image prompt – I3 Damage level (storm)](llm_i3_storm.md)
- [Image prompt – I3 Damage level (fire)](llm_i3_fire.md)

## Settings

- Each request contained the prompt followed by a single photograph.
- Photographs were resized to 448 × 448 pixels.
- A JSON schema limited the output to a single label in the form `{"etiket": "<code>"}` (*etiket*: label).
- The reasoning effort was set to the lowest available level in all three models.

## Codes

| Task | Code | Class |
| --- | --- | --- |
| I1 | `deprem` | Earthquake |
| I1 | `sel` | Flood |
| I1 | `firtina` | Storm |
| I1 | `yangin` | Fire |
| I1 | `alakasiz` | Unrelated |
| I2 | `deprem_anlamli`, `sel_anlamli`, `firtina_anlamli`, `yangin_anlamli` | Assessable |
| I2 | `deprem_anlamsiz_fotolar`, `sel_anlamsiz_fotolar`, `firtina_anlamsiz_fotolar`, `yangin_anlamsiz_fotolar` | Not assessable |
| I3 | `1` | Undamaged / Negligible |
| I3 | `2` | Slight damage |
| I3 | `3` | Moderate damage |
| I3 | `4` | Heavy damage |
| I3 | `5` | Collapse / Imminent collapse (flood: Very heavy damage / Unusable) |
