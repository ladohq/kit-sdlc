# Отчёт о ките: sdlc 0.9.0

- Дата: 2026-12-10
- Кит: корень рабочей копии прогона `improve/sdlc-9` (путь дан задачей), `kit.yaml`: name `sdlc`, version `0.9.0`
- Коммит: 3082cd4
- Оценил: critic kit-builder (слои a и b)
- Режим: переоценка против `assessment` (kit-reports/sdlc-0.8.0-2026-12-10.md), `git diff b3444a2` (база, названная планом) по kit.yaml, README.md, BLUEPRINT.md, agents, flows, skills
- Проходы: три независимых суб-агента по изменённому тексту и его окрестностям (1: kit.yaml и изменённые роли; 2: поток по состояниям; 3: скиллы, затем роли), каждому — рубрика, папка кита, диф и зависимые скиллы; проверку вырезанных правил по `git diff --word-diff` и таблице автора делал я сам. Отброшено 4 находки одного прохода (имя «итог ревью» и имя артефакта; открытые вопросы в записке перед одобрением слияния — их уже называет совет супервизора; «или в приложенном документе» в правиле о материале к вопросу; двусмысленность «рекомендации, данной с вопросом»); 1 оставлена как подтверждённая (V3.1).

## Итог

Версия 0.9.0 делает то, что вы просили: одно общее правило для всех ролей — писать вам простыми словами, без внутренних номеров, так чтобы карточку можно было решить, не открывая документов; супервизор пересказывает вопросы работников, а не пересылает их; замысел и итог ревью начинаются с нескольких простых строк; вопросы у двух одобрений переписаны по-человечески. Все 17 замечаний прошлой оценки исправлены.

Осталось поправить несколько мест, где новое правило столкнулось со старым текстом:

Исправить в первую очередь:
1. Запрет на номера распространён на все документы для вас, а в замысле по-прежнему велено нумеровать критерии приёмки, а в журнале ревью номера нужны разработчику — агенты будут то выкидывать номера, то нет. Надо сказать: без номеров — карточки, сообщения и верхние простые строки документов; ниже номера остаются для агентов.
2. Супервизор должен прикладывать «документ работника» с подробностями, а его часто ещё нет (работник спрашивает посреди шага). Надо: нет документа — супервизор сам записывает подробности в документ и прикладывает его.
3. Вы решили: жёсткого предела строк нет. А в двух местах остались счёты «две-три строки» и «одна-две строки» — убрать.
4. Мелочи: вопрос у одобрения слияния больше не говорит, что заодно обновляются спецификации и подтягивается основная ветка, и обещает обновить задачу в трекере даже там, где проект этого не просит; у предела кругов на карточке пропало «сколько кругов осталось»; простые строки в журнале ревью появляются только в конце, а не у предела кругов.

Остальная часть отчёта — подробности за этим итогом: находки — кандидаты на обсуждение, не оценка «прошёл/не прошёл».

## Карточка

| Слой | Результат |
|---|---|
| a. `lado kits check` | OK; 0 предупреждений |
| a. Бюджет | жёлтый; рабочих ролей 4, слов у аналитика 829 (оба обоснованы в разделе 4 BLUEPRINT) |
| a. Потоки | 1 нарисован; совпадает со скелетом BLUEPRINT |
| b. Рубрика | 8 находок (0 high, 3 medium, 5 low); 17 прежних — RESOLVED |
| Охват | переоценка изменённого текста (7 файлов кита и BLUEPRINT.md) с тремя проходами по изменению и его окрестностям |
| Раунд | 1 |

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
| Words in a role prompt | agents/analyst.md | 829 | 800 / 1500 | yellow |
| Words in a role prompt | agents/developer.md | 705 | 800 / 1500 | green |
| Words in a role prompt | agents/integrator.md | 711 | 800 / 1500 | green |
| Words in a role prompt | agents/reviewer.md | 485 | 800 / 1500 | green |
| Words in the lead's prompt | agents/supervisor.md | 872 | 1000 / 1500 | green |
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

### 0. Требования

R14 (расширен в этом прогоне) выполнен: правило — `sdlc-settings:71-81`; пересказ супервизора — `supervisor.md:44-60`, `:66`; простые записки перед воротами — `task.yaml:29-31`, `:93-95`; простые строки сверху `design` (`analyst.md:85`) и журнала (`review-loop:149-152`); комментарии в трекере — `sdlc-settings` «**Comments** are written in plain words». R11 — `BLUEPRINT.md:123` «now `">=0.42"`» совпадает с `kit.yaml`. Где кит идёт дальше R14 — V5.1.

