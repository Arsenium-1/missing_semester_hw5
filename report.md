# ДЗ 5. Поиск аудитории клуба

Выполнено на **8 баллов**.

Проверки выполнены на локальном ПК с Ubuntu.

## 4. Проверка исходного сервера

У `ping` в `inputSchema` объект `properties` пуст и нет обязательных полей. Поэтому в `arguments` передан `{}`. Уведомление отправлено без `id`, ответ HTTP 202 не содержит тела.

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/original$ python server.py --host 127.0.0.1 --port 8000
```

#### initialize

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/original$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5","version":"1.0"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:10 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

#### notifications/initialized

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/original$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 16:32:10 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

#### tools/list

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/original$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:10 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

#### tools/call

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/original$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:10 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

## 6. Поиск аудитории

Поиск сравнивает идентификаторы с учётом регистра. Для `orbit` ожидается «Б-204», для `ORBIT` — «Клуб не найден».

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ python server.py --host 127.0.0.1 --port 8000
```

#### initialize

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5","version":"1.0"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:11 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

#### notifications/initialized

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 16:32:11 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

#### tools/list

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:11 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

#### tools/call

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:11 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

#### tools/call

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:11 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Запуск в Docker на локальном ПК

Порт опубликован на 127.0.0.1. Журнал сборки опущен.

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ docker build -t hw5-olw_qw4t .
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ docker run --rm -d --name hw5-olw_qw4t -p 127.0.0.1:8000:8000 hw5-olw_qw4t
9dae583bcced9ff66a99d30629e23f40c426b44d848ae7f55d7c2e409c3aad44
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ docker ps --filter name=hw5-olw_qw4t
CONTAINER ID   IMAGE          COMMAND                  CREATED        STATUS        PORTS                      NAMES
9dae583bcced   hw5-olw_qw4t   "python server.py --…"   1 second ago   Up 1 second   127.0.0.1:8000->8000/tcp   hw5-olw_qw4t
```

#### initialize

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5","version":"1.0"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:34 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

#### notifications/initialized

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 16:32:34 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

#### tools/list

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/list","id":2}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:34 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

#### tools/call

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:34 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

#### tools/call

```console
arsenium@arsenium-Vivobook-ASUSLaptop-M6500QC-M6500QC:~/hw5-olw_qw4t/starter$ curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' http://127.0.0.1:8000/mcp
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 16:32:34 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```
