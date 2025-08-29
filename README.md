# 91160-ocr-server

## Run

python version >= 3.9

1. 安装依赖

```shell
pip install -r requirements.txt
```

2. 启动程序

```shell
uvicorn main:app --reload
```

3. Swagger UI

```
http://127.0.0.1:8000/docs
```

## Docker

1. 拉取镜像

```shell
docker pull ghcr.io/pengpan/91160-ocr-server:latest
```

2. 启动容器

```shell
docker run --name 91160-ocr-server \
-p 8000:8000 \
-e TZ=Asia/Shanghai \
--restart=always \
-d ghcr.io/pengpan/91160-ocr-server:latest
```

## API

1. 请求

```shell
curl -X 'POST' \
  'http://127.0.0.1:8000/ocr' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'image=iVBORw0KGgoAAAANSUhEUgAAAFoAAAAeCAYAAACsYQl4AAADq0lEQVR42u2Y30d7cRjHJ0mSZNLFrpIuki5mkiS76CqTTLpIkszUTBdJ0kUySdLFLvoDutjFJJNdTbKLSbpKksxMkkwmSZIk8Xy9H9%2FP7Ltv5%2Bycs9M6p87Dh9V5Ps85n9fn8%2Fz4PDaypCpisxBYoC3Qlligfw7oj48P2tnZIY%2FHQw6Hg%2Brq6qilpYWGhoYoFospf7HNxkO3hfy1Vzpqa2vJbrdTT08PbW5u0uvrq2rbh4eHND09TR0dHdTY2MgDv30%2BHx0dHekPOpPJUFdXl%2BSiMLxeL729vRkGdOno7%2B9X9H2Qx8dHPkDlbI6NjdHLy4s%2BoK%2BurvhkwDBOx97eHuXzef5obMDq6irV19fz8%2FHx8W8D%2FZkHPjw80P7%2BfuH7t7a2ytp7fn6m7u5u1ofHrq%2Bv08XFBQOFV%2BB3KBSi5uZm1nG5XLLeonilvb29bHBiYoI%2F%2FjNJJBJUU1PDenA3I4Aulmg0yjpOp7OsvcnJycKhwoGSkpubG%2Brs7GRdhJeKQAMgDLW1tZWNcX6%2Fn3WHh4cNB%2Frp6Yl1GhoaZPUuLy%2F5wMAD7u7uFHk74jbmYK5m0NgppS53enrKiWJpaclwoAENOk1NTbJ6CwsLrLeysqL4%2FfPz8zwHczWDFq5xfn5eVTB629ve3madgYEBWT3EW%2BidnJwofj%2BqDxGrNYMWAR8JwmygEepKk3UkEpG1JZImqg6lgoQrEqdm0KhFYUQqCRoJdLmBHPIV631%2Ff%2Bc5uFdoBi12GMnEbKCxcFysRkZGuMRTs141J%2Fr%2B%2Fp7ntLa2agctYtbZ2ZmpY7RS0RKjU6lUoRzUDDoYDLKRcDhcVhcJs729XTL7mgH04uIi21peXlZddUhVWzY1u4XqA7FITubm5lgXrmpW0Ol0mmtiFAG3t7f%2FPZ%2BZmeHDl81m%2Be%2Fr62tOtJiDG2NFN8O%2Bvj5eSCAQkNQ5ODgoJJJkMmla0MUXL9wic7ncP89QHuIZ4KKaEeXv1NRU5VdwxGfcqGDQ7XbzbRHJAnd%2F7CLczQi9jtisl0elgrIQ8RY2kRzX1tZ4nfg%2F%2BjsbGxuFdoPYELnGkqqV4sSKjCw1RkdHq9q9E2D1AlwsAIfOnJKyEfXz7u6uPqBFYY7dRZMJxhEqUNKgtxGPx6vi6p%2BB1dtDSm996D2jtQCvxhUe7WLE6uPjY%2B7sCW8eHBzUB%2FR3yVedWr0EjSXEdalKxWYGsEaFqyqHWKf2l4D%2ByXC%2FFfRPCwmGAv0bwVYV9G%2BHa8ryzuzyB6byb%2FlCgWdcAAAAAElFTkSuQmCC'
```

2. 响应

```json
{
  "code": 200,
  "msg": "ok",
  "data": "cipq"
}
```
