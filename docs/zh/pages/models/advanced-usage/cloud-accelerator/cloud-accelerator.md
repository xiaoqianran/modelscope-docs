<!-- modelscope-docs: 阿里云内网环境加速 | models/advanced-usage/cloud-accelerator/cloud-accelerator_CN.md -->

# 阿里云内网加速接入文档

## 背景

在阿里云环境中使用魔搭时，通过内网下载和上传模型，可以获得更快的传输速度和更稳定的网络链路，同时节省公网带宽费用。魔搭目前提供两种内网加速方案：

- **PrivateLink（PVL）内网接入**：通过阿里云私网连接 PrivateLink，让 VPC 内对 modelscope.cn 的访问走内网，包括 API 请求、Git 下载、Git-LFS 文件上传和 SDK 上传。
- **跨地域内网加速下载（CEN）**：通过阿里云云企业网 CEN 打通您所在地域与杭州、张家口等核心地域的内网链路，SDK 下载模型和数据集文件时从核心地域的 OSS 内网读取。适用于本地域没有全量存储的阿里云地域，也适用于 IDC。

此外，在云上使用 ModelScope SDK 或 CLI 下载时，SDK 默认会尝试从本地域 OSS 内网下载，无需额外配置，详见[同地域 OSS 内网下载](#同地域-oss-内网下载)。

## 方案对比

| 对比项 | PVL 内网接入 | CEN 跨地域内网加速下载 |
|------|------|------|
| 加速内容 | 访问 modelscope.cn 的请求：API、Git 下载、Git-LFS 文件上传、SDK 上传 | SDK / CLI 下载的模型和数据集文件 |
| 适用地域 | 杭州、上海、北京、张家口、美国（硅谷） | 可通过 CEN 连接到杭州或张家口的阿里云地域，以及接入 CEN 的 IDC |
| 网络配置 | 创建终端节点，配置 DNS 解析 | 创建 CEN 实例和转发路由器，购买跨地域带宽包，配置路由 |
| SDK 配置 | 无需配置 | 设置环境变量 `MODELSCOPE_DOWNLOAD_INTER_CLOUD_REGIONS` |
| 主要费用（阿里云收取） | PrivateLink 流量费 | CEN 跨地域带宽包、转发路由器流量处理费 |

两种方案相互独立，可以单独使用，也可以同时使用。

## 如何选择

- **实例位于杭州或张家口**：本地域 OSS 存有全量模型和数据集，SDK 下载默认走内网。如需加速 Git 下载或上传，接入 PVL。
- **实例位于上海、北京或美国（硅谷）**：接入 PVL 加速 API、Git 和上传。这些地域只对部分模型提供本地域 OSS 内网下载，如需所有模型都走内网下载，可再配置 CEN 连接到杭州或张家口。
- **实例位于其他地域（如深圳、成都、新加坡）或 IDC**：这些地域暂不支持 PVL，使用 CEN 加速模型和数据集下载。

## 同地域 OSS 内网下载

在阿里云 ECS 等云上环境中使用 ModelScope SDK 或 CLI 下载时，SDK 会自动识别实例所在地域。如果本地域的 OSS 存有要下载的文件，SDK 直接通过 OSS 内网下载，无需任何配置：

- **杭州、张家口**：存有全量模型和数据集。
- **其他地域**：只存有部分高频使用的模型和数据集，范围会动态调整。未命中的文件回退到公网 CDN 下载。如需改为内网下载，请使用 [CEN 跨地域内网加速下载](#方案二跨地域内网加速下载cen)。

如果运行环境无法自动获取地域信息，可以通过环境变量手动指定 RegionId：

```bash
# modelscope_hub
export MODELSCOPE_DOWNLOAD_INTRA_CLOUD_REGION=cn-hangzhou

# ModelScope 1.x
export INTRA_CLOUD_ACCELERATION_REGION=cn-hangzhou
```

> [!NOTE]
> modelscope_hub 同样兼容旧的变量名 `INTRA_CLOUD_ACCELERATION_REGION`。

## 方案一：PrivateLink（PVL）内网接入

### 支持地域

| 地域      |  SDK下载加速  |  Git下载加速  |  Git-LFS文件上传加速  | SDK上传加速  | RegionId |
|---------| --- | --- | --- | --- | --- |
| 杭州      |  ✅  |  ✅  |  ✅  |  ✅  | cn-hangzhou |
| 上海*     |  ✅  |  ✅  |  ✅  |  ✅  | cn-shanghai |
| 北京*     |  ✅  |  ✅  |  ✅  |  ✅  | cn-beijing |
| 张家口     |  ✅  |  ✅  |  ✅  |  ✅  | cn-zhangjiakou |
| 美国（硅谷）* |  ✅  |  ✅  |  ✅  |  ✅  | us-west-1 |

**杭州、张家口**支持全量模型的内网加速，标 * 的地域为动态的**部分选择性加速**。如果完成报备后，所在地域仍有具体模型无法内网加速，可以发邮件至 contact@modelscope.cn，申请将该模型加入内网加速范围，平台会综合评估后酌情支持。也可以配合[方案二](#方案二跨地域内网加速下载cen)，通过 CEN 从杭州或张家口内网下载。

各地域 PVL 终端节点服务名称：

- 杭州
  - com.aliyuncs.privatelink.cn-hangzhou.epsrv-bp1c4c0gx3jtgc7e5nv5
  - com.aliyuncs.privatelink.cn-hangzhou.epsrv-bp14tp9tn8lt8th518r5
- 上海
  - com.aliyuncs.privatelink.cn-shanghai.epsrv-uf6gs6s6yziowwc0f3by
  - com.aliyuncs.privatelink.cn-shanghai.epsrv-uf62pdcorqdt43e04kio
- 北京
  - com.aliyuncs.privatelink.cn-beijing.epsrv-2zelsxxkdnorzwr227vh
  - com.aliyuncs.privatelink.cn-beijing.epsrv-2zeeckb5ctw1vhrw7xp8
- 张家口
  - com.aliyuncs.privatelink.cn-zhangjiakou.epsrv-8vb3mcyuxd4th912159k
  - com.aliyuncs.privatelink.cn-zhangjiakou.epsrv-8vbkgy1ygoiri8e879ss
- 美国（硅谷）
  - com.aliyuncs.privatelink.us-west-1.epsrv-rj9bfqwe4r3sfmepvwi7

### 接入申请与报备

按照下文[网络打通](#网络打通)的步骤创建终端节点即可，平台会**自动通过连接创建申请**。

完成创建后，请务必发送报备邮件至 <contact@modelscope.cn>。未报备的连接在平台遇到预期外流量时**可能被管控**。报备邮件请附带以下信息：

*   魔搭账号ID
*   阿里云主账号UID
*   联系方式
*   申请主体：
    *   个人
    *   公司（请填写真实公司名称）
*   终端节点的地域和交换机可用区
*   预估下载及上传并发
*   申请原因

### 网络打通

以下为阿里云 PrivateLink 的大致使用方式，详细说明请查看官方文档：[私网连接 PrivateLink](https://help.aliyun.com/product/120462.html?spm=a2c4g.43185.0.i2)。

> [!NOTE]
> 通过 PrivateLink 加速时，您需要向 PrivateLink 支付经过服务节点的流量费用，收费方式参见[产品计费文档](https://help.aliyun.com/document_detail/198081.html)。

#### 1. 选择对应地域

![image](./_resources/80aead50-6974-4569-93e2-63e3c9a51669.png)

#### 2. 创建终端节点

![image](./_resources/20250225222916.jpg)

#### 3. 获取 VPC 内网地址

![image](./_resources/04cad7a2-a0a0-47fc-a652-c84d6ba72f8d.png)

#### 4. 配置本地 DNS 解析

获取 VPC 内网地址后，将 modelscope.cn 和 www.modelscope.cn 域名**指向该地址**。

方法一：修改本地 hosts 文件，适用于单机场景。

    echo '{这里换成你在上一步获取的内网地址} modelscope.cn' >> /etc/hosts
    echo '{这里换成你在上一步获取的内网地址} www.modelscope.cn' >> /etc/hosts

方法二：使用阿里云 DNS 相关产品，如[内网DNS解析 (PrivateZone)](https://help.aliyun.com/document_detail/2592934.html)，修改整个 VPC 内的域名解析。

#### 5. 上传或下载

完成上述步骤后，无需改变 ModelScope 的使用方式，在配置好的机器或 VPC 内即可享受内网加速。

## 方案二：跨地域内网加速下载（CEN）

如果您的实例所在地域没有全量模型存储（如深圳、成都、新加坡，或上海、北京等部分加速地域），或者训练集群部署在 IDC，可以通过 CEN 将模型和数据集下载流量转到杭州或张家口的 OSS 内网。

接入步骤概要：

1. 通过阿里云云企业网 CEN 打通您所在地域（或 IDC）与杭州或张家口之间的内网链路，参考[通过企业版转发路由器实现 ECS 私网访问跨地域的 OSS 服务](https://help.aliyun.com/zh/cen/use-cases/use-enterprise-edition-transit-routers-to-enable-ecs-instances-to-access-oss-across-regions-over-vpc-connections)。
2. 验证内网连通性，例如 `curl -I http://www.oss-cn-hangzhou-internal.aliyuncs.com` 返回 `200` 或 `403` 等非超时响应。
3. 将 modelscope_hub 升级到 0.4.6 及以上版本（ModelScope 1.x 不支持该功能）。
4. 设置环境变量后，按原有方式下载即可：

```bash
export MODELSCOPE_DOWNLOAD_INTER_CLOUD_REGIONS="cn-hangzhou"
modelscope download --dataset="agibot_world/AgiBotWorld2026" --local_dir /mnt/ossbucket/AgiBotWorld2026
```

完整的工作原理、配置说明、费用和常见问题，请参考[跨地域内网加速下载（CEN）](../跨地域内网加速下载（CEN）.md)。
