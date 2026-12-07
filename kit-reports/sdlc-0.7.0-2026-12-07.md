# Отчёт о ките: sdlc 0.7.0

- Дата: 2026-12-07
- Кит: worktree рана `improve/sdlc-8` (корень репозитория), путь дан задачей
- Коммит: 9a536a9
- Оценил: критик kit-builder (слои a и b)
- Режим: полная оценка (шаг `assess` рана `improve/sdlc-8`, задача LAD-375). Отчёт `kit-reports/sdlc-0.7.0-2026-10-25.md` — повторная оценка, а не полная, поэтому вместо новой оценки его взять нельзя, он служит только фоном. Текст кита с его коммита 01e58c3 не менялся: `git diff --stat 01e58c3 -- kit.yaml README.md BLUEPRINT.md agents flows skills` пуст.
- Проходы: три независимых суб-агента, у каждого свой вход: 1 — `kit.yaml` и роли, 2 — `flows/task.yaml` по состояниям, 3 — свои скилы, потом роли. Каждый прочитал зависимые скилы: brainstorming, writing-plans, test-driven-development, systematic-debugging и verification-before-completion из superpowers v6.4.1, grilling из mattpocock-skills v1.2.3, а также `tracker` из tracker-jira-server 1.6.0 и tracker-yougile 0.5.0. Критик сверил все цитаты (`grep -nF`), объединил находки и подтвердил одиночные по файлам. Одиночных отброшено: 5 — супервизор не называет ран в вопросе; что делать после предложения разбить задачу; гейт `design_ok` не говорит о push; `.comet.yaml` в описании `openspec-changes`; «no force» в трёх местах. Вред у них — только рассуждение, или повтор короче указателя. Оставлено как подтверждённые: 3 (F6.1, F7.1, F9.1).

Находки — это кандидаты, которые взвешивает человек, а не оценка «прошёл / не прошёл».

## Карточка

| Слой | Результат |
|---|---|
| a. `lado kits check` | OK; 0 предупреждений |
| a. Бюджет | жёлтый; Worker roles = 4 (обосновано в блупринте: R12, R4); `agents/analyst.md` — 800 слов, ровно на границе зелёного |
| a. Флоу | 1 нарисован; совпадает со скелетом блупринта |
| b. Рубрика | 7 находок (0 high, 4 medium, 3 low); 6 из 12 критериев без находок |
| Охват | полная оценка всего кита: 16 файлов (`kit.yaml`, `README.md`, `BLUEPRINT.md`, 5 ролей, 1 флоу, 7 файлов скилов) |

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
# Complexity budget: sdlc 0.7.0

| Measure | Where | Value | Green / yellow up to | Zone |
|---|---|---|---|---|
| Worker roles (not supervisor) | kit | 4 | 3 / 5 | yellow |
| Work steps in a flow | flows/task.yaml | 4 | 5 / 8 | green |
| Gates in a flow | flows/task.yaml | 2 | 2 / 3 | green |
| Words in a role prompt | agents/analyst.md | 800 | 800 / 1500 | green |
| Words in a role prompt | agents/developer.md | 693 | 800 / 1500 | green |
| Words in a role prompt | agents/integrator.md | 711 | 800 / 1500 | green |
| Words in a role prompt | agents/reviewer.md | 463 | 800 / 1500 | green |
| Words in the lead's prompt | agents/supervisor.md | 767 | 1000 / 1500 | green |
| Own skills | kit | 4 | 5 / 10 | green |
| MCP servers | kit | 0 | 2 / 4 | green |

## Similar paragraphs (one rule, one place; 55% similar or more)

none

