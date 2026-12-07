# Отчёт о ките: sdlc 0.8.0

- Дата: 2026-12-07
- Кит: worktree рана `improve/sdlc-8` (корень репозитория), путь дан задачей
- Коммит: 756a07e (визит 3 шага `evaluate`; визит 2 — 0490607, отчёт 52532ef; визит 1 — c629ae2, отчёт 72c5865)
- Оценил: критик kit-builder (слои a и b)
- Режим: повторная оценка.
  - Сравнивается с `kit-reports/sdlc-0.7.0-2026-12-07.md` (артефакт `assessment`), планом (`plan`), `build-report` и отчётами визитов 1–2.
  - База — коммит из плана, 9a536a9. Изменение — `git diff 9a536a9 -- kit.yaml README.md BLUEPRINT.md agents flows skills`: 9 файлов (`BLUEPRINT.md`, `agents/analyst.md`, `agents/developer.md`, `agents/reviewer.md`, `agents/supervisor.md`, `flows/task.yaml`, `kit.yaml`, `skills/review-loop/SKILL.md`, `skills/sdlc-settings/SKILL.md`).
- Проходы:
  - Визит 1. Три независимых суб-агента по изменённому тексту. Полный проход по шести файлам новых находок не дал. Одиночных отброшено: 1, оставлено как подтверждённые: 2.
  - Визит 2. Три независимых суб-агента по правкам визита 2. Была блокирующая находка (V12.1), поэтому без полного прохода. Одиночных отброшено: 3, оставлено: 0.
  - Визит 3. Правки визита 3: `git diff 0490607 756a07e` (756a07e).
    - Три независимых суб-агента по этим правкам и их окрестностям. Входы: 1 — `sdlc-settings` и супервизор; 2 — `flows/task.yaml` по состояниям с `review-loop`; 3 — developer, reviewer и integrator, потом R14.
    - Блокирующих находок не осталось, поэтому полный проход по всем девяти файлам изменения целиком сделал четвёртый суб-агент (правило 5 «Re-evaluation»). Его находки критик подтвердил по файлам.
    - Одиночных отброшено: 2 — пропущенный ответ при лимите раундов (что значит пропуск, уже сказано в `sdlc-settings:53`); вопрос о статусе брошенной задачи как частный случай правила «пропуск = нет».
    - Оставлено как подтверждённые: 1 (строка R14 в блупринте про артефакт воркера, в «Не прослежено»), плюс 4 находки полного прохода.

Находки — это кандидаты, которые взвешивает человек, а не оценка «прошёл / не прошёл». Префикс показывает, в каком визите найдена находка: F — `assessment`, N — визит 1, V — визит 2, W — визит 3.

## Карточка

| Слой | Результат |
|---|---|
| a. `lado kits check` | OK; 0 предупреждений |
| a. Бюджет | жёлтый; Worker roles = 4 (обосновано в блупринте: R12, R4); analyst 800 из 800, supervisor 805 из 1000 |
| a. Флоу | 1 нарисован; совпадает со скелетом блупринта |
| b. Рубрика | визит 3: 4 новые находки в изменённом тексте (0 high, 3 medium, 1 low) и 3 в «Пропущено ранее» (1 medium, 2 low); V12.1, V5.1, V2.1, V7.1, V3.1, V6.1 закрыты |
| Охват | повторная оценка изменённого текста, с полным проходом по 9 файлам изменения |
| Правило остановки | не выполнено: 0 high, 3 medium. Это совет на гейт релиза, а не блок |

Счёт относится только к тому, что названо в строке «Охват»: счёт повторной оценки и счёт полной оценки сравнивать нельзя.

**Вердикт: `approved`** — ошибок `lado kits check` нет, красных мер нет, жёлтая обоснована, `--compare` различий не печатает, открытых high нет.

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
| Words in a role prompt | agents/developer.md | 705 | 800 / 1500 | green |
| Words in a role prompt | agents/integrator.md | 711 | 800 / 1500 | green |
| Words in a role prompt | agents/reviewer.md | 475 | 800 / 1500 | green |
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

Ничто ниже не блокирует. Порядок — на случай ещё одного визита или записи в BACKLOG:

1. Одобрение гейта не даёт «да» на действие, вопрос о котором пропущен (W5.1).
2. Интегратор в `merge` после пропущенного «мержить в обход отказа?» — некуда идти (W7.1).
3. Ask гейта `merge_ok` о внешнем раунде, помеченном открытым (W5.2).
4. Аналитик на повторном визите не делает `git reset --keep` ветки, где уже есть работа разработчика (M8.1, «Пропущено ранее»).

## Находки