### 1. Границы ролей

Без находок в изменении: роли те же; вопрос ревьюера у предела кругов теперь «ask the human through the supervisor» (`review-loop:143`).

### 2. Передача между шагами

- **V2.1** [medium] `agents/supervisor.md:45`
  > the worker's ids and evidence stay in its artifact, attached. Send their answers back
  Работники спрашивают посреди шага через `send_message` (`developer.md:39-41`, `reviewer.md:44`, интегратор шлёт вывод команды так же — `integrator.md`, шаг 3), а `build-report` и `ledger` пишутся в конце шага и на первом визите ещё не существуют. Супервизору нечего приложить: он либо положит номера и доказательства на карточку, либо потеряет их. То же для вывода команды (`:50` «the command and its output in an attached artifact»).
  Fix: «attach the worker's artifact when it holds it; otherwise write the worker's message or the output into an artifact of the run yourself (`write_artifact`) and attach that». Passes: 3/3

### 3. Готовность и исходы

- **V3.1** [low] `skills/review-loop/SKILL.md:152`
  > stays open and why that is acceptable, and the pull request's link. The rest stays where
  Текст заранее считает открытое приемлемым, хотя `review` может доложить `converged` с внешним кругом, оставленным открытым для решения человека (`task.yaml` `review`: «or skipped the question on going without the external round»); записка потока говорит иначе — `task.yaml:95` «and what stays open with its risk, no ids». Ревьюер станет доказывать приемлемость того, что решать человеку, и два текста уже расходятся.
  Fix: «what stays open, its risk, and whether the human must decide it»; то же слово в R14. Passes: 1/3, confirmed (цитата `task.yaml:95` выше и `BLUEPRINT.md` R14 «what stays open and why that is acceptable»)

### 4. Независимая проверка

Без находок в изменении: ворота по-прежнему показывают `design` и `ledger` (`reads: [design]`, `reads: [ledger]`), шаг ревью не пропускается. Прежняя F4.1 (нет ссылки на pull request) — RESOLVED.

### 5. Противоречия

- **V5.1** [medium] `skills/sdlc-settings/SKILL.md:74`
  > it. Name no internal code: no requirement, criterion, finding, decision or
  Правило (строка 71: «- Write in plain words everything the human reads: cards, questions, messages, gate», «artifacts meant for them») запрещает коды во всех документах для человека, а `agents/analyst.md:90` «- the change's name, the scope and out of scope, the acceptance criteria numbered AC-1,» стоит в той части `design`, что для человека (выше «then, for the agents»), и журнал построен на столбце номеров (`review-loop/SKILL.md:31` «| ID | Round | Source | Finding | Verdict | Tier | Fate | Evidence | Status |»), на который опираются разработчик («fix by ID») и ревьюер (RESOLVED / STILL OPEN). Агент будет то убирать номера, то оставлять. R14 запрещает коды только «card, in a question, a message or a gate note» (`BLUEPRINT.md:140`) — кит требует больше, чем сказано (критерий 0).
  Fix: в `sdlc-settings`: без кодов — карточки, вопросы, сообщения, записки у ворот, комментарии в трекере и простые строки сверху документов; остальное в `design` и журнале — для агентов, со своими номерами; в `analyst.md` поставить «for the agents» сразу после простых строк. Passes: 3/3

- **V5.2** [medium] `skills/sdlc-settings/SKILL.md:63`
  > - A question about a defect or a problem says on the card, in two or three plain lines,
  Тот же раздел (`:79` «into the artifact you attach. There is no line limit: an important decision may need») и R14 («No fixed line limit», решение человека в разборе) запрещают фиксированный счёт строк, а здесь и в `agents/supervisor.md:50` («on the card, one or two») он задан — два разных счёта для одного рода карточек. Находка несёт решение человека этого прогона, поэтому не уходит в бэклог.
  Fix: «in a few plain lines» в обоих местах. Passes: 2/3 (уровни medium/low — взят medium)

### 6. Дублирование

