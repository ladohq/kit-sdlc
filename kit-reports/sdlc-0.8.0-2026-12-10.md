# Отчёт о ките: sdlc 0.8.0

- Дата: 2026-12-10
- Кит: корень рабочей копии прогона `improve/sdlc-9` (путь дан задачей), `kit.yaml`: name `sdlc`, version `0.8.0`
- Коммит: b3444a2
- Оценил: critic kit-builder (слои a и b)
- Режим: полный (шаг `assess` прогона `improve/sdlc-9`; прежний отчёт `kit-reports/sdlc-0.8.0-2026-12-07.md` — только фон: человек попросил оценить весь кит по текущей рубрике)
- Проходы: три независимых суб-агента, по одному на проход (1: kit.yaml и роли; 2: поток по состояниям; 3: скиллы, затем роли), каждый с рубрикой, папкой кита, `lado-kit-format` и всеми зависимыми скиллами (superpowers v6.4.1: brainstorming, writing-plans, test-driven-development, systematic-debugging, verification-before-completion; mattpocock-skills v1.2.3: grilling; ожидаемый `tracker` из tracker-jira-server 1.6.0 и tracker-yougile 0.5.0 — все найдены и прочитаны). Каждому проходу дан особый фокус из цели человека: как кит велит писать тексты, которые читает человек. Отброшена 1 находка одного прохода (нет правила «простыми словами» для описания pull request — два других прохода сочли текст для разработчиков приемлемым); 3 находки одного прохода оставлены как подтверждённые (F7.8, F4.1, F0.1).

## Итог

Кит ведёт одну задачу трекера от взятия до слитого pull request: аналитик обсуждает с вами замысел, разработчик пишет код по тестам, ревьюер гоняет круги проверки, интегратор сливает и обновляет задачу; вы одобряете замысел и слияние. Проверки формата чистые, поток совпадает с планом в BLUEPRINT, правила работы (тесты, git, трекер, слияние только после вашего «да») держатся.

Главная беда — ровно то, на что вы жалуетесь. В ките есть одно правило о простых словах, и оно касается только названий вариантов («не „вариант A2“»). Нигде не сказано: писать человеку просто, без кодов (AC-1, D2, F3, названия шагов и артефактов), коротко, так чтобы карточку можно было понять, не открывая документов, а подробности держать в документе. Хуже того, несколько мест прямо тянут коды и длинный текст на карточки: супервизор пересылает вопрос работника «целиком», на карточку у предела кругов кладёт «открытые находки», сообщение перед одобрением замысла требует «инженерные решения», а вопрос о дефекте должен нести причину «с историей». Два документа, по которым вы решаете (замысел и итог ревью), начинаются с технических полей и таблицы с номерами, без нескольких строк простым языком сверху.

Исправить в первую очередь:
1. Одно правило в навыке о разговоре с человеком (его читают все роли): просто, без кодов, коротко, подробности — в приложенном документе, человек всегда может спросить подробнее.
2. Супервизор не пересылает вопросы и находки работников как есть, а пересказывает их для вас коротко; вывод команд — в приложение, не на карточку.
3. Документ замысла и итог ревью начинаются с нескольких строк простыми словами: что изменится для пользователя, что осталось открытым и чем это грозит.
4. Сообщения перед двумя одобрениями (замысла и слияния) — коротко и простыми словами; для одобрения слияния сейчас их содержание вообще не задано.
5. Требование о простом языке записать в BLUEPRINT (сейчас там только про язык общения), чтобы оно не потерялось.

Остальная часть отчёта — подробности за этим итогом: находки — кандидаты на обсуждение, не оценка «прошёл/не прошёл».

## Карточка

| Слой | Результат |
|---|---|
| a. `lado kits check` | OK; 0 предупреждений |
| a. Бюджет | жёлтый; рабочих ролей 4 (обосновано в разделе 4 BLUEPRINT) |
| a. Потоки | 1 нарисован; совпадает со скелетом BLUEPRINT |
| b. Рубрика | 17 находок (1 high, 10 medium, 6 low); 6 из 12 критериев без находок |
| Охват | полная оценка всего кита, 13 файлов (kit.yaml, README, BLUEPRINT, 5 ролей, 1 поток, 4 скилла с приложениями) |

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

