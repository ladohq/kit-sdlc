# Отчёт о ките: sdlc 0.9.0

- Дата: 2026-12-10
- Кит: корень рабочей копии прогона `improve/sdlc-9` (путь дан задачей), `kit.yaml`: name `sdlc`, version `0.9.0`
- Коммит: 6d963a2
- Оценил: critic kit-builder (слои a и b)
- Режим: переоценка, раунд 2 — изменение `git diff 3082cd4` (коммит, который оценивал раунд 1) по kit.yaml, README.md, BLUEPRINT.md, agents, flows, skills; раунд 1 — против `assessment`, `git diff b3444a2`
- Проходы: в раунде 2 проходов нет (`kit-rubric`, «Rounds and verdict»): каждая находка раунда 1 отмечена RESOLVED / STILL OPEN по файлам, вырезанные правила проверены по диффу, новые находки искались только уровня high в изменённом тексте — не найдено. Раунд 1: три независимых суб-агента по изменению b3444a2..3082cd4; отброшено 4 находки одного прохода, 1 оставлена как подтверждённая.

## Итог

Версия 0.9.0 готова. Она делает то, что вы просили. Все агенты пишут вам простыми словами, без внутренних номеров, так чтобы карточку можно было решить, не открывая документов. Подробности уходят в приложенный документ, а вы всегда можете спросить больше. Супервизор пересказывает вам вопросы работников и ошибки команд, а не пересылает их как есть. Замысел и итог ревью начинаются с нескольких простых строк. Номера остаются ниже — их используют агенты. Вопросы у одобрения замысла и слияния переписаны по-человечески и говорят, что сделает ваше «да». Жёсткого предела строк нет, как вы решили.

Все 17 замечаний полной оценки и все 8 замечаний первого раунда исправлены; проверка формата чистая, поток совпадает с планом.

Исправить в первую очередь: ничего.

Остальная часть отчёта — подробности за этим итогом: находки — кандидаты на обсуждение, не оценка «прошёл/не прошёл».

## Карточка

| Слой | Результат |
|---|---|
| a. `lado kits check` | OK; 0 предупреждений |
| a. Бюджет | жёлтый; рабочих ролей 4, слов у аналитика 830 (оба обоснованы в разделе 4 BLUEPRINT) |
| a. Потоки | 1 нарисован; совпадает со скелетом BLUEPRINT |
| b. Рубрика | 0 открытых находок; 8 находок раунда 1 — RESOLVED; 17 находок `assessment` — RESOLVED в раунде 1 |
| Охват | раунд 2: изменение после раунда 1 (6 файлов кита и BLUEPRINT.md), без проходов |
| Раунд | 2 и далее (только изменение, только находки high) |

Счёт касается только того, что названо в строке «Охват»: счёт переоценки и счёт полной оценки несравнимы.

### `lado kits check .`

```
sdlc: OK (4 agents, 10 skills, 2 packs and 1 flows)
read-only roles: reviewer
expects skills: tracker
expects commands: git, openspec
```

Expects: `expects skills: tracker`, `expects commands: git, openspec`.

Read-only: `read-only roles: reviewer`; `dependencies.lado: ">=0.42"`.

### Скрипт бюджета (код выхода 0)

```
# Complexity budget: sdlc 0.9.0

| Measure | Where | Value | Green / yellow up to | Zone |
|---|---|---|---|---|
| Worker roles (not supervisor) | kit | 4 | 3 / 5 | yellow |
| Work steps in a flow | flows/task.yaml | 4 | 5 / 8 | green |
| Gates in a flow | flows/task.yaml | 2 | 2 / 3 | green |
| Words in a role prompt | agents/analyst.md | 830 | 800 / 1500 | yellow |
| Words in a role prompt | agents/developer.md | 705 | 800 / 1500 | green |
| Words in a role prompt | agents/integrator.md | 711 | 800 / 1500 | green |
| Words in a role prompt | agents/reviewer.md | 511 | 800 / 1500 | green |
| Words in the lead's prompt | agents/supervisor.md | 898 | 1000 / 1500 | green |
| Own skills | kit | 4 | 5 / 10 | green |
| MCP servers | kit | 0 | 2 / 4 | green |

## Similar paragraphs (one rule, one place; 55% similar or more)

none

Overall: yellow
```

