---
type: explanation
description: "Метод производства «Standard Manpower» — Gates of Bosphorus 1.15.3, `pm_adriatic_expedition_base`"
project: vic3
audience: agent
source: gates_of_bosphorus
aliases: ["Standard Manpower", "pm_adriatic_expedition_base"]
tags: [gates_of_bosphorus, метод-производства]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: pm_adriatic_expedition_base
paths: [for addon/gatesofbosphorus/common/production_methods/gbbf_07_government_methods.txt]
---
# Standard Manpower

Метод производства · `pm_adriatic_expedition_base` · `common/production_methods/gbbf_07_government_methods.txt:2`

## Поля

- **texture**: `gfx/interface/icons/production_method_icons/military_shipbuilding_wooden.dds`
- **country_modifiers**:
  - **workforce_scaled**:
    - `country_eqfm_expedition_presence_from_hub_growth_add` = `0.5`
    - `country_eqfm_expedition_organization_from_hub_growth_add` = `0.25`
- **building_modifiers**:
  - **level_scaled**:
    - [[vanilla/движок/Модификаторы B#^m-building-employment-officers-add|building_employment_officers_add]] = `10` → [[vanilla/Население/Типы/Офицеры|Офицеры]]
    - [[vanilla/движок/Модификаторы B#^m-building-employment-clerks-add|building_employment_clerks_add]] = `10` → [[vanilla/Население/Типы/Служащие|Служащие]]
    - [[vanilla/движок/Модификаторы B#^m-building-employment-laborers-add|building_employment_laborers_add]] = `80` → [[vanilla/Население/Типы/Рабочие|Рабочие]]
  - **workforce_scaled**:
    - [[vanilla/движок/Модификаторы G#^m-goods-input-paper-add|goods_input_paper_add]] = `1` → [[vanilla/Товары/Бумага|Бумага]]
    - [[vanilla/движок/Модификаторы G#^m-goods-input-groceries-add|goods_input_groceries_add]] = `5` → [[vanilla/Товары/Продукты|Продукты]]

## Ссылаются

- **Группы методов** (методы группы): [[gates_of_bosphorus/Группы методов/Anti-Piracy Mission Administration|Anti-Piracy Mission Administration]]
