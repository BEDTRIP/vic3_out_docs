---
type: explanation
description: "Вид компании ««Chr. Hansen»» — ваниль 1.15.3, `company_chr_hansens`"
project: vic3
audience: agent
source: vanilla
aliases: ["«Chr. Hansen»", "Chr. Hansen", "company_chr_hansens"]
tags: [ваниль, вид-компании]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: company_chr_hansens
paths: [.vanillaVIC3/common/company_types/00_companies_europe.txt]
---
# «Chr. Hansen»

Вид компании · `company_chr_hansens` · `common/company_types/00_companies_europe.txt:1635`

## Поля

- **icon**: `gfx/interface/icons/company_icons/historical_company_icons/denmark_chr_hansens_teknisk_kemiske_laboratorium.dds`
- **background**: `gfx/interface/icons/company_icons/company_backgrounds/comp_illu_farm_rye.dds`
- **flavored_company**: `yes`
- **preferred_headquarters**: `STATE_ZEALAND`
- **building_types**: [[vanilla/Здания/Пищевые производства|Пищевые производства]], [[vanilla/Здания/Заводы удобрений|Заводы удобрений]]
- **extension_building_types**: [[vanilla/Здания/Заводы синтетики|Заводы синтетики]]
- **possible_prestige_goods**: `prestige_good_generic_groceries`
- **prestige_goods_trigger**: скрипт, строки 1656–1661
- **potential**: скрипт, строки 1663–1665
- **attainable**: скрипт, строки 1667–1673
- **possible**: скрипт, строки 1675–1687
- **prosperity_modifier**:
  - [[vanilla/движок/Модификаторы B#^m-building-livestock-ranch-throughput-add|building_livestock_ranch_throughput_add]] = `0.1` → [[vanilla/Здания/Животноводческие фермы|Животноводческие фермы]]
  - [[vanilla/движок/Модификаторы B#^m-building-fishing-wharf-throughput-add|building_fishing_wharf_throughput_add]] = `0.1` → [[vanilla/Здания/Рыболовные верфи|Рыболовные верфи]]
- **ai_will_do**: скрипт, строки 1694–1699
- **ai_construction_targets**: скрипт, строки 1701–1714
- **ai_weight**: скрипт, строки 1716–1718
