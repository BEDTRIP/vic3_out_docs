---
type: explanation
description: "Метод производства «Increased Manpower» — Gates of Bosphorus 1.15.3, `pm_adriatic_expedition_boosted`"
project: vic3
audience: agent
source: gates_of_bosphorus
aliases: ["Increased Manpower", "pm_adriatic_expedition_boosted"]
tags: [gates_of_bosphorus, метод-производства]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: pm_adriatic_expedition_boosted
paths: [for addon/gatesofbosphorus/common/production_methods/gbbf_07_government_methods.txt]
---
# Increased Manpower

Метод производства · `pm_adriatic_expedition_boosted` · `common/production_methods/gbbf_07_government_methods.txt:25`

## Поля

- **texture**: `gfx/interface/icons/production_method_icons/military_shipbuilding_wooden_2.dds`
- **unlocking_technologies**: [[vanilla/Технологии/Власть кошелька|Власть кошелька]]
- **country_modifiers**:
  - **workforce_scaled**:
    - `country_eqfm_expedition_presence_from_hub_growth_add` = `1`
    - `country_eqfm_expedition_organization_from_hub_growth_add` = `0.5`
- **building_modifiers**:
  - **level_scaled**:
    - [[vanilla/движок/Модификаторы B#^m-building-employment-officers-add|building_employment_officers_add]] = `25` → [[vanilla/Население/Типы/Офицеры|Офицеры]]
    - [[vanilla/движок/Модификаторы B#^m-building-employment-clerks-add|building_employment_clerks_add]] = `25` → [[vanilla/Население/Типы/Служащие|Служащие]]
    - [[vanilla/движок/Модификаторы B#^m-building-employment-laborers-add|building_employment_laborers_add]] = `200` → [[vanilla/Население/Типы/Рабочие|Рабочие]]
  - **workforce_scaled**:
    - [[vanilla/движок/Модификаторы G#^m-goods-input-paper-add|goods_input_paper_add]] = `5` → [[vanilla/Товары/Бумага|Бумага]]
    - [[vanilla/движок/Модификаторы G#^m-goods-input-groceries-add|goods_input_groceries_add]] = `10` → [[vanilla/Товары/Продукты|Продукты]]

## Ссылаются

- **Группы методов** (методы группы): [[gates_of_bosphorus/Группы методов/Anti-Piracy Mission Administration|Anti-Piracy Mission Administration]]
