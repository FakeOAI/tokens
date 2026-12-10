# Flow 官网逆向接口文档

## 基础信息

**官网地址：** `https://labs.google/fx/zh/tools/flow`

**Base URL:** `http://<你的IP>:<你的端口>/flow`

**认证方式:** `Bearer Token`

**Token 提取：** [点击查看](/others/extract-token.md#flow)

## 模型列表

- `omni_1_2_flash`
- `nano_banana_2_lite`
- `nano_banana_2_1`
- `nano_banana_3`

## 模型参数

[什么是模型参数？](/others/high-level-play.md#模型参数)

| 参数取值                  | 说明                                                               |
| ------------------------- | ------------------------------------------------------------------ |
| `fl`                      | 帧转视频模式（Frame-to-Video）                                     |
| `low`、`medium`、`high`   | 思考等级                                                           |
| `1K` / `2K` / `4K` / `8K` | 指定图片分辨率                                                     |
| `gif` / `hd` / `4K`       | 指定视频分辨率，`hd` 为 1080P，仅支持横屏生成，`gif`为 270P 的动图 |

## 接口支持概览

| 端点接口                                                               | 支持情况 | 函数调用 |                           备注                           |
| :--------------------------------------------------------------------- | :------: | :------: | :------------------------------------------------------: |
| [`V1ChatCompletions`](/others/api-reference.md#v1chatcompletions) 接口 |    ✅    |    ❌    |                            -                             |
| [`V1Messages`](/others/api-reference.md#v1messages) 接口               |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Responses`](/others/api-reference.md#v1responses) 接口             |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1BetaModels`](/others/api-reference.md#v1betamodels) 接口           |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Images`](/others/api-reference.md#v1images) 接口                   |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Videos`](/others/api-reference.md#v1videos) 接口                   |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
