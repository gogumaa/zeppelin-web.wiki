## Keeping connection alive 

Ping pong keeps the connection alive

Send every 10 sec:
```
{"op":"PING","principal":"anonymous","ticket":"anonymous","roles":"[]"}
```

## CONFIGURATIONS

To get Zeppelin configuration

Send:
```
{"op":"LIST_CONFIGURATIONS","principal":"anonymous","ticket":"anonymous","roles":"[]"}
```

Receive:
```
{
  "op": "CONFIGURATIONS_INFO",
  "data": {
    "configurations": {
		isRevisionSupported: "true",
		zeppelin.anonymous.allowed: "true",
		...
	}
  },
  "ticket": "anonymous",
  "principal": "anonymous",
  "roles": ""
}
```

## LIST NOTEBOOKS

Send:
```
{"op":"LIST_NOTES","principal":"anonymous","ticket":"anonymous","roles":"[]"}
```

Receive:
```
{
  "op": "NOTES_INFO",
  "data": {
    "notes": [
      {
        "name": "Zeppelin Tutorial/Basic Features (Spark)",
        "id": "2A94M5J1Z"
      },
      ...
    ]
  },
  "ticket": "anonymous",
  "principal": "anonymous",
  "roles": ""
}
```

## GET NOTEBOOK

Send:

```
{"op":"GET_NOTE","data":{"id":"2A94M5J1Z"},"principal":"anonymous","ticket":"anonymous","roles":"[]"}
```

Receive:

```
{
  "op": "NOTE",
  "data": {
    "note": {
      "paragraphs": [
        ....
      ],
      "name": "Zeppelin Tutorial/Basic Features (Spark)",
      "id": "2A94M5J1Z",
      "noteParams": {},
      "noteForms": {},
      "angularObjects": {
        "md:shared_process": [],
        "spark:shared_process": []
      },
      "config": {
        "looknfeel": "default",
        "isZeppelinNotebookCronEnable": false
      },
      "info": {}
    }
  },
  "ticket": "anonymous",
  "principal": "anonymous",
  "roles": ""
}
``` 
