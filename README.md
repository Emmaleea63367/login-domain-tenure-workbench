# 机构登录域名的交还与旧会话处置

机构用临时域名把成员导向各自的工作区。DNS 记录为不同解析点对挑战文本的观察。身份方流保存独立的已验证回调。 数据只在本地演练使用。

## 运行

使用 Python 3.11 标准库、SQLite 3.40。没有需要下载的 Python 包。资料服务默认监听回环地址。它提供来源观测和独立收件箱。

```sh
python3 peer.py --port 8765 --store intake.sqlite3
```

另开终端查询可用流，或运行本地资料服务测试。

```sh
curl --fail --silent http://127.0.0.1:8765/health
python3 -m unittest -v
```

## 容器运行

以下命令从当前目录构建镜像并启动资料服务。镜像固定为 Python 3.11.14，首次构建会取得公开基础镜像。端口仅映射到宿主机的回环地址，收件记录保存在命名卷。

```sh
docker build -t login-domain-tenure-workbench . && \
  docker run --rm -p 127.0.0.1:8765:8765 -v login-domain-tenure-workbench-data:/data login-domain-tenure-workbench
```

服务启动后仍可从宿主机查询上述 `/health` 地址。构建镜像后可以独立运行资料和接口测试。

```sh
docker run --rm --network none login-domain-tenure-workbench python3 -m unittest -v
```

## 来源协议

`GET /feeds/<source>` 返回来源对应的 `records` 与最后返回的 `cursor`。`after` 是互不通用的单来源游标，返回比它新的记录。`through` 是本次可观察到的最晚时刻，包含边界，仅由读取方指定。时间是样本共同参考点起算的秒数，`at` 是对方记录的发生时刻，`seen` 是报文到达的时刻。记录按 `seen` 递送，`record` 是来源给出的原始字段。

| 来源 | 记录 |
| --- | --- |
| `applications` | `space` |
| `dns` | `text` |
| `edge` | `route` |
| `federation` | `departure`、`return` |
| `tenancy` | `claim`、`institution`、`release` |

域名使用小写 ASCII。申请字段 `claim` 及其 DNS `challenge` 对应一轮控制权证明。`sampled`、`valid_until` 为本地共同时间。域名路径进入机构页面，平台固定路径以明确的租户号进入。身份方声明的 `issuer` 和 `subject` 在该签发方命名空间内识别账号。回调记录的 `request` 是原启动认证的关联值，已核实的应用来源和回调目的分别由 `audience` 和 `recipient` 表示。入口的 `edge` 各自有 `domain` 及 `route_generation`，`received` 表示仅接单，`inactive` 和 `active` 是实际路由状态。

## 本地收件箱

`POST /inbox/<peer>/<request>` 保存 JSON 对象，返回 202 表示已记下。同一收件方重复提交相同编号和内容时返回同样的回执。同一编号换内容返回 409。`GET /inbox/<peer>/<request>` 可查询收件内容，未登记返回 404。收件箱回执与各来源流提供的业务状态各自独立。

- `federation`。认证发起报文带登录请求标识、租户和入口。
- `edge`。路由报文携带域名、入口、路由代次与该轮认领编号。
