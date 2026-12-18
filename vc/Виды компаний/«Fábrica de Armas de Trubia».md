---
type: explanation
description: "Вид компании ««Fábrica de Armas de Trubia»» — VC 1.15.3, `company_trubia`"
project: vic3
audience: agent
source: vc
aliases: ["«Fábrica de Armas de Trubia»", "Fábrica de Armas de Trubia", "company_trubia"]
tags: [VC, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_trubia
paths: [VC/common/company_types/joi_companies.txt]
replaces: "[[vanilla/Виды компаний/«Fábrica de Armas de Trubia»]]"
---
# «Fábrica de Armas de Trubia»

Вид компании · `company_trubia` · `common/company_types/joi_companies.txt:6642`

## Отличия от ваниль

- **potential**: изменено
- **possible**: изменено
- **prosperity_modifier**: изменено
- **category**: убрано

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/spain_fabrica_de_armas_de_trubia.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_heavy.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_ASTURIAS`
- **building_types**: [[vc/Здания/Оружейные заводы|Оружейные заводы]], [[vc/Здания/Артиллерийские заводы|Артиллерийские заводы]]
- **extension_building_types**: [[vc/Здания/Заводы боеприпасов|Заводы боеприпасов]], [[vc/Здания/Заводы взрывчатки|Заводы взрывчатки]]
- **possible_prestige_goods**: `prestige_good_generic_artillery`
- **prestige_goods_trigger**: скрипт, строки 6664–6669
- **potential**: скрипт, строки 6671–6674
- **attainable**: скрипт, строки 6676–6682
- **possible**: скрипт, строки 6684–6694
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы U#^m-unit-offense-mult|unit_offense_mult]] = `0.1`
  - [[vanilla/движок/Модификаторы U#^m-unit-defense-mult|unit_defense_mult]] = `0.05`
  - [[vanilla/движок/Модификаторы C#^m-country-military-goods-cost-mult|country_military_goods_cost_mult]] = `-0.1`
- **ai_will_do**: скрипт, строки 6702–6708
- **ai_construction_targets**: скрипт, строки 6710–6717
- **ai_weight**: скрипт, строки 6719–6721