### Потоки

![task](sdlc-0.8.0-2026-12-10/task.svg)

```
same as the plan in BLUEPRINT.md
```
(код выхода 0)

## Находки

### 0. Требования

R1 — `flows/task.yaml` (один прогон на задачу, `supervisor.md` «each tracker task the human names goes through the flow `task` in a run of its own»). R2 — `sdlc-settings` «Sections». R3 — `openspec-changes`, `expects.commands: [git, openspec]`. R4 — четыре роли со свежим контекстом, состояние в LADO. R5 — `analyst.md` «The scale». R6 — ворота `design_ok`, `merge_ok`. R7 — `analyst.md` «The dialogue». R8 — `review-loop`, `reviewer.md`, `read_only: true`. R9 — `openspec-changes` «Archive», `merge`. R10 — `integrator.md` «Merge» 2–6. R11 — `sdlc-settings` «Writing to the tracker». R12 — четыре роли. R13 — `engineering-rules`. R14 — `sdlc-settings` «Talking to the human» (язык, карточки, правило пропуска). R15 — раздел 5 BLUEPRINT. R16 — `sdlc-settings`, «The task key as a name». Все выполнены; одна устаревшая строка в самом BLUEPRINT:

- **F0.1** [low] `BLUEPRINT.md:123`
  > (R3) LADO 0.30, so `kit.yaml` sets `dependencies.lado: ">=0.30"`
  R11 называет `>=0.30`, а `kit.yaml` с 0.7.0 требует `">=0.42"` (раздел 5, строка 0.7.0); кит прав, требование устарело, и автор, сверяя кит с BLUEPRINT, может «исправить» не то.
  Fix: в R11 сослаться на R14 (`>=0.42`) или убрать число. Passes: 1/3, confirmed (`grep -n 'lado:' kit.yaml` → `lado: ">=0.42"`; уже в BACKLOG.md как M5.1)

Цель человека этого прогона (тексты для человека простые, карточки короткие и без кодов, документы читаемые) в разделе 1 не записана: R14 требует только язык настроек и «материал вместе с вопросом». См. «Не прослежено» и F7.1.

### 1. Границы ролей

Без находок. Права каждой роли названы: `supervisor.md:11` «You change no code and write to the tracker only when the», ревьюер `read_only: true` и «change no file, branch or commit», аналитик «code is the developer's», интегратор — архив, слияние и трекер.

### 2. Передача между шагами

- **F2.1** [medium] `flows/task.yaml:92` (state `review`)
  > `ledger` with the closing report; otherwise `changes`: note_summary is the round,
  Содержание сообщения задано только для `changes`. Сообщение при `converged` — то, что человек видит на карточке одобрения слияния, — не задано ничем; ревьюер повторит форму `changes` (круг, счёт по уровням, номера находок) или не скажет ничего полезного.
  Fix: «On `converged`: note_summary in plain words whether the change is ready to merge; note_body two or three plain lines: what was found and fixed, what stays open and its risk, no ids.» Passes: 3/3

- **F2.2** [medium] `flows/task.yaml:30` (state `design`)
  > engineering decisions you took for the record. Report `dropped` only when the human
  Сообщение, ведущее к одобрению замысла, требует инженерные решения — то, о чём, по роли аналитика, человека не спрашивают. Карточка становится технической и повторяет раздел «Decisions for the record» документа `design` (заодно критерий 6).
  Fix: note_body — простыми словами, что изменится для пользователя, что не входит и что человеку решить; инженерные решения остаются в `design`. Passes: 3/3 (проходы дали критерии 0, 7, 9; взят 2 — ближе к исправлению: что держит сообщение)

### 3. Готовность и исходы

Без находок (недостающее содержание сообщения `converged` — F2.1). Каждый `do` говорит, когда шаг готов, и условие каждого исхода: `task.yaml:24` «Done when every question you asked is answered or skipped», `:65` «Done when every task of the change's `tasks.md` is checked», `:88` «Done when every finding of this round has a verdict».

