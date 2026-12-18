---
type: explanation
description: "Вид компании ««Застава оружjе»» — ваниль 1.15.3, `company_zastava`"
project: vic3
audience: agent
source: vanilla
aliases: ["«Застава оружjе»", "Zastava oružje", "company_zastava"]
tags: [ваниль, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_zastava
paths: [.vanillaVIC3/common/company_types/00_companies_europe.txt]
---
# «Застава оружjе»

Вид компании · `company_zastava` · `common/company_types/00_companies_europe.txt:1552`

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/zastava.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_heavy.dds`
- **category**: `bureaucrat_owned`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_WESTERN_SERBIA`
- **building_types**: [[vanilla/Здания/Оружейные заводы|Оружейные заводы]], [[vanilla/Здания/Заводы боеприпасов|Заводы боеприпасов]]
- **extension_building_types**: [[vanilla/Здания/Артиллерийские заводы|Артиллерийские заводы]]
- **possible_prestige_goods**: `prestige_good_generic_small_arms`
- **prestige_goods_trigger**: скрипт, строки 1574–1579
- **potential**: скрипт, строки 1581–1583
- **attainable**: скрипт, строки 1585–1591
- **possible**: скрипт, строки 1593–1605
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы U#^m-unit-defense-mult|unit_defense_mult]] = `0.05`
  - [[vanilla/движок/Модификаторы U#^m-unit-recovery-rate-add|unit_recovery_rate_add]] = `0.05`
- **ai_will_do**: скрипт, строки 1612–1618
- **ai_construction_targets**: скрипт, строки 1620–1627
- **ai_weight**: скрипт, строки 1629–1631