Только в изменённом тексте визита 3 и его окрестностях.

### 1. Границы ролей

Без находок. Каждая роль держит открытые вопросы в своём артефакте: «the developer in `build-report`, the reviewer in `ledger`, the integrator in its note» (`skills/sdlc-settings/SKILL.md:54-55`). Ревьюер пишет только в `ledger`, что совместимо с `read_only`.

### 2. Передачи между шагами

Без находок. Открытые вопросы теперь в составе `build-report` («- the questions left open, each with your recommendation, or "none" (`sdlc-settings`).», `agents/developer.md:89`) и `ledger` (`agents/reviewer.md:52-53`). На `merge_ok` вопрос разработчика попадает через супервизора («the ledger or the supervisor names», `flows/task.yaml:101`).

### 3. Готовность и исходы

- **W3.1** [low] `flows/task.yaml:90` (state `review`)
  > of `review-loop` holds, or the human accepted the open findings, or skipped the
  Пропуск записан как альтернатива всему критерию остановки, а `review-loop:122-124` оставляет открытым только внешний раунд. При дословном чтении `converged` возможен при красном CI или при описании PR, которое не совпадает с диффом; красный CI потом поймает интегратор.
  Fix: «…or the stop criterion holds but for an external round the human skipped (`review-loop`)». Passes: 2/3.

### 4. Независимая проверка

Без находок. Пропущенный внешний раунд показывается на `merge_ok`: «mark the external round open in the ledger and report `converged` with it, so the human decides at `merge_ok`» (`skills/review-loop/SKILL.md:122-123`). Показ `build-report` на этом гейте — F4.1 в BACKLOG.

### 5. Противоречия

- **W5.1** [medium] `skills/sdlc-settings/SKILL.md:56`, `:61-62`
  > carries it (its role). Approving that gate takes your recommendation unless the
  > the action stays undone and the question goes to the gate as above. A recommendation
  > never stands in for that yes, since such an action is hard to undo.
  Пропущенный вопрос «да перед действием» идёт на гейт «as above», а там одобрение «takes your recommendation». Сам пункт при этом говорит, что рекомендация не заменяет «да». К тому же после гейта ни один шаг не обязан выполнить действие. Пример: аналитик спросил, переназначить ли задачу с чужого аккаунта (`sdlc-settings:106`), человек пропустил вопрос и одобрил `design_ok`, где открытый вопрос «holds as the analyst's recommendation» (`flows/task.yaml:56`). Разработчик может переназначить задачу (такой записи нет в его рутине), а может молча не делать; человек думает, что гейт всё решил.
  Fix: в `:61` — «…goes to the gate as above, but approving it is not that yes: the action stays undone, and the next step's note names it for the human to do or to answer in the comment». Passes: 3/3.

- **W5.2** [medium] `flows/task.yaml:101-102` (gate `merge_ok`), против `skills/review-loop/SKILL.md:123-124`
  > findings the ledger leaves open? An open question the ledger or the supervisor
  > names takes the worker's recommendation unless your comment answers it otherwise.
  Пропущенный вопрос «идти ли без внешнего раунда» — открытый вопрос в `ledger`. Ask гейта говорит, что одобрение принимает рекомендацию ревьюера, а она может быть «не идти без раунда». `review-loop` же говорит: «approving there merges without it.» Человек одобряет мерж — действие, которое трудно отменить, — считая, что совет ревьюера соблюдён.
  Fix: в ask `merge_ok` — «An external round the ledger marks open is waived by approving.» Passes: 2/3.

### 6. Дублирование

Без новых находок. V6.1 закрыта: в скиле только указатель «the supervisor carries it (its role)» (`skills/sdlc-settings/SKILL.md:56`). N6.1 оставлена человеком.

### 7. Когда звать человека

- **W7.1** [medium] `agents/integrator.md:46-47` (state `merge`), с `agents/supervisor.md:46-47`
  > merge (branch protection, missing approvals) goes to the supervisor with
  > `send_message`, with the command and its output; stay in `merge` and go on when it
  «A merge around a refusal» теперь в списке пропусков, которые означают «нет». Если человек пропустит вопрос об отказе хостинга, интегратор получает «нет», но исхода для этого у него нет: «outcomes: {merged: done, conflicts: build}» (`flows/task.yaml:121`), а `conflicts` требует причины в работе. Гейта после `merge` нет. Супервизор называет открытый вопрос только «no gate left, to the human when the run ends.», а ран не кончается. Ран стоит в `merge` с одобренным, но не смерженным PR, и никто не спрашивает человека. Ничего не теряется, `flow_status` показывает состояние, поэтому не high.
  Fix: в шаге 3 интегратора — «a skipped answer goes back to the supervisor, which names it to the human at once: `merge` has no next gate». Passes: 3/3.