### 4. Независимая проверка

- **F4.1** [low] `agents/reviewer.md:53` (gate `merge_ok`, `reads: [ledger]`)
  > open, each with your recommendation, or "none" (`sdlc-settings`). The human decides the
  Человек одобряет слияние pull request, но единственный документ ворот не обязан нести ссылку на этот pull request (она в `build-report`, которого ворота не показывают); `grep -n -i 'url\|link' agents/reviewer.md skills/review-loop/SKILL.md` ничего не находит.
  Fix: в начале итога ревью (см. F7.7) — ссылка на pull request. Passes: 1/3, confirmed (вывод `grep` пуст; близко к F4.1 отчёта 0.7.0 в BACKLOG.md)

### 5. Противоречия

- **F5.1** [medium] `agents/analyst.md:52`
  > - At every scale, a round is one `ask_human` per question: context and your
  Строка отменяет нумерованный список `grilling`, но не его форму вопроса: `grilling/SKILL.md:13` «❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>». Длина `details` нигде не ограничена, так что главный канал аналитика к человеку наследует длинные многоабзацные вопросы с номерами Q.
  Fix: «the question in one line, `details` a few short plain lines (`sdlc-settings`), longer material as an attached artifact». Passes: 3/3 (уровни low/low/medium — взят medium)

### 6. Дублирование

- **F6.1** [low] `flows/task.yaml:56` (state `build`)
  > human's answer there: a comment binds like the design, and an open question of
  Повторяет правило `sdlc-settings` «Approving that gate takes your recommendation unless the», и текст ворот `design_ok` говорит его в третий раз.
  Fix: оставить ссылку на `sdlc-settings`. Passes: 2/3

### 7. Когда звать человека

Ветка к человеку есть для каждого решения (карточки, ворота, вопросы через супервизора). Не хватает того, как писать человеку — это суть просьбы этого прогона.

- **F7.1** [high] `skills/sdlc-settings/SKILL.md:70`
  > - Name things in plain words, not in internal names: what the user of the product will
  Единственное правило кита о простом языке, и оно только о названиях вариантов. Нигде не сказано: всё, что читает человек, — простыми словами, термин только когда нужен; на карточке, в вопросе, сообщении и в записке перед воротами нет кодов (AC-1, D2, F3, номера требований, названия шагов, исходов, артефактов); карточка короткая и понятна без открытия документов; подробности — в документе; человек всегда может спросить подробнее. Агенты пишут человеку жаргоном своих документов — ровно жалоба человека.
  Fix: заменить этот пункт одним правилом в «Talking to the human» (этот скилл читают все пять ролей, его описание: «before any message to the human»); то же — в R14 BLUEPRINT. Passes: 3/3 (уровни high/medium/high — взят high; проходы дали критерии 0 и 7, взят 7: требования в BLUEPRINT ещё нет)

