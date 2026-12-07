# Отчёт о ките: sdlc 0.8.0

- Дата: 2026-12-07
- Кит: worktree рана `improve/sdlc-8` (корень репозитория), путь дан задачей
- Коммит: 0490607 (визит 2 шага `evaluate`; визит 1 — c629ae2, отчёт 72c5865)
- Оценил: критик kit-builder (слои a и b)
- Режим: повторная оценка.
  - Сравнивается с `kit-reports/sdlc-0.7.0-2026-12-07.md` (артефакт `assessment`), планом (`plan`), `build-report` и отчётом визита 1.
  - База — коммит из плана, 9a536a9. Изменение — `git diff 9a536a9 -- kit.yaml README.md BLUEPRINT.md agents flows skills`: 7 файлов (`BLUEPRINT.md`, `agents/analyst.md`, `agents/supervisor.md`, `flows/task.yaml`, `kit.yaml`, `skills/review-loop/SKILL.md`, `skills/sdlc-settings/SKILL.md`).
- Проходы:
  - Визит 1. Три независимых суб-агента по изменённому тексту и его окрестностям. Проверку вырезанных правил критик сделал сам. Полный проход по шести файлам изменения новых находок не дал. Одиночных отброшено: 1, оставлено как подтверждённые: 2.
  - Визит 2. Правки по N-находкам визита 1: `git diff c629ae2 0490607` (ba53b3b, 0490607). Три независимых суб-агента по этим правкам и их окрестностям: кто ждёт ответа, артефакты воркеров, `design_ok`, `build`, путь к `dropped`, пункты `recommend` супервизора. Входы: 1 — `sdlc-settings` и супервизор; 2 — `flows/task.yaml` по состояниям; 3 — аналитик с grilling и brainstorming, `review-loop`, R14. Вырезанные правила проверил критик. Блокирующая находка (V12.1) осталась, поэтому полного прохода нет (правило 5 «Re-evaluation»: он делается перед `approved`). Одиночных отброшено: 3 — ответ в комментарии к `design_ok` не попадает в файлы openspec; grilling ждёт ответа на пропущенный вопрос (это уже покрывает `sdlc-settings:51-53`); статус после пропущенного «бросить» и шаг 4 аналитика (вопрос о статусе задаётся только при `dropped`). Оставлено как подтверждённые: 0.

Находки — это кандидаты, которые взвешивает человек, а не оценка «прошёл / не прошёл». Новые находки визита 2 помечены «V», чтобы не путать их с F-находками `assessment` и N-находками визита 1.

## Карточка

| Слой | Результат |
|---|---|
| a. `lado kits check` | OK; 0 предупреждений |
| a. Бюджет | жёлтый; Worker roles = 4 (обосновано в блупринте: R12, R4); analyst 800 из 800, supervisor 805 из 1000 |
| a. Флоу | 1 нарисован; совпадает со скелетом блупринта |
| b. Рубрика | визит 2: 6 новых находок (1 high, 4 medium, 1 low); N7.1, N7.2, N2.1, N5.1, N3.1, N5.2 визита 1 закрыты; N6.1 оставлена человеком |
| Охват | повторная оценка изменённого текста; визит 2 — правки визита 2 и их окрестности, без полного прохода (есть блокирующая находка) |
| Правило остановки | не выполнено: 1 high, 4 medium |

Счёт относится только к тому, что названо в строке «Охват»: счёт повторной оценки и счёт полной оценки сравнивать нельзя.

**Вердикт: `changes`** — открыта high-находка V12.1.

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
| Words in a role prompt | agents/analyst.md | 800 | 800 / 1500 | green |
| Words in a role prompt | agents/developer.md | 693 | 800 / 1500 | green |
| Words in a role prompt | agents/integrator.md | 711 | 800 / 1500 | green |
| Words in a role prompt | agents/reviewer.md | 463 | 800 / 1500 | green |
| Words in the lead's prompt | agents/supervisor.md | 805 | 1000 / 1500 | green |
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

1. Пропуск вопроса, который просит «да» перед действием, означает «нет»: действие не выполняется (V12.1, high).
2. Пропущенное предложение бросить задачу не уходит на `design_ok` как рекомендация «бросить» (V5.1).
3. Где воркер держит открытый вопрос: место в `build-report` и `ledger`, у интегратора — заметка (V2.1).
4. Что значит одобрение `merge_ok` для открытого вопроса воркера (V7.1).
5. Пропущенный ответ на «идти ли без внешнего раунда» — не разрешение (V3.1).