### 8. Петли при повторном визите

Без находок. `build-report` и `ledger` пишутся целиком на каждом визите, вместе с открытыми вопросами. Пропущенный внешний раунд не зацикливает ревью: ревьюер сообщает `converged`.

### 9. Краткость и «почему»

Без находок. У нового правила есть причина: «since such an action is hard to undo» (`skills/sdlc-settings/SKILL.md:62`).

### 10. Описания скилов

Без находок. Описания и списки скилов не менялись.

### 11. Нейтральность к провайдеру

Без находок. Названы только инструменты LADO.

### 12. Безопасность и границы

Без новых находок. Пропуск перед действием, которое трудно отменить, теперь «нет» (`skills/sdlc-settings/SKILL.md:59-62`), а пропущенное «бросить задачу» оставляет задачу (`flows/task.yaml:35-37`). Что значит одобрение гейта для такого вопроса — W5.1.

## Известные дыры

| Известная дыра | Находка или как кит её закрывает |
|---|---|
| 1. Красная проверка возвращается без учёта причины в окружении | Правки не трогают; `engineering-rules` «A red check», интегратор (шаги 2–3) |
| 2. Работа вне флоу, мерж без гейта | Мерж только после `merge_ok`; пропущенное «да» перед действием — «нет» (`sdlc-settings:59-62`) |
| 3. Путь вне worktree рана | Новых путей нет |
| 4. Вердикт без порога важности | «the last round found no blocker and no confirmed important finding» (`review-loop`); обход через пропуск — W3.1 |
| 5. Зависимый скил пишет или спрашивает там, где роли нельзя | Воркеры спрашивают только через супервизора (`sdlc-settings:47-48`) |
| 6. Команды не совпадают с `expects.commands` | Новых команд нет: `expects commands: git, openspec` |
| 7. Read-only роли не совпадают с тем, что делают | Ревьюер пишет открытые вопросы в артефакт `ledger`, а не в файл; `>=0.42` не ниже 0.34 |

## Не прослежено

- R14 теперь есть в `do` шага `review` (`flows/task.yaml:90-91`), в `review-loop` (`:122-124`), в составе `build-report` и `ledger` и в заметке интегратора. Но строки «| `task.review` | work step | R8, R13 |» (`BLUEPRINT.md:284`), «| `review-loop` | skill | R8, R13 |» (`:289`), строки `developer`, `reviewer`, `integrator` (`:277-279`) и обратная проверка R14 (`:305-306`) их не называют. Fix: добавить R14 в эти строки и в обратную проверку. Passes: 3/3 и полный проход.
- R14 (`BLUEPRINT.md:144`) говорит про воркера «through the supervisor: in its step's artifact, named by the supervisor at the run's», а у интегратора нет ни артефакта, ни следующего гейта; `sdlc-settings:55` — «the integrator in its note». Fix: «(the integrator: its note)». Passes: 1/3, confirmed.
- Строка 0.8.0 раздела 5 о правилах визита 3 (`BLUEPRINT.md:384`) ссылается только на отчёт критика («kit-reports/sdlc-0.8.0-2026-12-07.md visit 2: V12.1, …»). R15 требует, чтобы строка называла факт или решение человека; строка визита 2 (`:383`) это делает. Fix: сослаться на решение человека на `release_ok` визита 1 («довести Skip …»), из которого эти правила вытекают. Passes: full pass, confirmed.
- `--compare` различий не печатает; жёлтая «Worker roles = 4» обоснована.

## Прежние находки

