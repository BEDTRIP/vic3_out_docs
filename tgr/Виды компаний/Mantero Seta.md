---
type: explanation
description: "Вид компании «Mantero Seta» — TGR 1.15.3, `company_mantero_seta`"
project: vic3
audience: agent
source: tgr
aliases: ["Mantero Seta", "company_mantero_seta"]
tags: [TGR, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_mantero_seta
paths: [TheGreatRevision/common/company_types/TGR_TRADE_companies.txt]
replaces: "[[vanilla/Виды компаний/Mantero Seta]]"
---
# Mantero Seta

Вид компании · `company_mantero_seta` · `common/company_types/TGR_TRADE_companies.txt:700`

## Отличия от ваниль

- **icon**: `"gfx/interface/icons/company_icons/historical_company_icons/company_mantero_set…` → `"gfx/interface/icons/company_icons/historical_company_icons/ilva.dds"`
- **background**: `"gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_…` → `"gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_…`
- **preferred_headquarters**: изменено
- **building_types**: изменено
- **extension_building_types**: изменено
- **possible_prestige_goods**: изменено
- **potential**: изменено
- **attainable**: изменено
- **possible**: изменено
- **ai_will_do**: изменено
- **ai_construction_targets**: изменено
- **ai_weight**: изменено

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/ilva.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_heavy.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_PIEDMONT`
- **building_types**: [[vanilla/Здания/Виноградники|Виноградники]], [[vanilla/Здания/Свинцовые рудники|Свинцовые рудники]], [[vanilla/Здания/Угольные шахты|Угольные шахты]], [[vanilla/Здания/Серные рудники|Серные рудники]], [[vanilla/Здания/Железные дороги|Железные дороги]]
- **extension_building_types**: пусто
- **possible_prestige_goods**: `prestige_good_champagne`
- **potential**: пусто
- **attainable**: пусто
- **possible**: скрипт, строки 731–742
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы C#^m-country-prestige-mult|country_prestige_mult]] = `0.05`
  - [[vanilla/движок/Модификаторы B#^m-building-synthetics-plant-throughput-add|building_synthetics_plant_throughput_add]] = `0.1` → [[tgr/Здания/Заводы синтетики|Заводы синтетики]]
- **ai_will_do**: скрипт, строки 749–754
- **ai_construction_targets**: скрипт, строки 756–763
- **ai_weight**: скрипт, строки 765–767
