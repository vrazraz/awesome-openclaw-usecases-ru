# Менеджер задач Todoist: прозрачность агента

Максимальная прозрачность для долгих агентных воркфлоу через синхронизацию хода рассуждений и логов прогресса напрямую с Todoist.

## Проблема

Когда агенты выполняют сложные многошаговые задачи (создание full-stack приложения или глубокое исследование), пользователь часто теряет понимание, что агент сейчас делает, какие шаги завершены и где может быть затык. Ручная проверка логов чата утомительна для фоновых задач.

## Что делает

1. **Визуализация состояния**: Создание задач в секциях «🟡 В работе» или «🟠 Ожидание»
2. **Экстернализация рассуждений**: План агента публикуется в описании задачи
3. **Стриминг логов**: Завершения подшагов добавляются как комментарии к задаче в реальном времени
4. **Авто-сверка**: Heartbeat-скрипт проверяет застрявшие задачи и уведомляет пользователя

## Необходимые навыки

Не нужен готовый навык. Просто попросите OpenClaw создать bash-скрипты из руководства ниже.

## Детальное руководство по настройке

### 1. Настройка Todoist

Создайте проект (например, «OpenClaw Workspace»). Создайте секции:
- `🟡 В работе`
- `🟠 Ожидание`
- `🟢 Готово`

### 2. Реализация: скрипты

**`scripts/todoist_api.sh`** (обёртка над API):
```bash
#!/bin/bash
ENDPOINT=$1
METHOD=$2
DATA=$3
TOKEN="YOUR_TODOIST_API_TOKEN"

if [ -z "$DATA" ]; then
  curl -s -X "$METHOD" "https://api.todoist.com/rest/v2/$ENDPOINT" \
    -H "Authorization: Bearer $TOKEN"
else
  curl -s -X "$METHOD" "https://api.todoist.com/rest/v2/$ENDPOINT" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d "$DATA"
fi
```

**`scripts/sync_task.sh`** (управление задачами):
```bash
#!/bin/bash
CONTENT=$1
STATUS=$2
TASK_ID=$3
DESCRIPTION=$4
PROJECT_ID="YOUR_PROJECT_ID"

case $STATUS in
  "In Progress") SECTION_ID="SECTION_ID_PROGRESS" ;;
  "Waiting")     SECTION_ID="SECTION_ID_WAITING" ;;
  "Done")        SECTION_ID="SECTION_ID_DONE" ;;
esac
# ... создание/обновление задачи через API
```

**`scripts/add_comment.sh`** (логирование прогресса):
```bash
#!/bin/bash
TASK_ID=$1
TEXT=$2
ESC_TEXT=$(echo "$TEXT" | sed ':a;N;$!ba;s/\n/\\n/g' | sed 's/"/\\"/g')
PAYLOAD="{\"task_id\": \"$TASK_ID\", \"content\": \"$ESC_TEXT\"}"
./scripts/todoist_api.sh "comments" POST "$PAYLOAD"
```

### 3. Промпт для использования

```text
Я хочу, чтобы ты построил систему визуализации задач в Todoist.

Создай три bash-скрипта в папке 'scripts/':
1. todoist_api.sh (curl-обёртка для Todoist REST API)
2. sync_task.sh (создание/обновление задач с section_id для В работе, Ожидание, Готово)
3. add_comment.sh (публикация логов прогресса как комментариев)

После создания — для каждой сложной задачи:
1. Создавай задачу в «В работе» с полным ПЛАНОМ в описании
2. Для каждого завершённого подшага вызывай add_comment.sh с логом
3. Перемещай задачу в «Готово» по завершении
```

## Связанные ссылки

- [Документация Todoist REST API](https://developer.todoist.com/rest/v2/)