Overall: yellow
```

### Флоу

![task](sdlc-0.7.0-2026-12-07/task.svg)

```
same as the plan in BLUEPRINT.md (exit status 0)
```

## Исправить в первую очередь

1. Раунд вопросов аналитика — по одному вызову `ask_human` на вопрос, у каждого свои `choices`, рекомендованный вариант первым; правка не должна увеличить промпт (F5.1, это и есть задача LAD-375).
2. Сказать, что значит пропущенный (Skip) или отклонённый вопрос, — в `sdlc-settings` «Talking to the human», а не в промпте аналитика (F3.1).
3. Показывать на гейте `merge_ok` то, что сливается: pull request, проверенный head, целевую ветку (F4.1).
4. Оставить правило выбора проходов ревью в одном месте — в `review-loop` (F6.1).

## Находки

### 1. Границы ролей

Без находок. Права каждой роли названы: «You write documents and mock-ups; code is the developer's» (`agents/analyst.md:13-14`), «change no file, branch or commit» и `read_only: true` у ревьюера (`agents/reviewer.md:17`, `:9`), «You change no code and write to the tracker only when the human asks you to» (`agents/supervisor.md:11-12`). Архив, мерж и записи в трекер после мержа делает только интегратор. Ни одно действие не принадлежит двум ролям.

### 2. Передачи между шагами

Без находок. `design` читает `build-report`, `build` — `design` и `ledger`, `review` — `design` и `build-report`, `merge` — `design` и `ledger`. Каждый `do` говорит, что содержит артефакт, в том числе при `dropped`: «`design` then says why». `needs` нет. У `merge` нет `produces`: его итог — заметка, которую супервизор передаёт человеку на `done`.

### 3. Готовность и исходы

- **F3.1** [medium] `flows/task.yaml:24` (state `design`)
  > Done when the human has answered every question you asked, the change's files are
  В карточке LADO у каждого вопроса есть «Skip», а всю карточку можно отклонить («Dismissed #<id>»). Ни роль, ни `do`, ни `sdlc-settings` не говорят, что значит пропущенный вопрос: `grep -rn -i "skip\|dismiss" agents skills/sdlc-settings flows` находит только пропускаемые типы задач трекера. Условие готовности тогда не выполняется. Один аналитик спросит снова (лишний раунд), другой решит сам, хотя «decisions are the human's», третий будет ждать. Когда вопросы пойдут по одному на вызов (F5.1), «Skip» станет обычным ответом. Та же дыра — в карточке супервизора с вариантом «settled» (`agents/supervisor.md:47`).
  Fix: один пункт в `sdlc-settings` «Talking to the human» (промпт аналитика на лимите): «A skipped or dismissed question is answered with your recommendation: record it as such (the analyst under "Decisions for the record"), and ask it again only when nothing can go on without it». В `do`: «answered or skipped». Passes: 3/3 (проходы 1 и 3 дали критерий 3, проход 2 — 7; взят критерий 3, ближайший к исправлению).

### 4. Независимая проверка

- **F4.1** [medium] `flows/task.yaml:90` (gate `merge_ok`)
  > reads: [ledger]
  Гейт просит одобрить «Archive the change and merge the pull request into its target branch» — действие, которое трудно отменить. Показывает он только `ledger`, а ни реестр, ни closing report (`skills/review-loop/SKILL.md`, «The ledger», «Closing report») не обязаны называть pull request, проверенный head или целевую ветку. Они есть в `build-report` («- the pull request's URL, the pushed head, and what was written to the tracker.», `agents/developer.md:88`) и в `design`. Человек одобряет мерж, не видя, что именно и куда сливается.
  Fix: `reads: [design, build-report, ledger]`, или в шапке `ledger` — URL pull request, проверенный head и целевая ветка. Passes: 2/3 (проход 2 оценил как medium, проход 3 — как low; взят medium).

### 5. Противоречия

- **F5.1** [medium] `agents/analyst.md:53-55` (state `design`)
  > why (scope, non-goals, acceptance), then on how. Ask a round as one `ask_human` card:
  > numbered questions in `details`, each with context and your recommended answer; such
  > rounds replace brainstorming's one question at a time. A frontier still growing after
  Весь раунд уходит в `details` одного вызова, поэтому у вопросов не может быть своих вариантов. Это расходится с «- Ask the human a question only with `ask_human`, with choices when there are some,» (`skills/sdlc-settings/SKILL.md:44`) и с карточкой LADO: все открытые `ask_human` одного агента LADO показывает одной карточкой, у каждого вопроса свои кнопки, «Other…» и «Skip». В установленном LADO 0.50.0 это `answer_questions`: «The human's replies to open questions of one agent (a tab of the UI's waiting card)», `lado/runtime.py`. Сейчас человек набирает «1: …, 2: …» в одно поле, а аналитик от рана к рану по-разному сопоставляет текст с вопросами. Формат grilling («Ask the whole frontier in one round: number each question and give your recommended answer», `grilling/SKILL.md:8`) нумерует вопросы в одном сообщении; кит должен явно перекрыть его так же, как сейчас перекрывает «one question at a time» из brainstorming. Похоже устроены ещё два места: `flows/task.yaml:30-31` («ask, … on the `ask_human` card where you propose dropping it, whether to move it back and» — два решения на одной карточке: бросить ли задачу и в какой статус её вернуть) и `agents/supervisor.md:43-44` («goes to them by card (`ask_human`), whole, with the worker's context and your recommendation»). У супервизора «whole» значит «без сокращений», но если воркер прислал несколько вопросов, они окажутся на одной карточке.
  Fix: не увеличивая промпт, — «Ask a round as one `ask_human` per question: its context and your recommendation in `details`, its options in `choices`, the recommended first; such rounds replace brainstorming's one question at a time and grilling's numbered list.» В `task.yaml:30-31` — вопрос о статусе отдельным `ask_human` рядом с предложением бросить задачу. В `supervisor.md:43-44` — «by card (`ask_human`), one per question, whole, …». Passes: 3/3 (проходы 1 и 2 дали критерий 7, проход 3 — 5; взят 5: правка снимает расхождение с `sdlc-settings` и LADO).

### 6. Дублирование

- **F6.1** [medium] `agents/reviewer.md:34-35`
  > Choose the passes by the round and the design's review depth: breadth on the first round
  > of a full change, precision otherwise. A hotfix or tweak whose diff turns out to touch
  То же правило есть в `skills/review-loop/SKILL.md:62-63`, и две копии уже расходятся:
  > 2. **Local pass.** Breadth on the first round of a full change (the role and the
  >    design's review depth decide), and on a round after a fix that reshaped the design;
  В роли — «precision otherwise», и прохода вширь после правки, изменившей дизайн, там нет. В скиле нет расширения для рискованного hotfix или tweak, которое обещает `agents/analyst.md:44` («the reviewer widens it for a risky diff»). Поэтому на одном и том же раунде ревьюер может выбрать любой из двух проходов.
  Fix: правило — только в `review-loop` «A round» 2, вместе с расширением для hotfix и tweak; в роли — «Choose the passes as `review-loop` says ("A round", 2); say in the ledger why you widened one.» Passes: 1/3, confirmed (обе цитаты выше найдены `grep -nF` в своих файлах, расхождение видно по тексту).

- **F6.2** [low] `flows/task.yaml:108-110` (state `merge`)
  > cause outside the work, a CI past its time ceiling or a host that refuses the merge
  > is no outcome: send it to the supervisor and stay in `merge` (your role, "Merge").
  Это пересказ правила роли («A cause outside the work, a CI past the ceiling, or a host that refuses the merge (branch protection, missing approvals) goes to the supervisor with», `agents/integrator.md:45-47`), а не короткая ссылка. Две копии придётся держать в согласии.
  Fix: в `do` — «A cause outside the work is no outcome (your role, "Merge").» Passes: 2/3.

### 7. Когда звать человека

- **F7.1** [low] `agents/analyst.md:57`
  > - **Hotfix and tweak.** Ask only what you cannot settle from the task and the code.
  Правило задавать вопросы раундами стоит только в пункте **Full**. На hotfix и tweak действует путь «bounded» из brainstorming: «2. **Ask clarifying questions** — one at a time, the ones that matter» (`brainstorming/SKILL.md:124`). Значит, вопросы по hotfix уходят по одному, с ожиданием после каждого, а по full — раундом.
  Fix: при правке F5.1 вынести правило раунда из **Full** в общий пункт для всех масштабов; так пункт Full станет короче, и промпт не вырастет. Passes: 1/3, confirmed (`brainstorming/SKILL.md:124`, цитата выше; правило раунда в `analyst.md:53` стоит внутри пункта «- **Full.**»).

### 8. Петли при повторном визите

Без находок. У `review` есть «max_visits: 6» (`flows/task.yaml:69`) и «mark each of its findings RESOLVED or STILL OPEN first» (`:76`). `design`, `build-report` и `ledger` пишутся целиком на каждом визите. `build` знает, где лежат находки: «the reviewer's `ledger` (fix every finding whose fate is "fix")». Петля `design`↔`build` ограничена гейтом `design_ok`.

### 9. Краткость и «почему»

- **F9.1** [low] `agents/integrator.md:59-60`
  > no longer read (the README says how to move it). A comment by a template: fill it in
  > the settings' tracker comment language (**Comments**) from the pull request's
  Жирное «**Comments**» выглядит как раздел `.lado/sdlc.md`, но такого раздела нет. Язык задан в **Languages** («- Tracker comments: English», `skills/sdlc-settings/sdlc.example.md:10`), а «**Comments**» — это пункт о Markdown внутри «Writing to the tracker» (`skills/sdlc-settings/SKILL.md:86`). Интегратор, следуя «lacks a section your step needs, stop and send the supervisor» (`sdlc-settings`), может остановиться без причины.
  Fix: «the tracker comment language of **Languages**». Passes: 1/3, confirmed (`grep -n "^## " skills/sdlc-settings/sdlc.example.md` не находит раздела Comments).

### 10. Описания скилов

Без находок. Каждый свой скил говорит, что он содержит и когда его использовать. `engineering-rules` и `review-loop` ссылаются друг на друга («The review routine itself is `review-loop`»). Каждый зависимый скил нужен своей роли, в `dependencies.skills` объявлены папки самих скилов. `tracker` указан в `expects.skills`, README называет tracker-jira-server, а `skills/tracker` есть и в tracker-jira-server 1.6.0, и в tracker-yougile 0.5.0.

### 11. Нейтральность к провайдеру

Без находок. Имён инструментов CLI, слэш-команд и моделей нет. `gh` встречается только как пример («e.g. `gh`», «or the settings' tool's equivalent»). Шаблон берётся через `${SKILL_DIR}/sdlc.example.md`. README: «the reviewer is read-only, so the kit does not run on Codex CLI».

### 12. Безопасность и границы

Без находок. Push и pull request идут после `design_ok`, архив, мерж и удаление удалённой ветки — после `merge_ok`. Мерж без второго `merge_ok` при конфликте только в changelog обоснован в R10. У `git reset --keep` и `git merge --abort` названы условия. `discard=true` — только после вопроса или когда видно, что PR смержен. `.lado/sdlc.md` коммитится «only with their yes» (`agents/supervisor.md:22`). Новая задача в трекере создаётся только после явного «yes, create».

## Известные дыры

| Известная дыра | Находка или как кит её закрывает |
|---|---|
| 1. Красная проверка возвращается без учёта причины в окружении | `skills/engineering-rules/SKILL.md` «A red check»: «A cause outside it (a missing tool, no network, a runner that fails at random, a broken pipeline) says nothing about the work»; интегратор (`agents/integrator.md:35-38`, `:45-48`) и `review-loop` (шаг 4) ссылаются на это правило |
| 2. Работа вне флоу, мерж без гейта | Вся работа идёт в ранах `task` («never start a run for a task they did not name»), мерж — шаг `merge` после `merge_ok`. Единственный коммит супервизора вне рана (`.lado/sdlc.md`) — «only with their yes» |
| 3. Путь вне worktree рана | «Work only inside the run's worktree, with absolute paths; leave it only by path, never by `cd ..`» (`engineering-rules`); `git pull --ff-only` супервизор делает в своём репозитории, только на базовой ветке и при пустом `git status --short` |
| 4. Вердикт без порога важности | «the last round found no blocker and no confirmed important finding» (`review-loop`, «Stop criterion»); «Minor findings do not start another round» |
| 5. Зависимый скил пишет или спрашивает там, где роли нельзя | brainstorming, grilling и writing-plans есть только у аналитика, который говорит с человеком напрямую, и от них берётся «the method only»; «ask your human partner» у разработчика идёт супервизору (`agents/developer.md:39`); у read-only ревьюера нет скилов superpowers. Формат раунда из grilling — F5.1 |
| 6. Команды не совпадают с `expects.commands` | `expects commands: git, openspec` покрывают всё, что запускается на любом проекте; CLI код-хостинга задаётся настройками проекта и не объявлен (README: «the code host's CLI that the project's settings name (e.g. `gh`)»); `>=0.42` не ниже 0.30 |
| 7. Read-only роли не совпадают с тем, что делают | `read-only roles: reviewer`; ни одна роль, которая пишет или коммитит, не read-only; `>=0.42` не ниже 0.34 (сверено вручную); README: «so the kit does not run on Codex CLI» |

## Не прослежено

Ничего. Каждая роль, шаг, гейт и скил связаны с требованием в разделе 3 блупринта. Жёлтая мера «Worker roles = 4» обоснована (R12, R4). `--compare` различий не печатает. Правило «один вопрос — одна карточка» в R14 пока не записано («A question to the human is a card (`ask_human`, with choices when there are some)»): при правке F5.1 нужно обновить и R14, и строку раздела 5.

## Вопросы человеку

1. **Какой LADO требовать.** Карточка с отдельными кнопками у каждого вопроса есть в установленном LADO 0.50.0 (`answer_questions`), но заметки к релизам 0.41–0.50 её не называют. Описание `ask_human` в 0.50.0 об этом ещё не говорит (LAD-368). На более старом LADO несколько вызовов `ask_human` дают отдельные карточки, ответы приходят по одному, и аналитик может начать следующий раунд, не дождавшись остальных. Рекомендация: поднять `dependencies.lado` до релиза, где есть LAD-28 (не ниже `">=0.50"`), и поправить строку README «You need LADO 0.42 or newer».
2. **Что значит Skip (F3.1).** Рекомендация: пропущенный или отклонённый вопрос отвечается рекомендацией агента, которая записывается как таковая (у аналитика — в «Decisions for the record»), и задаётся снова только когда без него нельзя идти дальше. Правило — в `sdlc-settings`, не в промпте аналитика.
3. **Что брать в эту версию при заморозке правил (R15).** Факт из реального использования есть только для F5.1 (LAD-368). F3.1 и F7.1 следуют из той же перемены в LADO и из той же фразы. F4.1, F6.1, F6.2 и F9.1 пришли из отчёта критика. Рекомендация: в 0.8.0 взять F5.1, F3.1 и F7.1, остальное записать в `BACKLOG.md`.

## Найдено по пути

- `[lado]` Описание инструмента `ask_human` в LADO 0.50.0 (`lado/mcp_server.py`) не говорит, что открытые вопросы одного агента собираются в одну карточку и что вопрос нужно задавать одним вызовом. Агент узнаёт это только из текста кита. LAD-368, судя по всему, ещё не выпущена.
- `[lado]` Заметки к релизам LADO 0.41–0.50 не называют общую карточку вопросов (LAD-28), поэтому версию, которую должен требовать кит, по ним не определить.
