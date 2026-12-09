<!-- modelscope-docs: PrivateLink（PVL）内网接入 | models/advanced-usage/pvl-accelerator/pvl-accelerator_CN.md -->

# PrivateLink（PVL）内网接入

## 背景

在阿里云 VPC 环境中访问魔搭时，通过阿里云私网连接（PrivateLink，简称 PVL）可以将对 `modelscope.cn` 的访问切换至内网链路，覆盖 API 请求（如查询文件列表、获取下载地址）、Git 下载、Git-LFS 文件上传和 SDK 上传。走内网链路不仅能够获得更快的传输速度和更稳定的网络质量，还可节省公网带宽费用。

> **与 CEN 跨地域加速及同地域 OSS 内网下载的关系**
>
> - 本方案（PVL 内网接入）让 VPC 内对 `modelscope.cn` 的访问走内网，目前支持杭州、上海、北京、张家口、美国（硅谷）五个地域。
> - [跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md)加速的是 SDK / CLI 下载的模型和数据集文件，不受 PVL 支持地域限制，适用于非核心地域或 IDC。
> - 两者**互相独立**，可以单独使用，也可以组合使用。两种方案的完整对比、选型建议及默认内置的[同地域 OSS 内网下载](./阿里云内网环境加速.md#同地域-oss-内网下载)说明，请参考[阿里云内网环境加速](./阿里云内网环境加速.md)。

## 支持地域与终端节点服务

### 支持地域

| 地域      | SDK下载加速 | Git下载加速 | Git-LFS文件上传加速 | SDK上传加速 | RegionId |
|---------|-------------|-------------|---------------------|-------------|----------|
| 杭州      | ✅ | ✅ | ✅ | ✅ | cn-hangzhou |
| 上海*     | ✅ | ✅ | ✅ | ✅ | cn-shanghai |
| 北京*     | ✅ | ✅ | ✅ | ✅ | cn-beijing |
| 张家口     | ✅ | ✅ | ✅ | ✅ | cn-zhangjiakou |
| 美国（硅谷）* | ✅ | ✅ | ✅ | ✅ | us-west-1 |

**杭州、张家口**支持全量模型的内网加速，标 `*` 的地域为动态的**部分选择性加速**。如果完成报备后，所在地域仍有具体模型无法内网加速，可以发邮件至 `contact@modelscope.cn`，申请将该模型加入内网加速范围，平台会综合评估后酌情支持；也可以配合[跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md)，通过 CEN 从杭州或张家口 OSS 内网下载。

### 终端节点服务名称

各地域 PVL 终端节点服务名称如下：

- **杭州（cn-hangzhou）**
  - `com.aliyuncs.privatelink.cn-hangzhou.epsrv-bp1c4c0gx3jtgc7e5nv5`
  - `com.aliyuncs.privatelink.cn-hangzhou.epsrv-bp14tp9tn8lt8th518r5`
- **上海（cn-shanghai）**
  - `com.aliyuncs.privatelink.cn-shanghai.epsrv-uf6gs6s6yziowwc0f3by`
  - `com.aliyuncs.privatelink.cn-shanghai.epsrv-uf62pdcorqdt43e04kio`
- **北京（cn-beijing）**
  - `com.aliyuncs.privatelink.cn-beijing.epsrv-2zelsxxkdnorzwr227vh`
  - `com.aliyuncs.privatelink.cn-beijing.epsrv-2zeeckb5ctw1vhrw7xp8`
- **张家口（cn-zhangjiakou）**
  - `com.aliyuncs.privatelink.cn-zhangjiakou.epsrv-8vb3mcyuxd4th912159k`
  - `com.aliyuncs.privatelink.cn-zhangjiakou.epsrv-8vbkgy1ygoiri8e879ss`
- **美国（硅谷）（us-west-1）**
  - `com.aliyuncs.privatelink.us-west-1.epsrv-rj9bfqwe4r3sfmepvwi7`

## 接入步骤

以下为阿里云 PrivateLink 的大致接入流程，详细产品操作说明请查看阿里云官方文档：[私网连接 PrivateLink](https://help.aliyun.com/product/120462.html?spm=a2c4g.43185.0.i2)。

按照下文步骤创建终端节点即可，平台会**自动通过连接创建申请**；创建完成后，请务必完成[发送报备邮件](#5-发送报备邮件)。

### 1. 选择对应地域

![image](./_resources/80aead50-6974-4569-93e2-63e3c9a51669.png)

### 2. 创建终端节点

填写所在地域对应的[终端节点服务名称](#终端节点服务名称)并创建终端节点，平台会自动通过连接创建申请。

![image](./_resources/20250225222916.jpg)

### 3. 获取 VPC 内网地址

![image](./_resources/04cad7a2-a0a0-47fc-a652-c84d6ba72f8d.png)

### 4. 配置本地 DNS 解析

获取 VPC 内网地址后，将 `modelscope.cn` 和 `www.modelscope.cn` 域名**指向该地址**。

**方法一：修改本地 hosts 文件**（适用于单机场景）

```bash
echo '{这里换成你在上一步获取的内网地址} modelscope.cn' >> /etc/hosts
echo '{这里换成你在上一步获取的内网地址} www.modelscope.cn' >> /etc/hosts
```

**方法二：使用阿里云内网 DNS 解析**

使用阿里云 DNS 相关产品，如[内网DNS解析 (PrivateZone)](https://help.aliyun.com/document_detail/2592934.html)，修改整个 VPC 内的域名解析。

### 5. 发送报备邮件

完成终端节点创建后，请务必发送报备邮件至 <contact@modelscope.cn>。未报备的连接在平台遇到预期外流量时**可能被管控**。

报备邮件请附带以下信息：

- 魔搭账号ID
- 阿里云主账号UID
- 联系方式
- 申请主体：
  - 个人
  - 公司（请填写真实公司名称）
- 终端节点的地域和交换机可用区
- 预估下载及上传并发
- 申请原因

### 6. 开始上传或下载

完成上述步骤后，无需改变 ModelScope SDK、CLI 或 Git 的使用方式，在配置好的机器或 VPC 内即可享受内网加速。

## 费用说明

> [!NOTE]
> 通过 PrivateLink 加速时，您需要向阿里云 PrivateLink 支付经过服务节点的流量费用（费用由阿里云收取，与 ModelScope 平台无关）。具体收费方式请参见阿里云[产品计费文档](https://help.aliyun.com/document_detail/198081.html)。

## 常见问题

**Q：创建终端节点后需要等待人工审批吗？为什么还需要发报备邮件？**

不需要等待人工审批，平台会**自动通过连接创建申请**。但在完成创建后，仍需发送报备邮件至 `contact@modelscope.cn`，未报备的连接在平台遇到预期外流量时可能被管控。

**Q：在上海、北京或美国（硅谷）接入 PVL 后，为什么部分模型下载没有走内网？**

目前仅**杭州、张家口**支持全量模型的内网加速，上海、北京、美国（硅谷）为动态的部分选择性加速。如果完成报备后仍有特定模型无法内网加速，可以发邮件至 `contact@modelscope.cn` 申请加入加速范围，或配合[跨地域内网加速下载（CEN）](./跨地域内网加速下载（CEN）.md)从杭州或张家口 OSS 内网下载。

**Q：PVL 可以和 CEN 跨地域加速一起使用吗？**

可以。PVL 让 VPC 内对 `modelscope.cn` 的 API 请求、Git 下载和文件上传走内网，CEN 让 SDK / CLI 下载的模型和数据集文件走核心地域 OSS 内网，两者相互独立、互不冲突，可以组合使用。完整对比请参考[阿里云内网环境加速](./阿里云内网环境加速.md)。

**Q：接入 PVL 后需要修改现有代码或配置 SDK 环境变量吗？**

不需要。完成终端节点创建和域名解析配置后，按原有方式使用 ModelScope 即可。如果您的运行环境无法自动识别云上地域、需要手动启用同地域 OSS 内网下载，请参考[同地域 OSS 内网下载](./阿里云内网环境加速.md#同地域-oss-内网下载)。
