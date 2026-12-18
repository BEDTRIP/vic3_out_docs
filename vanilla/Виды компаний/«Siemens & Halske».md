---
type: explanation
description: "Вид компании ««Siemens & Halske»» — ваниль 1.15.3, `company_siemens_and_halske`"
project: vic3
audience: agent
source: vanilla
aliases: ["«Siemens & Halske»", "Siemens & Halske", "company_siemens_and_halske"]
tags: [ваниль, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_siemens_and_halske
paths: [.vanillaVIC3/common/company_types/00_companies_germany.txt]
---
# «Siemens & Halske»

Вид компании · `company_siemens_and_halske` · `common/company_types/00_companies_germany.txt:298`

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/german_siemens_halske.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_heavy.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_BRANDENBURG`
- **building_types**: [[vanilla/Здания/Электрозаводы|Электрозаводы]]
- **extension_building_types**: [[vanilla/Здания/Моторные заводы|Моторные заводы]], [[vanilla/Здания/Железные дороги|Железные дороги]]
- **potential**: скрипт, строки 315–317
- **attainable**: скрипт, строки 319–325
- **possible**: скрипт, строки 327–339
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы B#^m-building-power-plant-throughput-add|building_power_plant_throughput_add]] = `0.15` → [[vanilla/Здания/Электростанции|Электростанции]]
- **ai_will_do**: скрипт, строки 345–351
- **ai_construction_targets**: скрипт, строки 353–360
- **ai_weight**: скрипт, строки 362–364
