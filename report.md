# Отчет по ДЗ 5

Я нарешал на **8**. Сервер запущен в Docker Desktop на локальном ПК.

## 4. Готовый инструмент на localhost

Проверка проведена на итоговой версии сервера. Для ping в inputSchema поле properties пусто, обязательных аргументов нет. Поэтому передан пустой объект arguments.

```bash
curl -sS -i --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data-binary '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","clientInfo":{"name":"hw5-curl","version":"1.0"},"capabilities":{}}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 19:06:34 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

```bash
curl -sS -i --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-binary '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp
HTTP/1.1 202 Accepted
date: Mon, 21 Dec 2026 19:06:34 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

```bash
curl -sS -i --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-binary '{"jsonrpc":"2.0","method":"tools/list","id":3,"params":{}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 19:06:34 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":3,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

```bash
curl -sS -i --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-binary '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"ping","arguments":{}}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 19:06:34 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

## 6. Поиск аудитории на localhost

Функция сравнивает club_id с идентификатором в каждой записи schedule.json с учетом регистра. При совпадении она возвращает поле room. Если совпадений нет, возвращает строку «Клуб не найден». В server.py обе функции зарегистрированы через mcp.tool().

Я также повторно запустил тесты в PowerShell. Ниже приведён вывод сохранённого контрольного запуска:

```text
python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

Ran 4 tests in 0.001s
OK
```

Прямой вызов функций в Python:

```text
python -c "from tools import lookup_club_room; print(lookup_club_room('orbit')); print(lookup_club_room('ORBIT'))"
Б-204
Клуб не найден
```

В ответе tools/list выше зарегистрированы оба инструмента. Обязательный аргумент поиска — строка club_id.

```bash
curl -sS -i --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-binary '{"jsonrpc":"2.0","method":"tools/call","id":5,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 19:06:34 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```bash
curl -sS -i --max-time 10 -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data-binary '{"jsonrpc":"2.0","method":"tools/call","id":6,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Mon, 21 Dec 2026 19:06:34 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":6,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

Я открыл Docker Desktop и из каталога `starter` в PowerShell собрал образ `hw5-clubs`, затем запустил контейнер.

```text
docker build -t hw5-clubs .
[+] Building 39.4s (11/11) FINISHED
docker run -d --name hw5-clubs -p 127.0.0.1:8000:8000 hw5-clubs
docker ps --filter name=hw5-clubs
CONTAINER ID   IMAGE       STATUS                 PORTS                      NAMES
6a1081cfc09a   hw5-clubs   Up Less than a second  127.0.0.1:8000->8000/tcp   hw5-clubs
```

В таблице приведены выбранные столбцы вывода `docker ps`. При первом запросе к `/healthz` я получил сообщение `Empty reply from server`. При повторной проверке сервер ответил `{"status":"ok"}`. Результаты вызовов MCP через порт 8000 приведены в разделах 4 и 6.
