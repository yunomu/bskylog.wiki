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
  CrawlerTable[("ClowlerTable
(DynamoDB)")]
end

PublishBucket --> Distribution --> Internet
Crawler --GET--> BskyAPI
Crawler --"PUT(log)"--> PublishBucket
Crawler --"GET/UPDATE"--> CrawlerTable
Crawler --"GET(did)"--> UserTable

Actor((Actor))
Actor --"Invoke(handle)"--> Crawler
```

## Table: User

### Schema

|AttrName|Type|Key|
|--|--|--|
|Did|S|Hash|
|Handle|S| |
|PW|S| |
|TZ|N| |

### Attributes

* **Did**: did
* **Handle**: handle
* **PW**: password
* **TZ**: Time zone (min)

### Index: HandleIndex

|AttrName|Key|
|--|--|
|Handle|Hash|

## Table: Crawler

### Schema

|AttrName|Type|Key|
|--|--|--|
|Did|S|Hash|
|Latest|S| |
|TS|S| |