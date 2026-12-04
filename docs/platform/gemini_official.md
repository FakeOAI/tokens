# Gemini 官网逆向接口文档

## 基础信息

**官网地址：** `https://gemini.google.com`

**Base URL:** `http://<你的IP>:<你的端口>/gemini_official`

**认证方式:** `Bearer Token`

**Token 提取：** [点击查看](/others/extract-token.md#gemini-官网)

### 模型列表

- `gemini-flash-lite`
- `gemini-flash`
- `gemini-pro`
- `gemini-argon`
- `gemini-carbon`
- `gemini-hydrogen`
- `gemini-neon`

## 模型参数

[什么是模型参数？](/others/high-level-play.md#模型参数)

| 参数取值                  | 说明                            | 适用模型 |
| ------------------------- | ------------------------------- | -------- |
| `imagen`                  | 调用图像生成能力（Nano Banana） | 全系模型 |
| `low` / `medium` / `high` | 思考等级                        | 全系模型 |

## 接口支持概览

| 端点接口                                                               | 支持情况 | 函数调用 |                           备注                           |
| :--------------------------------------------------------------------- | :------: | :------: | :------------------------------------------------------: |
| [`V1ChatCompletions`](/others/api-reference.md#v1chatcompletions) 接口 |    ✅    |    ❌    |                            -                             |
| [`V1Messages`](/others/api-reference.md#v1messages) 接口               |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Responses`](/others/api-reference.md#v1responses) 接口             |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1BetaModels`](/others/api-reference.md#v1betamodels) 接口           |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Images`](/others/api-reference.md#v1images) 接口                   |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Videos`](/others/api-reference.md#v1videos) 接口                   |    ❌    |    ❌    |                            -                             |
