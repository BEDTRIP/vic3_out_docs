---
type: explanation
description: "Метод производства «Steamers» — Gates of Bosphorus 1.15.3, `pm_adriatic_expedition_transport_steamers`"
project: vic3
audience: agent
source: gates_of_bosphorus
aliases: ["Steamers", "pm_adriatic_expedition_transport_steamers"]
tags: [gates_of_bosphorus, метод-производства]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: pm_adriatic_expedition_transport_steamers
paths: [for addon/gatesofbosphorus/common/production_methods/gbbf_07_government_methods.txt]
---
# Steamers

Метод производства · `pm_adriatic_expedition_transport_steamers` · `common/production_methods/gbbf_07_government_methods.txt:69`

## Поля

- **texture**: `gfx/interface/icons/production_method_icons/torpedo_boats.dds`
- **unlocking_technologies**: [[vanilla/Технологии/Козловые краны|Козловые краны]]
- **country_modifiers**:
  - **workforce_scaled**:
    - `country_eqfm_expedition_presence_from_hub_growth_add` = `2`
    - `country_eqfm_expedition_organization_from_hub_growth_add` = `0.5`
- **building_modifiers**:
  - **workforce_scaled**:
    - [[vanilla/движок/Модификаторы G#^m-goods-input-steamers-add|goods_input_steamers_add]] = `2` → [[vanilla/Товары/Пароходы|Пароходы]]

## Ссылаются

- **Группы методов** (методы группы): [[gates_of_bosphorus/Группы методов/Anti-Piracy Mission Transportation|Anti-Piracy Mission Transportation]]
