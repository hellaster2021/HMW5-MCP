# Отчет по ДЗ 5

Я нарешал на **10 баллов**.

## 4. Готовый инструмент на localhost

Запустил исходный MCP-сервер локально без Docker:

```bash
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

### initialize

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер согласовал версию протокола 2025-11-25.
Идентификатор сессии не был выдан.

### notifications/initialized

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ:

```text
HTTP/1.1 202 Accepted
content-length: 0
```

### tools/list

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### tools/call

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В inputSchema инструмента ping поле properties пустое,
поэтому инструмент не принимает аргументов.
При вызове передал пустой объект arguments: {}.

## 6. Поиск аудитории на localhost

В tools.py реализовал функцию lookup_club_room.
Она перебирает клубы из schedule.json и сравнивает
их идентификаторы с переданным club_id.
При совпадении возвращает аудиторию,
иначе возвращает строку "Клуб не найден".

В server.py импортировал и зарегистрировал функцию.

### Вывод тестов

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

Перезапустил локальный сервер с обновленным кодом.
Повторил initialize и notifications/initialized.
Получил HTTP 200 и HTTP 202 соответственно.

### Список инструментов после регистрации

Повторил запрос tools/list из предыдущего раздела.

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Инструмент lookup_club_room принимает обязательный
строковый аргумент club_id.

### Поиск orbit

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### Поиск ORBIT

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

Поиск учитывает регистр символов.
Отсутствие клуба не является ошибкой выполнения инструмента.

## 8. Контейнер на ВМ

Создал виртуальную машину в Yandex Cloud с Ubuntu 24.04.
Подключился к ней по SSH и перенес файлы проекта.

### Сборка и запуск

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker

cd ~/mcp_server/starter
sudo docker build -t club-mcp .
sudo docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```

Результат сборки:

```text
Successfully built b80b0c4e2bf1
Successfully tagged club-mcp:latest
```

### Проверка контейнера

```bash
sudo docker ps
```

```text
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES
e9d70c09d771   club-mcp   "python server.py --…"   8 seconds ago   Up 7 seconds   127.0.0.1:8000->8000/tcp   club-mcp
```

```bash
curl http://127.0.0.1:8000/healthz
```

```json
{"status":"ok"}
```

Внутри контейнера сервер слушает 0.0.0.0:8000.
На виртуальной машине порт опубликован только на 127.0.0.1:8000.

В том же SSH-сеансе повторил запросы initialize,
notifications/initialized, tools/list и tools/call.

Инициализация: HTTP 200 OK, версия 2025-11-25.
Подтверждение инициализации: HTTP 202 Accepted.

### Список инструментов на ВМ

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Ответ: HTTP 200 OK.
В списке присутствуют ping и lookup_club_room.
У lookup_club_room обязательный строковый аргумент club_id.

Фрагмент ответа tools/list на ВМ (поля name, description и inputSchema):

```json
[
  {
    "name": "ping",
    "description": "Проверить связь с сервером",
    "inputSchema": {
      "properties": {},
      "type": "object",
      "title": "pingArguments"
    }
  },
  {
    "name": "lookup_club_room",
    "description": "Найти аудиторию клуба по точному идентификатору",
    "inputSchema": {
      "properties": {
        "club_id": {
          "title": "Club Id",
          "type": "string"
        }
      },
      "required": [
        "club_id"
      ],
      "type": "object",
      "title": "lookup_club_roomArguments"
    }
  }
]
```

Конец исходного вывода в терминале не сохранился полностью; выше приведены только подтвержденные поля.

### Вызов поиска на ВМ

```bash
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Ответ: HTTP 200 OK.

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

В качестве MCP-клиента использовал Visual Studio Code
с GitHub Copilot в режиме Agent.

Для подключения к серверу на виртуальной машине
создал SSH-туннель с локального порта 18000
на порт 8000 виртуальной машины.

```bash
ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes -o ExitOnForwardFailure=yes -N -L 127.0.0.1:18000:127.0.0.1:8000 yc-user@VM_IP
```

В команде VM_IP заменяет фактический адрес машины.

Проверил туннель:

```bash
curl http://127.0.0.1:18000/healthz
```

```json
{"status":"ok"}
```

Конфигурация mcp.json:

```json
{
    "servers": {
        "club-mcp": {
            "url": "http://127.0.0.1:18000/mcp",
            "type": "http"
        }
    },
    "inputs": []
}
```

Клиент обнаружил два MCP-инструмента.

Задал ассистенту вопрос:
"В какой аудитории встречается студенческий клуб с идентификатором orbit?"

Ассистент самостоятельно выбрал инструмент lookup_club_room.

Аргументы:

```json
{"club_id":"orbit"}
```

Результат: Б-204.

Ассистент сообщил, что студенческий клуб orbit
встречается в аудитории Б-204.

Скриншот демонстрации:

![Вызов MCP-инструмента через SSH-туннель](mcp_demo.png)
