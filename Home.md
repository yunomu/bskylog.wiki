## Structure

```mermaid
graph LR

Internet((Internet))

subgraph bsky
  BskyAPI[API]
end

subgraph bskylog
  Web["Web
(HTML)"]
  Event(("Event
(Schedule)"))
  Trigger["Trigger
(Lambda)"]
  Crawler["Crawler
(Lambda)"]
  Index["Index
(Lambda)"]
  Search["Search
(Lambda FunctionURL)"]
  PublishBucket[("PublishBucket
(S3)")]
  Distribution["Distribution
(CloudFront)"]
  UserTable[("UserTable
(DynamoDB)")]
  CrawlerTable[("ClowlerTable
(DynamoDB)")]
  SearchIndex[("SearchIndex
(SQLite/S3)")]
end

Web --- Distribution
PublishBucket --> Distribution --> Internet
Crawler --GET--> BskyAPI
Crawler --"PUT(log)"--> PublishBucket
Crawler --"GET/UPDATE"--> CrawlerTable
Trigger --"LIST"--> UserTable
Trigger --"INVOKE(handle,password,timezone)"--> Crawler
Event --> Trigger
Crawler --"INVALIDATE"--> Distribution
Crawler --"INVOKE(did,posts)"--> Index
Index --"GET/PUT"--> SearchIndex
SearchIndex --"GET"--> Search
PublishBucket --"GET"--> Search
Search --> Distribution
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
|TS|N| |