### Потоки

![task](sdlc-0.9.0-2026-12-10/task.svg)

```
same as the plan in BLUEPRINT.md
```
(код выхода 0)

## Находки

Раунд 2: новых находок уровня high в изменённом тексте нет; ниже по каждому критерию — что проверено в изменении.

### 0. Требования

R14 выполнен без лишнего: запрет на коды — там, где его ставит R14, плюс простые строки документов (`sdlc-settings:71` «notes, tracker comments, and the plain lines that head the documents they decide on.»); ниже номера остаются для агентов (`:79-80`). R11 — `>=0.42`, как в `kit.yaml`.

### 1. Границы ролей

Без находок: супервизор пишет только артефакт (`supervisor.md:46` «else one you write yourself (`write_artifact`) from the worker's»), не код.

### 2. Передача между шагами

Без находок: у вложения к карточке всегда есть источник (документ работника или артефакт супервизора).

### 3. Готовность и исходы

Без находок: итог ревью говорит «stays open with its risk and whether the human must decide it» (`review-loop:152`), как и записка `converged`.

### 4. Независимая проверка

Без находок: ворота показывают `design` и `ledger`; итог ревью несёт ссылку на pull request.

### 5. Противоречия

Без находок: номера AC и ID журнала теперь ниже простых строк и правилу не противоречат (`analyst.md:85` «recommendation, or "none". Below them, for the agents:»); счёт строк убран (`sdlc-settings:63` «in a few plain lines», `supervisor.md:51` «on the card, a few»).

### 6. Дублирование

Без находок: «что решить человеку» в `design` — только «Questions for the human»; «history, logs, evidence» — одно место в `sdlc-settings`.

### 7. Когда звать человека

Без находок: у предела кругов карточка говорит «how many review rounds are left» (`supervisor.md:59-60`).

### 8. Петли на повторном визите

Без находок: журнал на каждом визите начинается с простых строк (`reviewer.md:50` «it with a few plain lines for the human (`sdlc-settings`): where the review stands and»).

### 9. Краткость и «почему»

Без находок: жёлтая мера аналитика (830) обоснована в разделе 4 BLUEPRINT.

### 10. Описания скиллов

Без находок: скиллы не менялись, кроме текста `sdlc-settings` и `review-loop`.

### 11. Нейтральность к провайдеру

Без находок: в изменении нет имён одного CLI.

### 12. Безопасность и рамки

Без находок: вопрос `merge_ok` называет, что сделает «да» (`task.yaml:105-107`: «the project's specs are updated in the pull request, the latest target branch is brought in, the pull request is merged, and the task is updated as the project's settings say»).

## Известные дыры

| Известная дыра | Находка или как кит с ней справляется |
|---|---|
| 1. Красная проверка без учёта внешней причины | изменением не затронуто: `engineering-rules` «A red check»; вывод внешнего сбоя — в приложении, «written as above» |
| 2. Работа вне потока, слияние без ворот | слияние только после `merge_ok` |
| 3. Путь вне рабочей копии прогона | изменение путей не добавляет |
| 4. Вердикт без порога серьёзности | без изменений: «the last round found no blocker and no confirmed important finding» |
| 5. Зависимый скилл пишет или спрашивает там, где роли нельзя | без изменений: форма «Q1» `grilling` отменена; вопрос ревьюера у предела — через супервизора |
| 6. Команды не в ладу с `expects.commands` | без изменений: `git`, `openspec`; `>=0.42` |
| 7. Роли только для чтения не в ладу с делом | без изменений: `read-only roles: reviewer`; ревьюер пишет только артефакт `ledger`; `>=0.42` ≥ 0.34 |

## Не прослежено

Ничего: R14 называет все изменённые места; поток совпадает со скелетом (`same as the plan in BLUEPRINT.md`).

## Прежние находки

Раунд 1 (8 находок):

- V5.1 — RESOLVED: `sdlc-settings:71` «notes, tracker comments, and the plain lines that head the documents they decide on.»; `:79` «Below a document's plain lines, its»; `analyst.md:85` AC-1 теперь «for the agents».
- V2.1 — RESOLVED: `supervisor.md:46` «already holds them, else one you write yourself (`write_artifact`) from the worker's»; для вывода команды — «written as above».
- V5.2 — RESOLVED: `sdlc-settings:63` «- A question about a defect or a problem says on the card, in a few plain lines, what»; `supervisor.md:51` «on the card, a few».
- V12.1 — RESOLVED: `task.yaml:106` «latest target branch is brought in, the pull request is merged, and the task is».
- V7.1 — RESOLVED: `supervisor.md:60` «rounds are left, and `continue` (one more review visit) when it is being fixed, or».
- V8.1 — RESOLVED: `reviewer.md:50` — простые строки сверху журнала на каждом визите; при `converged` их заменяют строки итогового отчёта.
- V3.1 — RESOLVED: `review-loop:152` «stays open with its risk and whether the human must decide it, and the pull request's»; R14 — то же.
- V6.1 — RESOLVED: простые строки `design` больше не перечисляют решения (сразу за ними — «Questions for the human»); `sdlc-settings:63-66` без второго предложения о приложении.

Полная оценка (`assessment`, 17 находок): все RESOLVED в раунде 1 (F7.1–F7.8, F2.1, F2.2, F5.1, F6.1, F9.1–F9.3, F4.1, F0.1); изменение раунда 2 их не откатило — правило в `sdlc-settings:71-81`, пересказ супервизора `supervisor.md:44-61`, простые строки `analyst.md:83-85` и `reviewer.md:49-52`, ссылка на pull request `review-loop:152-153`.

## Вырезанные правила

Дифф 3082cd4..6d963a2:

| Вырезанное правило (файл:строка на 3082cd4) | Где оно теперь |
|---|---|
| `agents/analyst.md:85-86` простые строки, «what the human must decide» | `analyst.md:83-85` — простые строки, затем «Questions for the human» в части для человека |
| `agents/analyst.md:93` «Questions for the human: each one left open, with your recommendation, or "none"» | `analyst.md:84-85` |
| `agents/analyst.md:95-96` «then, for the agents, each file of the change in full…» | `analyst.md` последний пункт «each file of the change in full under its path, and the names of the mock-ups.» под «Below them, for the agents» |
| `agents/reviewer.md:52-53` «the closing report, whose plain lines for the human head the ledger» | `reviewer.md:49-52` «when you report `converged`, the closing report's lines (`review-loop`) take their place» |
| `agents/supervisor.md:45` «the worker's ids and evidence stay in its artifact, attached» | `supervisor.md:45-47` (своё вложение, когда у работника нет) |
| `flows/task.yaml:105-106` «the change is merged and the task is updated in the tracker» | `task.yaml:105-107` (уточнено) |
| `skills/review-loop/SKILL.md:152` «why that is acceptable» | заменено намеренно (V3.1): «with its risk and whether the human must decide it» |
| `skills/sdlc-settings/SKILL.md:66` «Its history, logs and evidence go into an attached artifact.» | `sdlc-settings:77-79` «history, logs, evidence and your own findings go into the artifact you attach» |
| `skills/sdlc-settings/SKILL.md:72` «artifacts meant for them» в охвате правила | сужено намеренно (V5.1, R14): «the plain lines that head the documents they decide on»; язык документов для человека — по-прежнему `sdlc-settings:42-43` |

## Бэклог

Нет.

## Вопросы человеку

Нет.
