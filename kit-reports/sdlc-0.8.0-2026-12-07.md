# Отчёт о ките: sdlc 0.8.0

- Дата: 2026-12-07
- Кит: worktree рана `improve/sdlc-8` (корень репозитория), путь дан задачей
- Коммит: c629ae2 (визит 1 шага `evaluate`)
- Оценил: критик kit-builder (слои a и b)
- Режим: повторная оценка.
  - Сравнивается с `kit-reports/sdlc-0.7.0-2026-12-07.md` (артефакт `assessment`), планом (`plan`) и `build-report`.
  - База — коммит из плана, 9a536a9. Изменение — `git diff 9a536a9 -- kit.yaml README.md BLUEPRINT.md agents flows skills`: 6 файлов (`BLUEPRINT.md`, `agents/analyst.md`, `agents/supervisor.md`, `flows/task.yaml`, `kit.yaml`, `skills/sdlc-settings/SKILL.md`), включая блупринт из `triage` (5e12b26).
- Проходы:
  - Три независимых суб-агента по изменённому тексту и его окрестностям, у каждого свой вход: 1 — `analyst.md` и `supervisor.md`; 2 — `flows/task.yaml` по состояниям; 3 — `sdlc-settings` «Talking to the human», затем grilling и brainstorming, затем R14. Окрестности: кто ждёт ответа на вопрос (developer, reviewer, integrator), гейт `design_ok`, описание артефакта `design` у аналитика.
  - Проверку вырезанных правил критик сделал сам по `git diff --word-diff` и таблице автора.
  - Блокирующих находок нет, поэтому критик сделал полный проход по шести файлам изменения целиком (правило 5 «Re-evaluation»). Новых находок он не дал. Части этих файлов, которые изменение не тронуло, полностью оценены утром в `assessment`.
  - Одиночных отброшено: 1 (в условии готовности `design` «dismissed» стоит только в скобках; скобки его покрывают). Оставлено как подтверждённые: 2 (N5.2; строки трассировки — в «Не прослежено»).

Находки — это кандидаты, которые взвешивает человек, а не оценка «прошёл / не прошёл».

## Карточка

| Слой | Результат |
|---|---|
| a. `lado kits check` | OK; 0 предупреждений |
| a. Бюджет | жёлтый; Worker roles = 4 (обосновано в блупринте: R12, R4); analyst 799 из 800 |
| a. Флоу | 1 нарисован; совпадает со скелетом блупринта |
| b. Рубрика | 7 новых находок (0 high, 6 medium, 1 low); F5.1, F7.1, F3.1 из `assessment` закрыты; 6 из 12 критериев без находок |
| Охват | повторная оценка изменённого текста, с полным проходом по 6 файлам изменения |
| Правило остановки | не выполнено: 0 high, 6 medium. Это совет на гейт релиза, а не блок |

Счёт относится только к тому, что названо в строке «Охват»: счёт повторной оценки и счёт полной оценки сравнивать нельзя.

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
# Complexity budget: sdlc 0.8.0

| Measure | Where | Value | Green / yellow up to | Zone |
|---|---|---|---|---|
| Worker roles (not supervisor) | kit | 4 | 3 / 5 | yellow |
| Work steps in a flow | flows/task.yaml | 4 | 5 / 8 | green |
| Gates in a flow | flows/task.yaml | 2 | 2 / 3 | green |
| Words in a role prompt | agents/analyst.md | 799 | 800 / 1500 | green |
| Words in a role prompt | agents/developer.md | 693 | 800 / 1500 | green |
| Words in a role prompt | agents/integrator.md | 711 | 800 / 1500 | green |
| Words in a role prompt | agents/reviewer.md | 463 | 800 / 1500 | green |
| Words in the lead's prompt | agents/supervisor.md | 770 | 1000 / 1500 | green |
| Own skills | kit | 4 | 5 / 10 | green |
| MCP servers | kit | 0 | 2 / 4 | green |

## Similar paragraphs (one rule, one place; 55% similar or more)

none

