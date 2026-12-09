<!-- modelscope-docs: 阿里云内网环境加速 | models/advanced-usage/cloud-accelerator/cloud-accelerator_CN.md -->

# 阿里云内网环境加速

## 背景

在阿里云环境中使用魔搭时，通过内网下载和上传模型及数据集，可以获得更快的传输速度和更稳定的网络链路，同时节省公网带宽费用。

在云上使用 ModelScope SDK 或 CLI 下载时，SDK 默认会自动识别所在地域并尝试走[同地域 OSS 内网下载](#同地域-oss-内网下载)，无需额外配置。在此基础上，针对跨地域下载与更完整的内网访问需求，魔搭提供两种独立的内网加速方案：

- **[跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md)**：通过阿里云云企业网 CEN 打通您所在地域与杭州、张家口等核心地域的内网链路，使 SDK / CLI 下载模型和数据集文件时从核心地域的 OSS 内网读取。适用于本地域没有全量存储的阿里云地域，也适用于 IDC。
- **[PrivateLink（PVL）内网接入](./PrivateLink（PVL）内网接入.md)**：通过阿里云私网连接 PrivateLink，让 VPC 内对 `modelscope.cn` 的访问走内网，覆盖 API 请求、Git 下载、Git-LFS 文件上传和 SDK 上传。

## 方案对比

| 对比项 | 跨地域内网加速下载（CEN） | PrivateLink（PVL）内网接入 |
|------|------|------|
| 加速内容 | SDK / CLI 下载的模型和数据集文件 | 访问 `modelscope.cn` 的请求：API、Git 下载、Git-LFS 文件上传、SDK 上传 |
| 适用地域 | 可通过 CEN 连接到杭州或张家口的阿里云地域，以及接入 CEN 的 IDC | 杭州、上海、北京、张家口、美国（硅谷） |
| 网络配置 | 创建 CEN 实例和转发路由器，购买跨地域带宽包，配置路由 | 创建终端节点，配置 DNS 解析 |
| SDK / 版本配置 | 需 `modelscope_hub >= 0.4.6`（ModelScope 1.x 不支持），并设置环境变量 `MODELSCOPE_DOWNLOAD_INTER_CLOUD_REGIONS` | 无需配置 |
| 报备要求 | 无需报备 | 创建终端节点后需发邮件至 `contact@modelscope.cn` 报备 |
| 主要费用（阿里云收取） | CEN 跨地域带宽包、转发路由器（TR）流量处理费 | PrivateLink 流量费 |
| 详细接入文档 | [跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md) | [PrivateLink（PVL）内网接入](./PrivateLink（PVL）内网接入.md) |

两种方案相互独立，可以单独使用，也可以组合使用。

## 如何选择

- **实例位于杭州或张家口**：本地域 OSS 存有全量模型和数据集，SDK / CLI 下载默认走[同地域 OSS 内网下载](#同地域-oss-内网下载)。如需加速 API 请求、Git 下载或模型上传，可接入 [PrivateLink（PVL）内网接入](./PrivateLink（PVL）内网接入.md)。
- **实例位于深圳、成都、新加坡等其他阿里云地域或 IDC**：这些地域没有全量模型存储且暂不支持 PVL，使用 [跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md) 连接到杭州或张家口，加速模型和数据集下载。
- **实例位于上海、北京或美国（硅谷）**：这些地域只对部分高频模型提供本地域 OSS 内网下载，如需全量模型和数据集下载都走内网，使用 [跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md) 连接到杭州或张家口；如需加速 API 请求、Git 下载或模型上传，可再配合 [PrivateLink（PVL）内网接入](./PrivateLink（PVL）内网接入.md)。

## 加速方案介绍

### 方案一：跨地域内网加速下载（CEN）

如果您的实例所在地域没有全量模型存储（如深圳、成都、新加坡，或上海、北京等部分加速地域），或者训练集群部署在 IDC，可以通过阿里云云企业网 CEN 将模型和数据集下载流量路由至杭州或张家口的 OSS 内网。

- **适用地域**：可通过 CEN 连接到杭州（`cn-hangzhou`）或张家口（`cn-zhangjiakou`）的阿里云地域及 IDC。
- **接入概览**：通过 CEN 打通至杭州或张家口 OSS 内网并验证连通性 -> 升级 `modelscope_hub >= 0.4.6` -> 配置环境变量 `MODELSCOPE_DOWNLOAD_INTER_CLOUD_REGIONS` 后按原有方式下载。

完整的工作原理、网络配置指引、下载状态标识、费用说明与常见问题，请参考 **[跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md)**。

### 方案二：PrivateLink（PVL）内网接入

通过阿里云私网连接 PrivateLink，将 VPC 内对 `modelscope.cn` 和 `www.modelscope.cn` 的域名访问路由至内网终端节点，使 API 请求、Git 下载、Git-LFS 文件上传和 SDK 上传全程走内网，无需修改 ModelScope 的使用方式。

- **适用地域**：杭州、张家口（全量模型加速）；上海、北京、美国（硅谷）（动态部分选择性加速）。
- **接入概览**：选择地域并创建终端节点 -> 获取 VPC 内网地址并配置 DNS 解析（hosts 或 PrivateZone） -> 发送报备邮件至 `contact@modelscope.cn`。

各地域终端节点服务名称、操作截图、报备说明与常见问题，请参考 **[PrivateLink（PVL）内网接入](./PrivateLink（PVL）内网接入.md)**。

## 同地域 OSS 内网下载

在阿里云 ECS 等云上环境中使用 ModelScope SDK 或 CLI 下载时，SDK 会自动识别实例所在地域。如果本地域的 OSS 存有要下载的文件，SDK 直接通过 OSS 内网下载，无需任何配置：

- **杭州、张家口**：存有全量模型和数据集。
- **其他地域**：只存有部分高频使用的模型和数据集，范围会动态调整。未命中的文件回退到公网 CDN 下载。如需改为内网下载，请使用 [跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md)。

如果运行环境无法自动获取地域信息，可以通过环境变量手动指定 RegionId：

```bash
# modelscope_hub
export MODELSCOPE_DOWNLOAD_INTRA_CLOUD_REGION=cn-hangzhou

# ModelScope 1.x
export INTRA_CLOUD_ACCELERATION_REGION=cn-hangzhou
```

> [!NOTE]
> `modelscope_hub` 同样兼容旧的变量名 `INTRA_CLOUD_ACCELERATION_REGION`。
