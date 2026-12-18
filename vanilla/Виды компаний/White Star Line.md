---
type: explanation
description: "Вид компании «White Star Line» — ваниль 1.15.3, `company_white_star_line`"
project: vic3
audience: agent
source: vanilla
aliases: ["White Star Line", "company_white_star_line"]
tags: [ваниль, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_white_star_line
paths: [.vanillaVIC3/common/company_types/00_companies_ep2.txt]
---
# White Star Line

Вид компании · `company_white_star_line` · `common/company_types/00_companies_ep2.txt:1212`

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/company_white_star_line.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_harbor_shipbuilding.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_LANCASHIRE`
- **building_types**: [[vanilla/Здания/Порты|Порты]]
- **extension_building_types**: [[vanilla/Здания/Верфи|Верфи]]
- **possible_prestige_goods**: `prestige_good_white_star_liners`
- **potential**: скрипт, строки 1232–1235
- **attainable**: скрипт, строки 1237–1243
- **possible**: скрипт, строки 1245–1256
- **ai_will_do**: скрипт, строки 1258–1265
- **ai_construction_targets**: скрипт, строки 1267–1274
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы S#^m-state-migration-pull-mult|state_migration_pull_mult]] = `0.1`
  - [[vanilla/движок/Модификаторы S#^m-state-trade-advantage-mult|state_trade_advantage_mult]] = `0.15`
- **ai_weight**: скрипт, строки 1281–1283
