# Flow 官网逆向接口文档

## 基础信息

**官网地址：** `https://labs.google/fx/zh/tools/flow`

**Base URL:** `http://<你的IP>:<你的端口>/flow`

**认证方式:** `Bearer Token`

**Token 提取：** [点击查看](/others/extract-token.md#flow)

## 模型列表

- `veo_3_1`
- `omni_1_1_flash`
- `omni_1_2_flash`
- `nano_banana_pro`
- `nano_banana_2_lite`
- `nano_banana_2_1`

## 模型参数

[什么是模型参数？](/others/high-level-play.md#模型参数)

| 参数取值                                              | 说明                                                               | 适用范围                                                           |
| ----------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `portrait`、`landscape`                               | 生成图片或视频的方向；图片分别对应 `9:16`、`16:9`                  | 上述全部模型                                                       |
| `square`                                              | 生成 `1:1` 比例的图片                                              | `nano_banana_pro`、<br>`nano_banana_2_lite`、<br>`nano_banana_2_1` |
| `16/9`、`4/3`、`3/2`、`5/4`、<br>`21/9`、`4/1`、`8/1` | 生成对应比例的横向图片                                             | `nano_banana_pro`、<br>`nano_banana_2_lite`、<br>`nano_banana_2_1` |
| `9/16`、`3/4`、`2/3`、`4/5`、<br>`1/4`、`1/8`         | 生成对应比例的纵向图片                                             | `nano_banana_pro`、<br>`nano_banana_2_lite`、<br>`nano_banana_2_1` |
| `fast` / `relaxed` / `lite`                           | 生成模式                                                           | `veo_3_1`                                                          |
| `fl`                                                  | 帧转视频模式（Frame-to-Video）                                     | `veo_3_1`<br>`omni_1_1_flash`                                      |
| `1K` / `2K` / `4K`                                    | 指定图片分辨率                                                     | `nano_banana_pro`、<br>`nano_banana_2_lite`、<br>`nano_banana_2_1` |
| `gif` / `hd` / `4K`                                   | 指定视频分辨率，`hd` 为 1080P，仅支持横屏生成，`gif`为 270P 的动图 | `veo_3_1`、<br>`omni_1_1_flash`                                    |
| `4s` / `6s` / `10s`                                   | 指定视频时长                                                       | `omni_1_1_flash`                                                   |
| `extend`                                              | 续写延长视频到 `15秒`，仅在 `remix` 操作中使用                     | `veo_3_1`                                                          |

## 接口支持概览

| 端点接口                                                               | 支持情况 | 函数调用 |                           备注                           |
| :--------------------------------------------------------------------- | :------: | :------: | :------------------------------------------------------: |
| [`V1ChatCompletions`](/others/api-reference.md#v1chatcompletions) 接口 |    ✅    |    ❌    |                            -                             |
| [`V1Messages`](/others/api-reference.md#v1messages) 接口               |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Responses`](/others/api-reference.md#v1responses) 接口             |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1BetaModels`](/others/api-reference.md#v1betamodels) 接口           |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Images`](/others/api-reference.md#v1images) 接口                   |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Videos`](/others/api-reference.md#v1videos) 接口                   |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
