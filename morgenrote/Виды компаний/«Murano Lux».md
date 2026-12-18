---
type: explanation
description: "Вид компании ««Murano Lux»» — Morgenröte 1.15.3, `company_compagnia_di_venezia_e_murano`"
project: vic3
audience: agent
source: morgenrote
aliases: ["«Murano Lux»", "Murano Lux", "company_compagnia_di_venezia_e_murano"]
tags: [Morgenröte, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_compagnia_di_venezia_e_murano
paths: [Morgenrote/common/company_types/mr_company_types.txt]
---
# «Murano Lux»

Вид компании · `company_compagnia_di_venezia_e_murano` · `common/company_types/mr_company_types.txt:2`

## Поля

- **icon**: `gfx/interface/icons/company_icons/company_cvm.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_light.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_VENETIA`
- **building_types**: [[vanilla/Здания/Стеклозаводы|Стеклозаводы]]
- **extension_building_types**: [[morgenrote/Здания/Академии искусств|Академии искусств]], [[vanilla/Здания/Порты|Порты]]
- **possible_prestige_goods**: `prestige_good_murano_glass`
- **potential**: скрипт, строки 24–26
- **attainable**: скрипт, строки 28–36
- **possible**: скрипт, строки 38–45
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы S#^m-state-trade-advantage-mult|state_trade_advantage_mult]] = `0.05`
  - [[vanilla/движок/Модификаторы C#^m-country-influence-mult|country_influence_mult]] = `0.1`
- **ai_will_do**: скрипт, строки 52–56
- **ai_construction_targets**: скрипт, строки 58–65
- **ai_weight**: скрипт, строки 67–69