| Находка | Статус | Подтверждение |
|---|---|---|
| F5.1, F7.1, F3.1 (`assessment`) | RESOLVED | `agents/analyst.md:51-54`; `skills/sdlc-settings/SKILL.md:50-62` |
| F4.1, F6.1, F6.2, F9.1 (`assessment`) | STILL OPEN, оставлены планом (BACKLOG) | файлы без изменений |
| N7.1, N7.2, N2.1, N5.1, N3.1, N5.2 (визит 1) | RESOLVED (визит 2) | см. отчёт визита 2 (52532ef) |
| N6.1 [low] (визит 1) | STILL OPEN, оставлена человеком | `agents/supervisor.md:43-44` |
| V12.1 [high] пропуск становится «да» перед действием | RESOLVED | `skills/sdlc-settings/SKILL.md:59-62` «A skipped question that asks for a yes before an action (a tracker write, a commit, closing or discarding work, reassigning a task, a merge around a refusal) is a no»; новая грань — W5.1, W7.1 |
| V5.1 [medium] пропущенное «бросить» | RESOLVED | `flows/task.yaml:35-37` «list it under "Questions for the human" as "kept; to drop it, reject `design_ok` saying so"» |
| V2.1 [medium] место для открытого вопроса воркера | RESOLVED | `agents/developer.md:89`; `agents/reviewer.md:52-53`; `skills/sdlc-settings/SKILL.md:54-55` |
| V7.1 [medium] смысл одобрения `merge_ok` | RESOLVED | `flows/task.yaml:101-102`; новая грань — W5.2 |
| V3.1 [medium] пропуск разрешения на внешний раунд | RESOLVED | `skills/review-loop/SKILL.md:122-124` «A skipped answer is no leave»; `flows/task.yaml:90-91` |
| V6.1 [low] обязанность супервизора в двух местах | RESOLVED | `skills/sdlc-settings/SKILL.md:56` «the supervisor carries it (its role)» |
| Не прослежено (визит 2): R14 у `task.design_ok`, `task.build` | RESOLVED | `BLUEPRINT.md:282-283`, `:306`; новые строки без R14 — в «Не прослежено» |

Список автора в `build-report` сверен с файлами: все пункты на месте.

## Вырезанные правила

| Удалённое правило (файл:строка в базе визита 3, 0490607) | Где оно теперь |
|---|---|
| `skills/sdlc-settings/SKILL.md:54-55` «another worker in its step's artifact, and the supervisor names it at the run's next gate» | `:54-56`, по ролям; обязанность супервизора — в `agents/supervisor.md:45-47` |
| `BLUEPRINT.md` R14 «Approving `design_ok` takes the analyst's recommendation on each open question» | R14: «Approving the next gate (`design_ok`, `merge_ok`) takes the agent's recommendation on each open question» |
| `agents/reviewer.md:52` «the closing report. The human decides the» | `:52-53`, дополнено открытыми вопросами |

Потерянных правил нет.

## Пропущено ранее

Найдено полным проходом визита 3 в тексте, который изменение не трогает. Не блокирует и не считается в правиле остановки.

- **M8.1** [medium] `agents/analyst.md:28-29` (state `design`)
  > epics and the task's epic has a branch on the remote. Before your first commit, put
  > the run's branch on the target: `git fetch origin` and `git reset --keep
  `do` шага `design` проводит каждый визит через «take the task, check it is still wanted, propose the scale» (`flows/task.yaml:17`), и ничего не говорит, какие шаги «Taking the task» пропускаются на повторном визите. После `redesign` на ветке рана уже есть отправленные коммиты разработчика. Аналитик без памяти о своих коммитах (после сжатия контекста) может счесть «before your first commit» верным и сделать `git reset --keep origin/<target>`. Коммиты уйдут из ветки, а следующий push разработчика без force отклонят.
  Fix: в шаге 5 или в `do` — «steps 1–5 are the first visit's; on a later visit revise the committed change on the branch as it is». Passes: full pass, confirmed.

- **M5.1** [low] `BLUEPRINT.md:123` (R11)
  > (R3) LADO 0.30, so `kit.yaml` sets `dependencies.lado: ">=0.30"`
  Расходится с `kit.yaml` (`lado: ">=0.42"`) и с R8 («needs LADO 0.34»). Тот, кто правит кит по блупринту, может понизить версию.
  Fix: «…`kit.yaml` sets the highest that applies, now `">=0.42"` (`recommend`)». Passes: full pass, confirmed.

- **M9.1** [low] `flows/task.yaml:85-87` (state `review`)
  > The visits hold the first local round, a local round after its fixes, the external
  Это объяснение, откуда взялось `max_visits: 6`; поведение ревьюера оно не меняет, и оно уже есть в `BLUEPRINT.md:263` и `:284`.
  Fix: убрать предложение из `do`. Passes: full pass, confirmed.

## Оставлено планом

- F4.1, F6.1, F6.2, F9.1 — заморозка R15, в `BACKLOG.md`.
- N6.1 — оставлена человеком на `release_ok` визита 1.

## Вопросы человеку

1. Выпустить 0.8.0 сейчас или сделать ещё один визит `build` для W5.1, W7.1, W5.2? Рекомендация: выпустить, а W5.1, W7.1, W5.2, W3.1, M8.1 и строки трассировки записать в BACKLOG. Каждый визит по правилу Skip закрывал свои находки и открывал более узкие: на визите 2 был high, на визите 3 high нет. Оставшиеся находки касаются редких случаев: пропущенный вопрос перед действием, пропущенный вопрос интегратора, совет ревьюера ждать внешнего раунда. Правило Skip пока не проверено ни одним реальным раном (R15).
