# Prerequisite
* docker and docker-compose

## GCP
* create service account and select `Pub/Sub Admin`
<br/>![image](https://user-images.githubusercontent.com/5511042/160053875-298c931a-9704-4414-a214-923dfc1fd220.png)
* generate json key, download, move the file to project root directory, and rename to `service-account.json`

* create topic ([here](https://console.cloud.google.com/cloudpubsub/topic/list))
<br/>![截圖 2022-03-25 下午12 21 23](https://user-images.githubusercontent.com/5511042/160053709-a89a9826-caf5-432a-9f44-6c4901700cba.png)

* and create subscriptions ([here](https://console.cloud.google.com/cloudpubsub/subscription))
<br/>![截圖 2022-03-25 下午12 18 49](https://user-images.githubusercontent.com/5511042/160053503-8e47ba04-e368-4805-a04a-23d97e96d6a8.png)
<br/>![截圖 2022-03-25 下午12 20 10](https://user-images.githubusercontent.com/5511042/160053615-50ede81f-44ca-4b46-9763-a4c93a1750a6.png)

<br/><br/>

# How to run

* create `.env` file and edit `GCP_PROJ_ID` in the file
```
cp .env.example .env
```

* run command
```
docker-compose up
```

* on another terminal
```
curl --location --request POST 'http://localhost:8001/api/orders/create' \
--header 'Content-Type: application/json' \
--data-raw '{
    "data": {
        "hello": "world",
        "whatever": "whatever123"
    },
    "attributes": {
        "attr1": "value1"
    }
}'
```

* you should see console logs on the `docker-compose up` terminal
```
delivery        | Delivery service is running at http://localhost:8002
notification    | Notification service is running at http://localhost:8003
orders          | Orders service is running at http://localhost:8001
orders          | Message 3928924232042685 published.
orders          | POST /api/orders/create 200 588.829 ms - 64
delivery        | Received message 3928924232042685:
delivery        | 	Data: {"hello":"world","whatever":"whatever"}
delivery        | 	Attributes: {}
notification    | Received message 3928924232042685:
notification    | 	Data: {"hello":"world","whatever":"whatever"}
notification    | 	Attributes: {}
```