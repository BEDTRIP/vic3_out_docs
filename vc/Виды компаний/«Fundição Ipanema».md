---
type: explanation
description: "Вид компании ««Fundição Ipanema»» — VC 1.15.3, `company_fundicao_ipanema`"
project: vic3
audience: agent
source: vc
aliases: ["«Fundição Ipanema»", "Fundição Ipanema", "company_fundicao_ipanema"]
tags: [VC, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_fundicao_ipanema
paths: [VC/common/company_types/joi_companies.txt]
replaces: "[[vanilla/Виды компаний/«Fundição Ipanema»]]"
---
# «Fundição Ipanema»

Вид компании · `company_fundicao_ipanema` · `common/company_types/joi_companies.txt:8608`

## Отличия от ваниль

- **building_types**: изменено
- **potential**: изменено
- **possible**: изменено
- **prosperity_modifier**: изменено
- **ai_construction_targets**: изменено
- **category**: убрано
- **prestige_goods_trigger**: убрано

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/brazil_fundicao_ipanema.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_mining.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_SAO_PAULO`
- **building_types**: [[vc/Здания/Сталелитейные заводы|Сталелитейные заводы]], [[vc/Здания/Железные рудники|Железные рудники]], [[vc/Здания/Заводы боеприпасов|Заводы боеприпасов]]
- **extension_building_types**: [[vc/Здания/Угольные шахты|Угольные шахты]]
- **possible_prestige_goods**: `prestige_good_generic_steel`
- **potential**: скрипт, строки 8630–8634
- **attainable**: скрипт, строки 8636–8642
- **possible**: скрипт, строки 8644–8657
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы B#^m-building-steel-mill-throughput-add|building_steel_mill_throughput_add]] = `0.1` → [[vc/Здания/Сталелитейные заводы|Сталелитейные заводы]]
  - [[vanilla/движок/Модификаторы B#^m-building-arms-industry-throughput-add|building_arms_industry_throughput_add]] = `0.1` → [[vc/Здания/Оружейные заводы|Оружейные заводы]]
  - [[vanilla/движок/Модификаторы G#^m-goods-output-iron-mult|goods_output_iron_mult]] = `0.25` → [[vanilla/Товары/Железо|Железо]]
- **ai_will_do**: скрипт, строки 8665–8670
- **ai_construction_targets**: скрипт, строки 8672–8685
- **ai_weight**: скрипт, строки 8687–8689
