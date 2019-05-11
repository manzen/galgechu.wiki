# APIリファレンス

## Get API

method GET

request

`http://example.com/user/message/girl_id`

response

```
{
  [
    {"message": "text1"},
    {"message": "text2"},
    {"message": "text3"},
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

`http://example.com/user/answer`

params

```
{
  "girl_id": "cxnqwifq8Agd7gdq",
  "answer": "a"
}
```

response

```
{
  [
    {"message": "text1"},
    {"message": "text2"},
    {"message": "text3"},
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