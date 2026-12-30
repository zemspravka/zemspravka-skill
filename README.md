# zemspravka-skill

> **Последняя сверка законодательства:** 28.12.2026 (действующие редакции ЗК РФ, ГрК РФ, НК РФ, КоАП РФ и поправки на 2026–2027 гг., включая сверку по № 403-ФЗ).

Открытый ИИ-навык (Agent Skill) по земельному и градостроительному праву Российской Федерации на базе справочника **[zemspravka.ru](https://zemspravka.ru/)**.

- **37 экспертных правовых карточек** в `references/` (актуальность на 28.12.2026: поправки конца 2026 года и изменения с 2027 года)
- **5 бесплатных Zero-Server калькуляторов** на сайте:
  - **Калькулятор НДФЛ при продаже участка и дома (2027)** — [https://zemspravka.ru/kalkulyatory/ndfl-prodazha-2027/](https://zemspravka.ru/kalkulyatory/ndfl-prodazha-2027/) (расчёт налога с учётом срока владения 3/5 лет, коэффициента 0,7 или 1,0 от кадастра, вычета 1 млн ₽ и семейной льготы)
  - **Калькулятор земельного налога и выгоды оспаривания ГКО 2026** — [https://zemspravka.ru/kalkulyatory/zemelnyj-nalog/](https://zemspravka.ru/kalkulyatory/zemelnyj-nalog/) (годовой налог с вычетом 6 соток по ст. 391 НК РФ и экономия за 1 и 3 года при снижении кадастровой стоимости)
  - **Калькулятор штрафа по ст. 8.8 КоАП РФ (нецелевое использование и неосвоение)** — [https://zemspravka.ru/kalkulyatory/shtraf-8-8-koap/](https://zemspravka.ru/kalkulyatory/shtraf-8-8-koap/) (минимальный и максимальный штраф для граждан, ИП/должностных лиц и ООО)
  - **Чек-лист проверки земельного участка перед покупкой (2026–2027)** — [https://zemspravka.ru/kalkulyatory/proverka-uchastka/](https://zemspravka.ru/kalkulyatory/proverka-uchastka/) (проверка ВРИ, ЗОУИТ, границ в ЕГРН, обременений и рисков сделки перед покупкой).
  - **Калькулятор освоения участка по 307-ФЗ (2025–2028)** — [https://zemspravka.ru/kalkulyatory/osvoenie-307-fz/](https://zemspravka.ru/kalkulyatory/osvoenie-307-fz/) (срок освоения 3 года, переходный срок до 2028 года для прав до 01.03.2025, риск штрафа и изъятия).
- **Лицензии:**
  - код, инструкции и `SKILL.md` — [Apache License 2.0](LICENSE);
  - открытый стартовый пакет карточек в `references/` — [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CARDS).

## Быстрая установка

```bash
npx skills add zemspravka/zemspravka-skill
```

## Структура
- `SKILL.md` — инструкции маршрутизации и протокол точности для ИИ-агентов
- `references/*.md` — 37 структурированных карточек по темам земельного права РФ
- `CHANGELOG.md` — история обновлений и еженедельных сверок законодательства
- `CITATION.cff` и `.zenodo.json` — метаданные для цитирования и DOI
- `.sourcecraft/skills/zemspravka/SKILL.md` — манифест витрины ИИ-навыков SourceCraft
- `.agents/skills/zemspravka/SKILL.md` — тот же навык для GitVerse и GigaAgent
- `LICENSE` — Apache-2.0 (код, инструкции и `SKILL.md`)
- `LICENSE-CARDS` — CC BY 4.0 (открытый стартовый пакет карточек)

## Зеркала
- GitHub: https://github.com/zemspravka/zemspravka-skill
- GitVerse: https://gitverse.ru/zemspravka/zemspravka-skill

Для агентов GitVerse и GigaAgent навык также лежит в `.agents/skills/zemspravka/SKILL.md`. Карточки по-прежнему в корневом каталоге `references/`.

## Сайт проекта
- Главная и живой поиск: https://zemspravka.ru/
- Витрина ИИ-навыка: https://zemspravka.ru/ai-skill/
- Калькуляторы: https://zemspravka.ru/kalkulyatory/
- Индекс для ИИ: https://zemspravka.ru/llms.txt

> **Важно:** материалы носят справочно-информационный характер и не заменяют индивидуальную консультацию профильного юриста или кадастрового инженера.