- **F7.2** [medium] `skills/sdlc-settings/SKILL.md:63`
  > - A question about a defect or a problem goes: what is wrong, why it is built so (the
  Вместе со строкой 66 («What the human must read before answering goes into the same message as the question») каждый вопрос о дефекте несёт в `details` причину с историей, все варианты и последствия — длинная плотная карточка, на которую жалуется человек. Путь через приложенный документ есть, но не по умолчанию для длинного.
  Fix: на карточке — вопрос, две-три простые строки «что не так и почему», рекомендация; история, логи и доказательства — в приложенном артефакте. Passes: 3/3

- **F7.3** [medium] `agents/supervisor.md:44`
  > per question, whole, with the worker's context and your recommendation; send their
  «Whole» велит супервизору переслать вопрос работника как пришёл; ревьюер присылает «the finding, the options and your recommendation» (`reviewer.md:44`), то есть строку журнала с номером, уровнем и `file:line`. Так коды попадают на карточку человека.
  Fix: «rewritten for the human as `sdlc-settings` says; the worker's ids and evidence stay in its artifact, attached». Passes: 3/3

- **F7.4** [medium] `agents/supervisor.md:55`
  > `recommend` on its card: the ledger's open findings, where the loop stands, and
  У предела кругов на карточку идут открытые находки журнала — на деле номера, уровни, судьбы. На обычных воротах (`:52-53`, «(`design` at `design_ok`; `ledger` at `merge_ok`) and your advice with its reason.») — имена артефактов и ворот и никакого предела длины.
  Fix: «in a few plain lines: what is still wrong and how much it matters, and `continue` or `cancel` with why; the findings stay in the ledger»; документ называть «замысел», «итог ревью». Passes: 3/3

- **F7.5** [medium] `agents/supervisor.md:49`
  > ask the human by card (`ask_human`, with the choice "settled") with the command and its
  Сырой вывод команды идёт на карточку; человеку приходится в нём искать, что сломалось и что делать.
  Fix: на карточке одна-две простые строки — что сломалось и что сделать человеку; команда и вывод — в приложенном артефакте. Passes: 2/3 (проход 1 отметил это в таблице мест, проход 3 — находкой)

- **F7.6** [medium] `agents/analyst.md:87`
  > - the change's name, the scope and out of scope, the acceptance criteria numbered AC-1,
  Документ, по которому человек одобряет замысел, начинается с технических полей (глубина ревью, ветки, имя изменения, номера AC) и кончается всеми файлами изменения целиком (`:92` «then each file of the change in full under its path, and the names of the mock-ups.»). Нескольких строк простыми словами — что меняется для пользователя — нет; человеку, переключающемуся между сессиями, приходится читать спецификацию.
  Fix: первым пунктом `design` — несколько простых строк: что увидит пользователь, что не входит, что нужно решить человеку; технические поля и файлы — ниже, для агентов. Passes: 3/3 (критерии 0, 9, 9 — взят 7, как у правила F7.1)

- **F7.7** [medium] `agents/reviewer.md:49`
  > Write the artifact `ledger` whole on every visit, in the settings' chat language: the
  Человек решает о слиянии по журналу, а журнал — таблица `review-loop` (`F1 | 1 | breadth: tests | … | blocker | fix | form.tsx:212`) и итоговый отчёт, начинающийся с метрик (`review-loop/SKILL.md:149` «Rendered from the ledger, for the human's merge decision and the archive:»). Ничего в нём не написано для человека.
  Fix: в одном месте (`review-loop`, «Closing report», или раздел «The ledger» роли) — начать с трёх-пяти простых строк для решения о слиянии: что проверено, что осталось открытым и почему это приемлемо, ссылка на pull request; таблица — ниже. Passes: 3/3

- **F7.8** [medium] `skills/review-loop/SKILL.md:143`
  > cap, if the criterion still fails, ask the human with the open findings and your
  Здесь «ask the human» напрямую, а тот же скилл в `:120` говорит «ask the human through the supervisor», и R14 ведёт вопросы ревьюера через супервизора; роль ревьюера (`:44`) покрывает только решения о рамках и правилах продукта. Ревьюер может сам вызвать `ask_human` и выложить человеку открытые находки с номерами.
  Fix: «ask the human through the supervisor». Passes: 1/3, confirmed (строка 120 того же файла: «start a fresh agent, say so in the ledger and ask the human through the supervisor»)

### 8. Петли на повторном визите

Без находок. `review`: `max_visits: 6`, `produces: [ledger]`, «mark each of its findings RESOLVED or STILL OPEN first»; `design` и `build-report` пишутся целиком на каждом визите («write `design` whole again», «Write the artifact `build-report` whole on every visit»).

### 9. Краткость и «почему»

- **F9.1** [low] `flows/task.yaml:37` (state `design`)
  > `design_ok` saying so". A skipped status question leaves the status as it is; say so in `design` and in
  Готовый текст для человека в `design` содержит имя ворот `design_ok`.
  Fix: «kept; to drop it, reject the design and say so». Passes: 2/3

- **F9.2** [low] `flows/task.yaml:102` (gate `merge_ok`)
  > names takes the worker's recommendation unless your comment answers it otherwise.
  Вопрос ворот, который читает человек, — в терминах кита и LADO: «ledger», «worker», «integrator», «merge commit»; у `design_ok` (`:44`) — «openspec change».
  Fix: простыми словами: «с открытыми замечаниями ревью», «рекомендация, данная с вопросом». Passes: 3/3

- **F9.3** [low] `agents/supervisor.md:62`
  > - **At `done`**, the pull request is merged. Pass on the integrator's note: what was
  Сообщение интегратора — pull request, коммит слияния и шаги git (`task.yaml:113`); «Pass on» приглашает переслать его как есть.
  Fix: «Tell the human in plain words what was merged and what is left for them». Passes: 2/3

### 10. Описания скиллов

Без находок. Каждый свой скилл говорит, что в нём и когда («Use at the start of every step, and before any message to the human or any tracker write»; «Use when you review a pull request or fix what a review found»), соседи названы («The review routine itself is `review-loop`»). `tracker` в `expects.skills`, README называет кит, который его даёт; все зависимые скиллы найдены.

### 11. Нейтральность к провайдеру

Без находок. Только инструменты LADO; `gh` — лишь пример из настроек («`gh pr merge <n> --merge` or the settings' tool's equivalent»); файлы скилла через `${SKILL_DIR}`; «ask your human partner» скиллов направлено супервизору (`developer.md:39`).

### 12. Безопасность и рамки

Без находок. Слияние только после `merge_ok`; «no force, ever» (`developer.md:53`); новая задача в трекере только по «explicit "yes, create"»; пропущенный вопрос перед действием — это «нет» (`sdlc-settings:59-62`); при отмене «Ask before you close anything».

## Известные дыры

| Известная дыра | Находка или как кит с ней справляется |
|---|---|
| 1. Красная проверка без учёта внешней причины | `engineering-rules` «A red check»: «A cause outside it (a missing tool, no network, a runner that fails at random, a broken pipeline) says nothing about the work»; интегратор различает причины в шагах 2–3 |
| 2. Работа вне потока, слияние без ворот | слияние только в `merge` после `merge_ok`; `supervisor.md:38` «never start a run for a task they did not name»; файл настроек — «only with their yes» |
| 3. Путь вне рабочей копии прогона | `engineering-rules`: «Work only inside the run's worktree, with absolute paths; leave it only by path, never by `cd ..`.»; `git pull --ff-only` супервизора — в своём репозитории, только при чистом `git status --short` |
| 4. Вердикт без порога серьёзности | `review-loop` «Stop criterion»: «the last round found no blocker and no confirmed important finding», уровни определены |
| 5. Зависимый скилл пишет или спрашивает там, где роли нельзя | ревьюер без зависимых скиллов; аналитик: «take the method only … ask for none in the chat»; разработчик: «where a skill says "ask your human partner", goes to the supervisor»; остаётся форма вопроса `grilling` — F5.1 |
| 6. Команды не в ладу с `expects.commands` | `git`, `openspec` запускаются всегда и объявлены; `gh` не объявлен, аналитик проверяет его по настройкам («e.g. `gh auth status`»); `dependencies.lado: ">=0.42"` ≥ 0.30 |
| 7. Роли только для чтения не в ладу с делом | `read-only roles: reviewer`; ревьюер ничего не пишет и не коммитит; `>=0.42` ≥ 0.34; README: «the reviewer is read-only, so the kit does not run on Codex CLI» |

## Не прослежено

- Цель человека этого прогона (простой язык, короткие карточки без кодов, читаемые документы) — не требование раздела 1: R14 (`BLUEPRINT.md:134`) говорит только о языке и о материале вместе с вопросом. Новое правило должно войти в R14 (или новым требованием) и строкой раздела 5; по R15 нужен факт из реальных прогонов — им служат слова человека об опыте прогонов в задаче этого прогона.
- Жёлтая мера бюджета (4 рабочие роли) обоснована в разделе 4 BLUEPRINT (R12, R4).
- Различий потока со скелетом нет: `same as the plan in BLUEPRINT.md`.

## Вопросы человеку

Нет.
