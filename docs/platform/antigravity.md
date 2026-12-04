# Antigravity 客户端逆向接口文档

## 基础信息

**官网地址：** `https://antigravity.google`

**Base URL:** `http://<你的IP>:<你的端口>/antigravity`

**认证方式:** `Bearer Token`、`X-Goog-Api-Key请求头`、`URL参数key`

**Token 提取：** [点击查看](/others/extract-token.md#antigravity)

## 模型列表

- `gemini-2.5-flash`
- `gemini-3-flash`
- `gemini-2.5-pro`
- `gemini-3.1-flash-image`
- `claude-sonnet-4-6`
- `claude-opus-4-6`
- `claude-sonnet-5-5`
- `claude-opus-5-5`
- `gemini-3.5-flash`
- `gemini-3.8-flash`
- `gemini-4-argon`
- `gemini-4-carbon`
- `gemini-4-hydrogen`
- `gemini-4-neon`

## 模型参数

[什么是模型参数？](/others/high-level-play.md#模型参数)

| 参数取值                  | 说明           | 适用范围                                                                                                 |
| ------------------------- | -------------- | -------------------------------------------------------------------------------------------------------- |
| `1K` / `2K` / `4K`        | 指定图片分辨率 | `gemini-3.1-flash-image`                                                                                 |
| `thinking`                | 开启思考模式   | `gemini-2.5-flash`、`gemini-2.5-pro`、<br>`claude-sonnet-4-6`、`claude-opus-4-6`                         |
| `low` / `medium` / `high` | 开启思考模式   | `gemini-3.1-pro`、`gemini-3.5-flash`、<br>`gemini-3.6-flash`、`gemini-3.7-flash`、<br>`gemini-3.8-flash` |

## 接口支持概览

| 端点接口                                                               | 支持情况 | 函数调用 |                           备注                           |
| :--------------------------------------------------------------------- | :------: | :------: | :------------------------------------------------------: |
| [`V1ChatCompletions`](/others/api-reference.md#v1chatcompletions) 接口 |    ✅    |    ✅    |                            -                             |
| [`V1Messages`](/others/api-reference.md#v1messages) 接口               |    ✅    |    ✅    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Responses`](/others/api-reference.md#v1responses) 接口             |    ✅    |    ✅    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1BetaModels`](/others/api-reference.md#v1betamodels) 接口           |    ✅    |    ✅    |                            -                             |
| [`V1Images`](/others/api-reference.md#v1images) 接口                   |    ✅    |    ❌    | [额外收费](/others/platform-pricing.md#附加功能收费标准) |
| [`V1Videos`](/others/api-reference.md#v1videos) 接口                   |    ❌    |    ❌    |                            -                             |