## Находки

Только в изменённом тексте визита 2 и его окрестностях.

### 1. Границы ролей

Без находок. Аналитик спрашивает человека напрямую, остальные воркеры — через супервизора (`skills/sdlc-settings/SKILL.md:47-48`). Правки визита 2 прав не двигают.

### 2. Передачи между шагами

- **V2.1** [medium] `skills/sdlc-settings/SKILL.md:54-55`
  > "Questions for the human" in `design`, seen at `design_ok`; another worker in its
  > step's artifact, and the supervisor names it at the run's next gate. Ask again only
  «In its step's artifact» выполнимо только наполовину. В составе `build-report` (`agents/developer.md:80-88`, последний пункт — «- the pull request's URL, the pushed head, and what was written to the tracker.») и `ledger` (`agents/reviewer.md`, «The ledger») нет места для открытого вопроса. У состояния `merge` нет `produces` (`grep -n produces flows/task.yaml`: только `design`, `build-report`, `ledger`), так что интегратору класть вопрос некуда. Куда попадёт открытый вопрос воркера, каждый ран решает по-своему; у интегратора он живёт только в памяти супервизора.
  Fix: в состав `build-report` и `ledger` — «open questions with your recommendation, or "none"»; в `sdlc-settings` — «(the integrator: in its note)». Passes: 3/3 (проходы 1 и 2 — low, проход 3 — medium; взят medium).

### 3. Готовность и исходы

- **V3.1** [medium] `skills/review-loop/SKILL.md:121`
  > whether to go on without the external round, and do as they say (a round left out
  Если человек пропустит вопрос «идти ли без внешнего раунда», `sdlc-settings` велит идти от рекомендации (то есть без раунда) как от открытой предпосылки. Критерий остановки засчитывает только раунд, который человек разрешил («An external round the human allowed you to leave out counts as run», `:133`), а пропуск «does not agree». Один ревьюер сообщит `converged` на открытой предпосылке, другой будет снова и снова сообщать `changes` или переспрашивать, пока не упрётся в `max_visits: 6`.
  Fix: после «do as they say» — «; a skipped answer is no leave: name the round as open in the ledger, and `converged` waits for the human's answer at `merge_ok`» (или явно противоположное правило). Passes: 2/3 (проход 3 счёл формулировку согласованной).

### 4. Независимая проверка

Без находок. `design_ok` читает `design`, где теперь есть «Questions for the human: each one left open, with your recommendation, or "none";» (`agents/analyst.md:90`). Что показывает `merge_ok` для вопроса воркера — это V7.1.

### 5. Противоречия

- **V5.1** [medium] `flows/task.yaml:35-36` (state `design`)
  > "Writing to the tracker"). A skipped proposal to drop means the task stays: design
  > it. A skipped status question leaves the status as it is; say so in `design` and in
  По общему правилу пропущенный вопрос уходит в «Questions for the human» вместе с рекомендацией (`sdlc-settings:53-54`), а одобрение `design_ok` эти рекомендации принимает: «questions under "Questions for the human" take the analyst's recommendation unless» (`:44`); то же в `build`: «`design` holds as the analyst's recommendation unless the comment answers it; build» (`:56`). Рекомендация на предложение бросить — «бросить». Получается, одобренный `design` формально принимает «бросить», а разработчик должен строить. Одни раны запишут вопрос как «бросить», другие — как «оставить», третьи не запишут вовсе. Разработчик может счесть это недостающим решением и сообщить `redesign`.
  Fix: «A skipped proposal to drop means the task stays: design it, and list it under "Questions for the human" as "kept; to drop it, reject `design_ok` saying so".» Passes: 3/3.

### 6. Дублирование

