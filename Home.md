Welcome to the cloud-pub-sub-tutorial wiki!

## learning resource
* [Getting started with Cloud Pub/Sub in Node](https://blog.logrocket.com/getting-started-with-cloud-pub-sub-in-node/)

* [Pub/Sub Made Easy Youtube](https://www.youtube.com/playlist?list=PLIivdWyY5sqKwVLe4BLJ-vlh9r9zCdOse)

<br/>

## Scaling
* if using pull subscription, only one container will receive the same message
![GameFi Backend-Page-15 drawio](https://user-images.githubusercontent.com/5511042/160334156-346908ab-9ba0-4373-bbf7-dda92512d1a0.png)

<br/><br/>

## Pub/Sub Push Subscription Sample
```json
{
    "message": {
        "attributes": {
            "attr1": "value123"
        },
        "data": "eyJoZWxsbyI6IndvcmxkIiwid2hhdGV2ZXIiOiJ3aGF0ZXZlcjEyMyJ9",
        "messageId": "39728291xxxxxxxxx",
        "message_id": "39728291xxxxxxxxx",
        "publishTime": "2022-03-29T08:35:22.171Z",
        "publish_time": "2022-03-29T08:35:22.171Z"
    },
    "subscription": "projects/<project_id>/subscriptions/pub-sub-run-test-sub"
}
```