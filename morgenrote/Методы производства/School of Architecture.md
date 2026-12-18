---
type: explanation
description: "Метод производства «School of Architecture» — Morgenröte 1.15.3, `pm_artists_arts_academy_school`"
project: vic3
audience: agent
source: morgenrote
aliases: ["School of Architecture", "pm_artists_arts_academy_school"]
tags: [Morgenröte, метод-производства]
generated: "v3 graph objects; ручной раздел — «## Зачем в механике»"
key: pm_artists_arts_academy_school
paths: [Morgenrote/common/production_methods/mr_arts_artists_production_methods.txt]
---
# School of Architecture

Метод производства · `pm_artists_arts_academy_school` · `common/production_methods/mr_arts_artists_production_methods.txt:117`

## Поля

- **texture**: `gfx/interface/icons/production_method_icons/elgar_aa_art_school_pm.dds`
- **unlocking_technologies**: [[morgenrote/Технологии/Городское планирование|Городское планирование]]
- **timed_modifiers**: `pm_artist_artistic_confusion_modifier`
- **country_modifiers**:
  - **unscaled**:
    - `country_artists_decorative_can_promote_architect_boolean` = `yes`
- **building_modifiers**:
  - **workforce_scaled**:
    - [[vanilla/движок/Модификаторы G#^m-goods-input-paper-add|goods_input_paper_add]] = `6` → [[vanilla/Товары/Бумага|Бумага]]
    - [[vanilla/движок/Модификаторы G#^m-goods-input-tools-add|goods_input_tools_add]] = `6` → [[vanilla/Товары/Инструменты|Инструменты]]
    - [[vanilla/движок/Модификаторы G#^m-goods-output-fine-art-add|goods_output_fine_art_add]] = `3` → [[vanilla/Товары/Картины|Картины]]
- **ai_value**: `-1000`

## Ссылаются

- **Группы методов** (методы группы): [[morgenrote/Группы методов/Специализация Академии искусств|Специализация Академии искусств]]
