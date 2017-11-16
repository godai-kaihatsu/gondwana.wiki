# GetProductName

製品の名称を取得。

## params

n/a

## result

```cpp
<string> // アプリケーションの名称
```

## Example

request:

```sh
curl -Ss -i http://127.0.0.1:50080/api/json-rpc-2.0/ -X POST --data '{ "jsonrpc": "2.0", "id": null, "method": "GetProductName" }'
```

response-header:

```sh
HTTP/1.1 200 OK
Content-Length: 55
Content-Type: application/json
```

response-body:

```json
{
        "jsonrpc": "2.0",
        "id": null,
        "result": "G4"
}
```