- **V6.1** [low] `agents/analyst.md:85`
  > - a few plain lines: what the product's user will see change, what is out, what the
  «Что решить человеку» теперь в трёх местах: в этих строках, в «Questions for the human» того же `design` и в записке `ready` (`task.yaml:30-31` «and what the human decides»); к правилу пропуска привязан только список вопросов, копии могут разойтись. Похожий повтор: «history, logs and evidence» — `sdlc-settings:66` и `:79`.
  Fix: в простых строках сослаться на вопросы («what the human must decide: see Questions for the human») вместо повтора; оставить одно из двух предложений о приложении. Passes: 2/3

### 7. Когда звать человека

- **V7.1** [low] `agents/supervisor.md:58`
  > `recommend` on its card: what is still wrong and how much it matters, and `continue`
  Вырезанная строка (`agents/supervisor.md:55` на b3444a2: «`recommend` on its card: the ledger's open findings, where the loop stands, and») давала человеку, где стоит цикл (сколько внешних кругов использовано из предела); теперь этого на карточке нет, а именно оно говорит, имеет ли смысл ещё один круг.
  Fix: добавить «and how many review rounds are left». Passes: cut-rule check

### 8. Петли на повторном визите

- **V8.1** [low] `agents/reviewer.md:52`
  > on the human's acceptance of open findings, the closing report, whose plain lines for
  Простые строки пишутся только с итоговым отчётом, то есть при `converged`; у предела визитов (`max_visits: 6`) человек решает «продолжать или отменить» по журналу без них — а R14 требует, чтобы документ, по которому решают, начинался с простых строк. Совет супервизора закрывает это лишь отчасти.
  Fix: ревьюер на каждом визите пишет сверху журнала несколько простых строк (где ревью, что ещё не так); итоговый отчёт их дополняет. Passes: 2/3

### 9. Краткость и «почему»

Без находок в изменении: новые правила несут причину («The human runs many sessions and must get into your question fast»), жёлтая мера аналитика обоснована в разделе 4 BLUEPRINT.

### 10. Описания скиллов

Без находок: описание `sdlc-settings` называет новое правило («plain words, no internal codes, cards decidable without documents») и сохраняет «Use at the start of every step, and before any message to the human or any tracker write».

### 11. Нейтральность к провайдеру

Без находок: в изменении нет имён инструментов или моделей одного CLI.

### 12. Безопасность и рамки

- **V12.1** [low] `flows/task.yaml:105` (gate `merge_ok`)
  > it otherwise. On your yes the change is merged and the task is updated in the
  Вырезанная строка (`flows/task.yaml:103` на b3444a2: «The integrator archives inside the pull request, brings the target in, merges with») говорила человеку, что его «да» ещё и записывает изменение в спецификации проекта (R9: одобрение — «archive and merge») и подтягивает основную ветку; теперь карточка этого не называет. Зато обещает «the task is updated in the tracker», хотя без раздела **After the merge** интегратор задачу не трогает (`integrator.md:56-58`).
  Fix: простыми словами: «On your yes the specs are updated in the pull request, the latest base is brought in, it is merged, and the task is updated as the project's settings say». Passes: 2/3

## Известные дыры

| Известная дыра | Находка или как кит с ней справляется |
|---|---|
| 1. Красная проверка без учёта внешней причины | изменением не затронуто: `engineering-rules` «A red check» («A cause outside it … says nothing about the work»); карточка супервизора о внешнем сбое — простые строки, вывод в приложении (V2.1 — о том, откуда приложение) |
| 2. Работа вне потока, слияние без ворот | слияние только после `merge_ok`; супервизор не меняет код |
| 3. Путь вне рабочей копии прогона | изменение путей не добавляет |
| 4. Вердикт без порога серьёзности | без изменений: «the last round found no blocker and no confirmed important finding» |
| 5. Зависимый скилл пишет или спрашивает там, где роли нельзя | форма «Q1» `grilling` отменена (`analyst.md:52-55` «grilling's numbered list and "Q1" form»); вопрос ревьюера у предела — через супервизора |
| 6. Команды не в ладу с `expects.commands` | без изменений: `git`, `openspec`; `>=0.42` |
| 7. Роли только для чтения не в ладу с делом | без изменений: `read-only roles: reviewer`, `>=0.42` ≥ 0.34, README про Codex CLI |

## Не прослежено

Ничего: R14 называет все изменённые места (`reviewer`, `review-loop`, `task.review` добавлены в раздел 3); жёлтая мера аналитика обоснована в разделе 4; поток совпадает со скелетом (`same as the plan in BLUEPRINT.md`).

## Прежние находки

Из `assessment` (kit-reports/sdlc-0.8.0-2026-12-10.md); список автора «fixed» сверен с файлами.

- F7.1 — RESOLVED: `sdlc-settings:71` «- Write in plain words everything the human reads: cards, questions, messages, gate».
- F7.2 — RESOLVED: `sdlc-settings:63-66`, история и логи — «go into an attached artifact» (счёт строк — V5.2).
- F7.3 — RESOLVED: `supervisor.md:44` «per question, retold for the human as `sdlc-settings` says, with your recommendation;» (откуда приложение — V2.1).
- F7.4 — RESOLVED: `supervisor.md:54-60`, документы названы словами, находки «stay in the ledger».
- F7.5 — RESOLVED: `supervisor.md:50-52`, вывод команды в приложении.
- F7.6 — RESOLVED: `analyst.md:85` «- a few plain lines: what the product's user will see change, what is out, what the».
- F7.7 — RESOLVED: `review-loop:149-152`, простые строки сверху журнала; `reviewer.md:52-53` ссылается.
- F7.8 — RESOLVED: `review-loop:143` «cap, if the criterion still fails, ask the human through the supervisor with the open».
- F2.1 — RESOLVED: `task.yaml:93-95` — записка `converged` простыми словами, «no ids».
- F2.2 — RESOLVED: `task.yaml:30-32` «the engineering decisions stay in `design`».
- F5.1 — RESOLVED: `analyst.md:52-55` «the question in one line … grilling's numbered list and "Q1" form».
- F6.1 — RESOLVED: `task.yaml` `build` «`design` holds as `sdlc-settings` says».
- F9.1 — RESOLVED: `task.yaml` `design` «"kept; to drop it, reject the design and say so"».
- F9.2 — RESOLVED: вопросы `design_ok` и `merge_ok` без «ledger», «worker», «integrator», «openspec change» (что потеряно — V12.1).
- F9.3 — RESOLVED: `supervisor.md` «Tell the human in plain words what was merged and what is left for them».
- F4.1 — RESOLVED: `review-loop:152` «and the pull request's link».
- F0.1 — RESOLVED: `BLUEPRINT.md:123` «`kit.yaml` sets the version LADO needs for the whole kit (now `">=0.42"`…».

## Вырезанные правила

| Вырезанное правило (файл:строка на базе) | Где оно теперь |
|---|---|
| `agents/analyst.md:82` `design` «first, in the settings' chat language,» | `sdlc-settings:42-43` «Write everything the human reads in the chat language of **Languages**: … artifacts meant for them» |
| `flows/task.yaml:57` `build` «holds as the analyst's recommendation unless the comment answers it» | `sdlc-settings` «Approving that gate takes your recommendation unless the human's comment answers it otherwise» |
| `flows/task.yaml:103-104` `merge_ok`: архивирует, подтягивает основную ветку, merge commit | для агентов — `integrator.md` «Merge»; для человека на карточке — потеряно, V12.1 |
| `flows/task.yaml:100-101` `merge_ok` «with the findings the ledger leaves open» | `task.yaml:103` «with the review's open remarks» |
| `agents/supervisor.md:52-53` какой документ читать у каких ворот | `supervisor.md:56` «which document to read, named in words»; ворота сами показывают свой документ (`reads`) |
| `agents/supervisor.md:55` «the ledger's open findings, where the loop stands» | «what is still wrong» — `supervisor.md:58`; «where the loop stands» — потеряно, V7.1 |
| `agents/supervisor.md:62` «Pass on the integrator's note: what was done in the tracker, and what the human must do there by hand» | `supervisor.md` «from the integrator's note: what it did in the tracker, and what they must do there by hand» |
| `skills/sdlc-settings/SKILL.md:63-65` вопрос о дефекте с «(the cause, its history)» | `sdlc-settings:63-66`: причина на карточке, история — в приложении |
| `skills/sdlc-settings/SKILL.md:70` «Name things in plain words … not "variant A2"» | `sdlc-settings:76-77` «say the thing itself … not "variant A2"» |

## Бэклог

Нет.

## Вопросы человеку

Нет.
