
# 1、Compile container image
At present, you need to start two containers，hyperledger/cello-api-engine and postgres;

* hyperledger/cello-api-engine：
> In the cello directory，Using the command，`make api-engine`。

* postgres：
> PostgreSQL can be pulled from dockerhub。v11.1。

# 2、start cello
In the cello directory，Using the command，``make start``。
End with `make stop`。

