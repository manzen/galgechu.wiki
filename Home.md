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

`http://example.com/api/boys/answer`

params

```
{
  "boy_id": 1,
  "girl_id": 1,
  "answer": "a",
  "scenario_id": "2"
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
      "scenario_id": "1",
      "message": "どのプランを提案しますか？",
      "bg": "cafe",
      "girl": true,
      "pose": "thinking",
      "choice1": "A. 遊園地",
      "choice2": "B. 水族館",
      "choice3": "C. 映画館"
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