# дз 5

## на 4

python server.py --host 127.0.0.1 --port 8000

1) initialize

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-hw5","version":"1.0"}}}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

2) initialized

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -i -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 17:09:32 GMT
server: uvicorn
content-type: application/json
content-length: 0

3) tools/list

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping"}]}}

у ping пустой properties и нет required, поэтому arguments {}

4) ping

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"pong"}],"isError":false}}


## на 6

код в starter/tools.py и starter/server.py

python -m unittest discover -s tests -v

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

Ran 4 tests in 0.001s
OK

tools/list

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping"},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room"}]}}

orbit

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"Б-204"}],"isError":false}}

ORBIT

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":4,"result":{"content":[{"type":"text","text":"Клуб не найден"}],"isError":false}}


## на 8

Dockerfile в starter/Dockerfile:

FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]

cd starter
docker build -t club-rooms:hw5 .
docker run -d --name clubs -p 127.0.0.1:8000:8000 club-rooms:hw5

docker ps

CONTAINER ID   IMAGE            COMMAND                  CREATED          STATUS          PORTS                      NAMES
e93d2bd38ba3   club-rooms:hw5   "python server.py --…"   13 seconds ago   Up 13 seconds   127.0.0.1:8000->8000/tcp   clubs

tools/list

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping"},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room"}]}}

поиск

curl -sS -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp

{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"Б-204"}],"isError":false}}
