# APIリファレンス

## Get API

method GET

request

`http://example.com/api/girls/girl_id/message/message_id`

response

```
{
  [
    {
      "message": "text1",
      "bg": "cafe",
      "girl": false,
      "pose": "default"
    },
    {
      "message": "text1",
      "bg": "cafe",
      "girl": true,
      "pose": "default"
    },
    {
      "message": "text1",
      "bg": "cafe",
      "girl": true,
      "pose": "default"
    },    
    {
      "message": "text4",
      "choices": [
        "A. sampleA",
        "B. sampleB",
        "C. sampleC",
      ],
    },
  ]
}
```

## Answer API

method POST

request

`http://example.com/api/boys/1/answer`

params

```
{
  "boy_id": 1,
  "girl_id": 1,
  "scenario_id": "2",
  "answer": "a"
}
```

response

```
{
  [
    {
      "message": "text1",
      "bg": "cafe",
      "girl": false,
      "pose": "default"
    },
    {
      "message": "text1",
      "bg": "cafe",
      "girl": true,
      "pose": "default"
    },
    {
      "message": "text1",
      "bg": "cafe",
      "girl": true,
      "pose": "default"
    },  
    {
      "message": "text4",
      "choices": [
        "A. sampleA",
        "B. sampleB",
        "C. sampleC",
      ],
    },
  ]
}
```

ポーズ種類
```
* angry
* ng
* shine
* thinking
* default
```


背景種類
```
* cafe
* aquarium
```