- **V6.1** [low] `agents/supervisor.md:46-47`
  > tell the worker so, and name it in your `recommend` at the run's next gate, or, with
  > no gate left, to the human when the run ends.
  Обязанность супервизора записана и здесь, и в `skills/sdlc-settings/SKILL.md:55` («and the supervisor names it at the run's next gate»), и копии уже расходятся: случай «no gate left» есть только в роли.
  Fix: в скиле — «the supervisor carries it (its role)». Passes: 2/3.

### 7. Когда звать человека

- **V7.1** [medium] `flows/task.yaml:98-99` (gate `merge_ok`)
  > findings the ledger leaves open? The integrator archives inside the pull request,
  Открытый вопрос разработчика или ревьюера супервизор называет на следующем гейте, обычно `merge_ok`. В отличие от `design_ok` (`:43-45`), `ask` гейта `merge_ok` не говорит, что одобрение делает с такой предпосылкой. Человек одобряет мерж — действие, которое трудно отменить, — не зная, принял ли он рекомендацию воркера. Воркер на следующем визите (после `rejected` или `conflicts`) не знает, открыт ли вопрос ещё. Показ `build-report` на этом гейте — это F4.1 в BACKLOG; здесь речь о смысле одобрения.
  Fix: одна фраза в `sdlc-settings` или в `ask` гейта `merge_ok`: одобрение гейта, на котором назван открытый вопрос, принимает рекомендацию по нему, если комментарий не отвечает иначе. Passes: 2/3.

### 8. Петли при повторном визите

Без находок. `design` пишется целиком на каждом визите (`flows/task.yaml:22-23`), вместе с «Questions for the human». Новых петель правки не добавляют.

### 9. Краткость и «почему»

Без находок. Аналитик сокращён до 800 слов без потери правил (см. «Вырезанные правила»). Супервизор вырос до 805 из 1000.

### 10. Описания скилов

Без находок. Описания и списки скилов не менялись. Порядок раундов grilling при пропущенном вопросе теперь задаёт `sdlc-settings:51-53` («also for the questions that depend on it»).

### 11. Нейтральность к провайдеру

Без находок. Добавлены только инструменты LADO (`ask_human`, `recommend`).

### 12. Безопасность и границы

- **V12.1** [high] `skills/sdlc-settings/SKILL.md:51-52`
  > agree. Neither decide it yourself nor ask it again. Go on from your recommendation as a
  > premise marked open, also for the questions that depend on it (say so in their
  Правило общее: `sdlc-settings` читают все роли, и супервизор говорит с человеком «as `sdlc-settings` says» (`agents/supervisor.md:14`). Исключения для вопроса, который просит «да» перед действием, которое трудно отменить, в нём нет. Если человек пропустит такую карточку, агент «goes on from its recommendation», и пропуск становится согласием:
  - «Ask before you … close anything or end its workers with `discard=true`.» (`agents/supervisor.md:77-78`): если рекомендовано «discard», теряется закоммиченная, но не отправленная работа рана.
  - «Write and commit it only with their yes» (`agents/supervisor.md:22`): файл настроек проекта.
  - «task is assigned to another account, ask the human first.» (`skills/sdlc-settings/SKILL.md:100`): чужая задача переназначается.
  - Отказ хостинга в мерже, который интегратор передаёт супервизору (`agents/integrator.md:46`).
  То, что общее правило не задумано как разрешение действовать, видно по `flows/task.yaml:35-36`: там исключение сделано отдельно, но только для предложения бросить задачу и вопроса о статусе.
  Fix: в пункт о пропуске — «A question that asks for a yes before an action (a write, commit, close, discard, reassignment, a merge around a refusal) takes a skip as no: leave the action undone and carry the question to the gate.» Passes: 3/3 (проходы 1 и 3 — high, проход 2 — medium; взят high: потеря работы при `discard=true`).

## Известные дыры

| Известная дыра | Находка или как кит её закрывает |
|---|---|
| 1. Красная проверка возвращается без учёта причины в окружении | Правки не трогают; разделение причин в `merge` без изменений (`flows/task.yaml:111-116`) |
| 2. Работа вне флоу, мерж без гейта | Мерж по-прежнему после `merge_ok`; но пропуск вопроса может обойти «да» человека при закрытии или `discard=true` — V12.1 |
| 3. Путь вне worktree рана | Новых путей нет |
| 4. Вердикт без порога важности | Без изменений: «the last round found no blocker and no confirmed important finding» (`review-loop`); пропущенное разрешение на раунд — V3.1 |
| 5. Зависимый скил пишет или спрашивает там, где роли нельзя | Воркеры спрашивают только через супервизора (`sdlc-settings:47-48`); правило пропуска не добавляет прямых вопросов |
| 6. Команды не совпадают с `expects.commands` | Новых команд нет |
| 7. Read-only роли не совпадают с тем, что делают | Ревьюер записывает пропущенный вопрос в артефакт `ledger`, а не в файл; это совместимо с `read_only` |

## Не прослежено

- R14 теперь включает правила в `ask` гейта `design_ok` и в `do` шага `build` (одобрение принимает рекомендации), но строка «| `task.design_ok` | gate | R5, R6 |» (`BLUEPRINT.md:278`), строка `task.build` и обратная проверка R14 («`developer`, `reviewer`. R14: `sdlc-settings`, `supervisor`, `analyst`,», `:301`) их не называют. Fix: R14 — в строки `task.design_ok` и `task.build` и в обратную проверку. Passes: 2/3.
- `--compare` различий не печатает; жёлтая «Worker roles = 4» обоснована.

## Прежние находки

| Находка | Статус | Подтверждение |
|---|---|---|
| F5.1, F7.1 (`assessment`) | RESOLVED (визит 1) | `agents/analyst.md:51-54` «At every scale, a round is one `ask_human` per question…» |
| F3.1 (`assessment`) | RESOLVED (визит 1), доведено на визите 2 | `skills/sdlc-settings/SKILL.md:50-56` |
| F4.1, F6.1, F6.2, F9.1 (`assessment`) | STILL OPEN, оставлены планом (BACKLOG) | файлы без изменений |
| N7.1 [medium] воркер ждёт ответа на пропущенный вопрос | RESOLVED | `agents/supervisor.md:45-47` «A skipped or dismissed one stays open (`sdlc-settings`): tell the worker so, and name it in your `recommend` at the run's next gate, or, with no gate left, to the human when the run ends.» Новые грани — V2.1, V7.1 |
| N7.2 [medium] смысл одобрения `design_ok` | RESOLVED | `flows/task.yaml:43-45` «Open questions under "Questions for the human" take the analyst's recommendation unless your comment answers them otherwise.»; `:55-56` в `build` |
| N2.1 [medium] раздел в составе `design` | RESOLVED | `agents/analyst.md:90` «- Questions for the human: each one left open, with your recommendation, or "none";» |
| N5.1 [medium] зависимые вопросы | RESOLVED | `skills/sdlc-settings/SKILL.md:51-53` «Go on from your recommendation as a premise marked open, also for the questions that depend on it (say so in their `details`)» |
| N3.1 [medium] пропуск на пути к `dropped` | RESOLVED, с новой гранью V5.1 | `flows/task.yaml:35-37` |
| N5.2 [medium] «skip» в `review-loop` | RESOLVED | `skills/review-loop/SKILL.md:121` «a round left out counts as run», `:133` «allowed you to leave out»; новая грань — V3.1 |
| N6.1 [low] повтор «one `ask_human` per question» | STILL OPEN, оставлена человеком | `agents/supervisor.md:43-44` без изменений |
| Не прослежено (визит 1): R14 у analyst, task.design, строка sdlc-settings | RESOLVED | `BLUEPRINT.md:272`, `:277`, `:283`, `:301-302` |

Список автора в `build-report` сверен с файлами: все пункты на месте.

## Вырезанные правила

| Удалённое правило (файл:строка в базе визита 2, c629ae2) | Где оно теперь |
|---|---|
| `agents/analyst.md:25-26` «assign it to the account `tracker` works as» | `skills/sdlc-settings/SKILL.md:98` «Assign to the account `tracker` works as», на который ссылается шаг 4 |
| `agents/analyst.md:24` «When you doubt it, ask the human.» | `:24` «When in doubt, ask the human.» |
| `agents/analyst.md:57` «means the task should be split: propose how» | `:57` «means splitting the task: propose how» |
| `agents/analyst.md:64-66` «written as an artifact (`mockup-<topic>.html`) and attached to your question; never as ASCII drawings or a visual companion» | `:64-65` «as the artifact `mockup-<topic>.html` attached to your question; never ASCII drawings or a visual companion» |
| `agents/analyst.md:67` «Re-read what was agreed before writing it down.» | `:66` «Re-read what was agreed before writing it.» |
| `skills/sdlc-settings/SKILL.md:51-53` «carry it with your recommendation into the next gate's questions (the analyst: …)» | `:53-55`, правило расширено на всех воркеров |
| `skills/review-loop/SKILL.md:121`, `:133` «skip» | «left out», «leave out»; смысл тот же |

Потерянных правил нет.

## Пропущено ранее

Нет.

## Оставлено планом

- F4.1, F6.1, F6.2, F9.1 — заморозка R15, в `BACKLOG.md`.
- N6.1 — оставлена человеком на `release_ok` визита 1 («N6.1 оставить»).

## Вопросы человеку

Нет. Правки V12.1, V5.1, V2.1, V7.1 и V3.1 вытекают из уже принятого правила Skip. Совет: V12.1 и V7.1 записать в `sdlc-settings` (не в промпт аналитика, он на 800 из 800). V2.1 добавит по строке в состав `build-report` и `ledger`.
