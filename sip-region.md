## region站点和SIP中继服务的IP地址

### 区域信令SIP网关

您必须在防火墙上允许以下指定站点的IP地址范围和端口用于 SIP 信令流量。如果您的号码可能位于不同的边缘站点，这一点非常重要。如果不使用此参数，NXCLOUD 无法保证信令和媒体从哪个边缘站点传出。

另请注意，这些 IP 地址仅用于防火墙配置，并非所有 IP 地址都会在同一时间发送呼叫请求。但是，您的 SIP 基础设施应随时准备好接收来自这些 IP 地址的信令流量。有关更多详细信息，请参阅我们的[wa calling配置文档](https://github.com/nxtele/http-api-document/wiki/wa-calling-enable)。


### SINGAPORE Gateways

#### region指明为 SG

| ip地址         | 端口 | 支持的协议 |
| -------------- | ---- | ---------- |
| 34.87.85.184  | 6030 | UDP        |
| 35.198.204.114 | 6030 | UDP        |

| FQDN                        | 支持的协议 |
| --------------------------- | ---------- |
| cli-ivp-cluster.nxcloud.com | UDP        |


### HONG KONG  Gateways

#### region指明为 HK

| ip地址         | 端口 | 支持的协议 |
| -------------- | ---- | ---------- |
| 34.92.71.185  | 6030 | UDP        |