Overall: yellow
```

### Флоу

![task](sdlc-0.8.0-2026-12-07/task.svg)

```
same as the plan in BLUEPRINT.md (exit status 0)
```

## Исправить в первую очередь

Все находки ниже вытекают из одного решения `triage`: пропущенный вопрос остаётся открытым и идёт на ближайший гейт. Это правило сейчас доведено до конца только для аналитика на пути `ready`.

1. Супервизор: что ответить воркеру, чей вопрос человек пропустил; сейчас воркер ждёт без срока (N7.1).
2. `design_ok` и `build`: что значит одобрение для вопросов, оставшихся открытыми в `design` (N7.2).
3. Аналитик: раздел «Questions for the human» — в списке содержимого `design` (N2.1).
4. Аналитик: как вести вопросы, зависящие от пропущенного (N5.1).
5. `design` → `dropped`: что делать с пропущенным предложением бросить задачу или вопросом о статусе (N3.1).

## Находки

Только в изменённом тексте и его окрестностях. Ид новых находок начинаются с «N», чтобы не путать их с F-находками `assessment`.

### 1. Границы ролей

Без находок. Изменение не двигает права: аналитик спрашивает человека напрямую, остальные воркеры — через супервизора («A worker that reaches the human through the supervisor still asks the supervisor», `skills/sdlc-settings/SKILL.md:47-48`).

### 2. Передачи между шагами

- **N2.1** [medium] `agents/analyst.md:89-91` (state `design`)
  > - Decisions for the record;
  > then each file of the change in full under its path, and the names of the mock-ups.
  `flows/task.yaml:25` («stands with your recommendation under "Questions for the human" in `design`, as») и `skills/sdlc-settings/SKILL.md:52` отправляют пропущенные вопросы в раздел `design` «Questions for the human». В списке, по которому роль пишет `design`, такого раздела нет. Где он окажется, на каком языке и будет ли он вообще, когда пропусков нет, решает каждый ран по-своему. На `design_ok` человек может его не найти.
  Fix: после «- Decisions for the record;» — «- Questions for the human: each skipped or dismissed one with your recommendation, or "none";». Слова на это — из указателя в `task.yaml` (N6.1), чтобы аналитик не вырос сверх 800. Passes: 3/3.

### 3. Готовность и исходы

- **N3.1** [medium] `flows/task.yaml:30-34` (state `design`)
  > engineering decisions you took for the record. Report `dropped` only when the human
  > agreed the task is no longer wanted; `design` then says why, and nothing new is
  Правило пропуска («carry it … into the next gate's questions») не работает на пути к `dropped`.
  - Человек пропустил предложение бросить задачу: `dropped` нельзя (нет согласия), решать самому нельзя, спрашивать снова нельзя, а `ready` требует целиком написанного и провалидированного изменения, которое аналитик сам предлагает не делать.
  - Человек согласился бросить, но пропустил вопрос о статусе (`:32-34`): после `dropped` гейта нет, вопрос теряется, задача молча остаётся «in progress», а супервизор на `dropped` сообщает только «why, from the run's `design`» (`agents/supervisor.md:68`).
  Fix: в `do` — «A skipped proposal to drop is asked again: the design cannot go on without it. A skipped status question leaves the status as it is, and `design` says so.» Passes: 3/3 (проходы 1 и 3 — low, только про статус; проход 2 — medium, вместе с предложением бросить; взят medium).

### 4. Независимая проверка

Без находок. `design_ok` по-прежнему читает `design`, где теперь стоят открытые вопросы. Что значит одобрение для них — это N7.2.

### 5. Противоречия

- **N5.1** [medium] `skills/sdlc-settings/SKILL.md:51-52` (state `design`)
  > agree. Neither decide it yourself nor ask it again; carry it with your recommendation
  > into the next gate's questions (the analyst: "Questions for the human" in `design`,
  Аналитик ведёт раунды по grilling: «A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.» (`grilling/SKILL.md:18`). Пропущенный вопрос открыт навсегда, поэтому ветка под ним не может начаться. При этом `design` должен закончиться провалидированным изменением. Один аналитик пишет изменение по своей рекомендации (то есть решает сам), другой оставляет дыру, третий не задаёт зависимых вопросов вовсе. Отмена в `agents/analyst.md:54` касается только формы раунда («grilling's numbered list»), а не порядка.
  Fix: в пункте `sdlc-settings` или у аналитика — «write the change to your recommendation, marked open, and take it as the premise of the questions that depend on it, saying so in their `details`». Passes: 3/3 (проход 2 — low, проходы 1 и 3 — medium; взят medium и критерий 5).

- **N5.2** [medium] `skills/review-loop/SKILL.md:121` (state `review`)
  > whether to go on without the external round, and do as they say (a skip counts as run:
  После изменения «Skip» — кнопка, которая значит «нет ответа, не согласие» («Skip closes the card, it does not agree», `skills/sdlc-settings/SKILL.md:50`). `review-loop` называет тем же словом разрешение человека обойтись без внешнего раунда: «An external round the human allowed you to skip counts as run» (`:133`). Если супервизор передаст ревьюеру «skipped» на вопрос «идти ли без внешнего раунда», ревьюер может прочитать это как разрешение и сообщить `converged` без раунда, которого человек не разрешал. Сама строка не изменилась, но её смысл поменялся из-за изменения, поэтому это находка, а не «Пропущено ранее».
  Fix: в `review-loop` (`:121`, `:133`) — «leave out» вместо «skip»: «an external round the human allowed you to leave out counts as run». Passes: 1/3, confirmed (обе цитаты найдены `grep -nF`; слово «skip» с новым смыслом стоит в `sdlc-settings:50`).

### 6. Дублирование

- **N6.1** [low] `agents/supervisor.md:43`, `flows/task.yaml:24-26`
  > you can. A question only the human can answer goes to them by card, one `ask_human`
  Правило «one call per question» стоит в `skills/sdlc-settings/SKILL.md:44`, и обе роли следуют этому скилу. Супервизор повторяет его, а `do` шага `design` пересказывает, куда аналитик кладёт пропущенный вопрос, хотя это уже сказано в `sdlc-settings:52`. Копии могут разойтись. Строка аналитика `:52-54` оправдана: она отменяет форматы brainstorming и grilling.
  Fix: убрать «one `ask_human` per question» из супервизора; в `task.yaml` оставить «Done when every question you asked is answered or skipped (`sdlc-settings`)», а раздел назвать у аналитика (N2.1). Passes: 2/3.

### 7. Когда звать человека

- **N7.1** [medium] `agents/supervisor.md:43-45`
  > you can. A question only the human can answer goes to them by card, one `ask_human`
  > per question, whole, with the worker's context and your recommendation; send their
  > answers back to the worker.
  Пропущенный вопрос воркера не имеет ответа, который можно «send back». Разработчик ждёт («for the answer.», `agents/developer.md:41`), ревьюер тоже («Wait for the human's answer and record it in the ledger.», `agents/reviewer.md:45`). Новое правило отправляет пропуск «into the next gate's questions», но место для этого названо только для аналитика. Своих вопросов к гейту у супервизора нет, `merge_ok` читает только `ledger`, а у `merge` гейта после нет. Воркер ждёт посреди шага, пока супервизор что-нибудь не придумает: спросит снова, решит сам или промолчит.
  Fix: в этом пункте супервизора — «a skipped one: tell the worker it stays open; the worker goes on with its recommendation and names it in its artifact (the reviewer in `ledger`, read at `merge_ok`), or says it cannot go on, and you ask again». Passes: 3/3.

- **N7.2** [medium] `flows/task.yaml:41` (gate `design_ok`), с `agents/developer.md:35`
  > Approve the design: scope, scale, target branch and the openspec change? The
  > needs another scope, a decision is missing), stop and report `redesign` with what and why;
  Теперь `design` может прийти на `design_ok` с открытыми вопросами. Ни `ask` гейта, ни `recommend` супервизора, ни шаг `build` не говорят, что значит одобрение без комментария: принята рекомендация аналитика или нет. Один разработчик строит по рекомендации, другой сообщает `redesign` («a decision is missing»). После `redesign` аналитик снова не может ни решить, ни переспросить и приносит те же вопросы на `design_ok`. Круг ограничен гейтом, но это лишние шаги.
  Fix: в `ask` гейта — «Open questions under "Questions for the human" take the analyst's recommendation unless your comment answers them otherwise.»; одна строка о том же в `build` («On a visit after `design_ok`»). Passes: 3/3 (проходы дали критерии 2, 3 и 7; взят 7: решение человека и путь к нему).

### 8. Петли при повторном визите

Без находок. `design` по-прежнему пишется «whole again» на каждом визите (`flows/task.yaml:22-23`), так что открытые вопросы переписываются вместе с ним. Круг `redesign` ↔ `design_ok` из N7.2 ограничен гейтом.

### 9. Краткость и «почему»

Без находок. У новых правил есть причины: «Skip closes the card, it does not agree» и «(LADO shows one agent's open questions as one card)». Аналитик — 799 слов, не вырос (BACKLOG).

### 10. Описания скилов

Без находок. Скилы не добавлялись и не убирались. Отмена форматов зависимых скилов названа явно: «It replaces brainstorming's one-at-a-time questions and grilling's numbered list.» (`agents/analyst.md:53-54`). Порядок раундов grilling — это N5.1.

### 11. Нейтральность к провайдеру

Без находок. Добавлены только инструмент LADO `ask_human` и слово интерфейса LADO «Skip».

### 12. Безопасность и границы

Без находок. «Skip … does not agree» не даёт пропуску сойти за явное «да», которого требуют записи в трекер: статус брошенной задачи меняется «only on their yes» (`flows/task.yaml:34`).

## Известные дыры

| Известная дыра | Находка или как кит её закрывает |
|---|---|
| 1. Красная проверка возвращается без учёта причины в окружении | Изменение не трогает; правило «A red check» в `engineering-rules` и у интегратора без изменений |
| 2. Работа вне флоу, мерж без гейта | Изменение не трогает: вопросы задаются внутри `design` и через супервизора |
| 3. Путь вне worktree рана | Новых путей нет |
| 4. Вердикт без порога важности | Изменение не трогает; слово «skip» в `review-loop` — N5.2 |
| 5. Зависимый скил пишет или спрашивает там, где роли нельзя | brainstorming и grilling — только у аналитика, который говорит с человеком напрямую; их форматы отменены в `agents/analyst.md:52-54`; порядок раундов grilling — N5.1 |
| 6. Команды не совпадают с `expects.commands` | Изменение не трогает: `expects commands: git, openspec` |
| 7. Read-only роли не совпадают с тем, что делают | Изменение не трогает: `read-only roles: reviewer`; `>=0.42` не ниже 0.34 |

## Не прослежено

- R14 изменён, но трассировку раздела 3 не обновили (подтверждено по файлу, один проход). Строка `analyst` — «| `analyst` | role | R5, R7, R11, R12, R16 |» (`BLUEPRINT.md:267`), без R14, хотя обратная проверка (`:296`) относит аналитика к R14. `task.design` теперь выполняет часть R14 (условие готовности с пропущенными вопросами), но в обратной проверке R14 его нет. Строка `sdlc-settings` (`:278`) описывает «a question by card, a defect's cause before its options», без «one call per question» и без пропуска. Fix: добавить R14 в строку `analyst`, `task.design` — в обратную проверку R14, а в строку `sdlc-settings` — «one question per call; a skipped one stays open for the next gate».
- `--compare` различий не печатает. Жёлтая мера «Worker roles = 4» обоснована (R12, R4).

## Прежние находки

| Находка | Статус | Подтверждение |
|---|---|---|
| F5.1 [medium] раунд одной карточкой | RESOLVED | `agents/analyst.md:52-54`: «- At every scale, a round is one `ask_human` per question: context and your recommendation in `details`, options in `choices`, recommended first. It replaces brainstorming's one-at-a-time questions and grilling's numbered list.»; `flows/task.yaml:33`: «by an `ask_human` of its own»; `agents/supervisor.md:43-44`: «one `ask_human` per question»; `skills/sdlc-settings/SKILL.md:44`: «one call per question» |
| F3.1 [medium] смысл Skip | RESOLVED по варианту triage (вопрос остаётся открытым до гейта); правило доведено не до всех путей: N2.1, N3.1, N5.1, N7.1, N7.2 | `skills/sdlc-settings/SKILL.md:50-53`; `flows/task.yaml:24`: «Done when every question you asked is answered or skipped» |
| F7.1 [low] правило раунда только для Full | RESOLVED | `agents/analyst.md:52`: «At every scale, …»; пункт «- **Full.**» больше не содержит правила раунда |
| F4.1 [medium] `merge_ok` показывает только `ledger` | STILL OPEN, оставлена планом | `flows/task.yaml:90` «reads: [ledger]»; запись в `BACKLOG.md` |
| F6.1 [medium] правило проходов ревью в двух местах | STILL OPEN, оставлена планом | `agents/reviewer.md:35` без изменений; `BACKLOG.md` |
| F6.2 [low] `merge.do` пересказывает интегратора | STILL OPEN, оставлена планом | `flows/task.yaml:110` без изменений; `BACKLOG.md` |
| F9.1 [low] «**Comments**» у интегратора | STILL OPEN, оставлена планом | `agents/integrator.md:60` без изменений; `BACKLOG.md` |

Список автора «fixed / not fixed» в `build-report` сверен с файлами: все пункты на месте. Пересчёт раздела 4 блупринта (analyst 799, supervisor 770) совпадает с выводом скрипта.

## Вырезанные правила

| Удалённое правило (файл:строка в базе) | Где оно теперь |
|---|---|
| `agents/analyst.md:17` «asking by `ask_human`» | `skills/sdlc-settings/SKILL.md:44` «Ask the human a question only with `ask_human`», на который роль ссылается (`agents/analyst.md:16-17`) |
| `agents/analyst.md:35` «ask the human by card» | То же правило `sdlc-settings:44`: любой вопрос — `ask_human` |
| `agents/analyst.md:53-55` «Ask a round as one `ask_human` card: numbered questions in `details`, each with context and your recommended answer; such rounds replace brainstorming's one question at a time» | Заменено по плану: `agents/analyst.md:52-54`; контекст и рекомендация в `details` и отмена «one at a time» из brainstorming остались, добавлена отмена нумерованного списка grilling |
| `flows/task.yaml:24` «Done when the human has answered every question you asked» | Заменено по плану: `:24-26` «answered or skipped» |
| `flows/task.yaml:30-31` «on the `ask_human` card where you propose dropping it» | Заменено по плану: `:32-35` отдельный `ask_human`; «move it only on their yes» осталось |
| `agents/supervisor.md:43-45` «by card (`ask_human`), whole, … send their answer back» | `:43-45` «by card, one `ask_human` per question, whole, … send their answers back» |
| `skills/sdlc-settings/SKILL.md:44-46` строка про `ask_human` | `:44-47`: та же строка, дополнена «one call per question» и перенесена |

Потерянных правил нет.

## Пропущено ранее

Нет. Полный проход по шести файлам изменения новых находок вне изменённого текста не дал.

## Оставлено планом

- F4.1, F6.1, F6.2, F9.1 — заморозка R15: найдены критиком, а не в реальном ране; записаны в `BACKLOG.md` («Findings of kit-reports/sdlc-0.7.0-2026-12-07.md left out of 0.8.0»).

## Вопросы человеку

1. Довести правило пропуска до всех путей сейчас (N7.1, N7.2, N2.1, N5.1, N3.1, N5.2: ещё один визит `build`) или выпустить 0.8.0 как есть и записать их в BACKLOG? Рекомендация: ещё один визит. Правило пропуска появилось в этом же изменении, а N7.1 и N7.2 касаются обычных ранов: любой пропущенный вопрос воркера или аналитика. Для промпта аналитика (799 из 800) N2.1 и N5.1 нужно писать за счёт укорочения, а N7.2 и N5.1 — в `sdlc-settings` и `task.yaml`.
