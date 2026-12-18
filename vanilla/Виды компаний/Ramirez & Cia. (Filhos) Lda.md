---
type: explanation
description: "Вид компании «Ramirez & Cia. (Filhos) Lda» — ваниль 1.15.3, `company_ramirez`"
project: vic3
audience: agent
source: vanilla
aliases: ["Ramirez & Cia. (Filhos) Lda", "company_ramirez"]
tags: [ваниль, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_ramirez
paths: [.vanillaVIC3/common/company_types/00_companies_ep2.txt]
---
# Ramirez & Cia. (Filhos) Lda

Вид компании · `company_ramirez` · `common/company_types/00_companies_ep2.txt:544`

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/company_ramirez.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_light.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_ALENTEJO`
- **building_types**: [[vanilla/Здания/Пищевые производства|Пищевые производства]], [[vanilla/Здания/Рыболовные верфи|Рыболовные верфи]]
- **extension_building_types**: [[vanilla/Здания/Китобойные станции|Китобойные станции]], [[vanilla/Здания/Порты|Порты]]
- **possible_prestige_goods**: `prestige_good_generic_groceries`
- **prestige_goods_trigger**: скрипт, строки 566–571
- **potential**: скрипт, строки 573–576
- **attainable**: скрипт, строки 578–586
- **possible**: скрипт, строки 588–603
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы C#^m-country-production-tech-spread-mult|country_production_tech_spread_mult]] = `0.1`
  - [[vanilla/движок/Модификаторы S#^m-state-trade-advantage-mult|state_trade_advantage_mult]] = `0.05`
- **ai_will_do**: скрипт, строки 610–614
- **ai_construction_targets**: скрипт, строки 616–629
- **ai_weight**: скрипт, строки 631–633
