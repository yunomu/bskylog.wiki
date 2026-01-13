## Structure

```mermaid
graph LR

Internet((Internet))

subgraph bsky
  BskyAPI[API]
end

subgraph bskylog
  Crawler["Crawler
(Lambda)"]
  PublishBucket[("PublishBucket
(S3)")]
  Distribution["Distribution
(CloudFront)"]
  UserTable[("UserTable
(DynamoDB)")]
end

PublishBucket --> Distribution --> Internet
Crawler --GET--> BskyAPI
Crawler --"PUT(log)"--> PublishBucket
```

## Table: User

### Schema

|AttrName|Type|Key|
|--|--|--|
|Did|S|Hash|
|Handle|S| |
|PW|S| |