---
type: explanation
description: "Вид компании «Companhia União Fabril» — ваниль 1.15.3, `company_uniao_fabril`"
project: vic3
audience: agent
source: vanilla
aliases: ["Companhia União Fabril", "company_uniao_fabril"]
tags: [ваниль, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_uniao_fabril
paths: [.vanillaVIC3/common/company_types/00_companies_ip4.txt]
---
# Companhia União Fabril

Вид компании · `company_uniao_fabril` · `common/company_types/00_companies_ip4.txt:537`

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/company_companhia_uniao_fabril.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_manufacturing_heavy.dds`
- **flavored_company**: `yes`
- **building_types**: [[vanilla/Здания/Заводы удобрений|Заводы удобрений]], [[vanilla/Здания/Пшеничные поля|Пшеничные поля]], [[vanilla/Здания/Табачные плантации|Табачные плантации]]
- **extension_building_types**: [[vanilla/Здания/Текстильные фабрики|Текстильные фабрики]], [[vanilla/Здания/Порты|Порты]], [[vanilla/Здания/Верфи|Верфи]], [[vanilla/Здания/Пищевые производства|Пищевые производства]]
- **possible_prestige_goods**: `prestige_good_generic_fertilizer`
- **prestige_goods_trigger**: скрипт, строки 560–565
- **potential**: скрипт, строки 567–570
- **attainable**: скрипт, строки 572–580
- **possible**: скрипт, строки 582–598
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы C#^m-country-production-tech-research-speed-mult|country_production_tech_research_speed_mult]] = `0.1`
  - [[vanilla/движок/Модификаторы S#^m-state-radicals-from-political-movements-mult|state_radicals_from_political_movements_mult]] = `-0.05`
- **ai_will_do**: скрипт, строки 605–612
- **ai_construction_targets**: скрипт, строки 614–642
- **ai_weight**: скрипт, строки 644–646
