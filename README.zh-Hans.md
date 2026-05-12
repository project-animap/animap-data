# animap-data

[English](./README.md) | [简体中文](./README.zh-Hans.md)

Animap 公开的 ACG 作品场景地点数据集，以不定期快照形式发布。

每个快照包含六个按语言拆分的 JSON 文件：
`en`、`ja`、`zh-Hans`、`zh-Hant`、`fr`、`ko`。
六种语言共享同一套 schema；使用者选择所需语言的文件即可直接消费。

> ⚠️ **仅限非商业使用。** 数据集按多来源字段级授权发布；
> 完整快照包含 CC BY-NC-SA 4.0 内容，因此整体仅限
> 非商业使用。详见下文 [授权与数据来源](#授权与数据来源)。

> 🧪 **封闭测试中。** 此阶段的快照在 GitHub 上标记为 **pre-release**，
> `releases/latest/...` 链接不会指向这些版本。请使用下方示例中的
> 具体 tag URL，或到 [Releases 页面][releases] 选择一个版本。
> Schema 与字段名仍可能在不另行通知的情况下变动。

## 快速上手

将 `<TAG>`（格式 `YYYY-MM-DD`）替换为需要的快照版本。
可在 [Releases 页面][releases] 选择对应版本。

```bash
# 下载指定快照（日语）
TAG=YYYY-MM-DD
curl -L -o ja.json.gz \
  https://github.com/project-animap/animap-data/releases/download/$TAG/ja.json.gz
gunzip ja.json.gz

# 校验 sha256（可选）
curl -L -O https://github.com/project-animap/animap-data/releases/download/$TAG/SHA256SUMS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

数据集进入 GA（不再标记为 pre-release）后，`releases/latest/...`
链接也会开始可用。

数据文件是 [Release][releases] 的附件，并不提交到仓库。
若只想了解结构，可以直接查看 [`samples/`](./samples/) 下的精简样例，
无需下载完整快照。

## Schema（v1）

顶层结构：

```jsonc
{
  "meta": {
    /* counts、license、cdn_base_url 等信息 */
  },
  "subjects": [
    /* 作品列表，以 bangumi_id 为标识 */
  ],
  "episodes": [
    /* 话 / 卷列表，复合 id "<bangumi>:<type>:[vol<N>:]<number>" */
  ],
  "locations": [
    {
      "id": "Ab3xZ7Qm", // 8 位稳定字符串 id
      "bangumi_id": 364450, // 对应的 subject 引用
      "name": "下北沢駅",
      "description": "...",
      "geo": { "lat": 35.66, "lng": 139.66 },
      "country": "日本",
      "region": "東京都",
      "city": "世田谷区",
      "timezone": "Asia/Tokyo",
      "scene_references": [
        {
          "episode_id": "364450:ep:1", // 可选，指向 episodes[].id
          "timecode": 145, // 可选，单位为秒
          "image": {
            // 拼接 URL：meta.cdn_base_url + "/" + 值
            "original": "scene_reference/<uuid>/original.jpg",
            "320": "scene_reference/<uuid>/w320.avif",
            "640": "scene_reference/<uuid>/w640.avif",
            "1280": "scene_reference/<uuid>/w1280.avif",
          },
          "source_name": "<nick>@anitabi",
          "source_url": "https://...",
        },
      ],
    },
  ],
}
```

完整 JSON Schema 见 [`schema/v1.schema.json`](./schema/v1.schema.json)。

### 图片 URL

`image` 里的值是相对于 `meta.cdn_base_url` 的存储 key。拼接方式：
`meta.cdn_base_url + "/" + image[size]`。

```
https://cdn.animap.app + / + scene_reference/<uuid>/w640.avif
```

`original` 字段是原始上传文件（jpg/png）。数字 key（`320`、`640`、
`1280`）是对应像素宽度的 AVIF 缩略图 —— 按实际显示尺寸选择最接近的
一档即可。

### 稳定标识符

| 实体     | 标识                                           |
| -------- | ---------------------------------------------- |
| Subject  | `bangumi_id`（没有 bangumi_id 的作品会被排除） |
| Location | `id`（8 位稳定字符串）                         |
| Episode  | 复合 `<bangumi_id>:<type>[:vol<N>]:<number>`   |

## 授权与数据来源

### 授权

本数据集是多来源材料的公共快照。不同字段保留各自来源条款；
完整快照包含 CC BY-NC-SA 4.0 内容，因此整体仅限非商业使用。

- **必须署名。** 建议同时保留多层署名：
  - **数据集层。** 注明
    **"Animap contributors (https://animap.app)"** 并附本数据集
    release 页面的链接。
  - **单条场景层（强烈建议）。** 展示某条 `scene_reference` 时，
    同时显示该条的 `source_name` 并链接到 `source_url`。
- **仅限非商业用途。**
- **相同方式共享。** 衍生作品须遵守对应来源字段的 ShareAlike 条款。

授权说明见 [`LICENSE`](./LICENSE)；完整法律文本以
[CC 官方中文法律文本][cc-by-nc-sa-legal-zh] 为准。

### 数据来源

本数据集是多个上游来源的衍生产物，各来源适用各自的许可条款。

| 字段范围                                       | 来源                                                                                                                  | 条款            |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------- |
| `locations.*`、`scene_references.*`            | [anitabi.cn](https://anitabi.cn) — 参考其 [API 文档](https://github.com/anitabi/anitabi.cn-document/blob/main/api.md) | CC BY-NC-SA 4.0 |
| `subjects.*`（标题、日期、分类）、`episodes.*` | [Bangumi (bgm.tv)](https://bangumi.tv/)                                                                               | CC BY-SA        |
| 多语言整理 / 翻译                              | Animap 项目的数据处理流程，包含 AI 辅助步骤（详见下文）。                                                            | —               |

#### AI 辅助步骤

下述步骤是整体数据处理流程中的 AI 辅助环节，均使用
**Claude Sonnet 4.6**（Anthropic）完成。

- **anitabi 衍生字段**（`locations.name`、`locations.description`、
  `scene_references` 元数据） —— 处理流程中使用 AI 辅助 _改写_
  （修正错别字、统一为正式语气、移除不当语句）与翻译。这些字段因此是
  anitabi 原内容的衍生作品，并非逐字照搬。
- **bangumi 衍生字段**（`subjects.name`、`episodes.name`） —— 处理流程中
  仅使用 AI 辅助翻译，原文内容保持不变，只按目标语言重新呈现。

通过 `meta.cdn_base_url + image[*]` 引用的图片资源不属于本数据集的
授权范围，其权利状态可能因具体资源而异。这里的存储 key 仅用于
引用 / 检索；如需访问、使用或重新分发相关资源，请自行确认所需权限。

## 版本

- `meta.schema_version`（当前为 `1`）仅在出现不兼容变更时递增。
  预告期与并行发布的过渡区间会写在
  [`CHANGELOG.md`](./CHANGELOG.md) 里。
- 快照以 `YYYY-MM-DD` 打 tag。封闭测试期间 Release 全部手工发布，
  没有固定节奏。
- 封闭测试期间所有快照都是 GitHub **pre-release**，因此
  `releases/latest/...` 无法解析；请使用具体 tag URL。正式版（GA）
  发布后，`latest` 会指向最近一次非 pre-release 的快照。

## 问题反馈

- **地点缺失 / 错误**：封闭测试期间暂不提供修正渠道。
  本数据集是单向 dump，在这里修改不会回灌到主站。
- **Schema bug / 字段建议**：欢迎在
  [issues](https://github.com/project-animap/animap-data/issues) 中提出。

[cc-by-nc-sa-legal-zh]: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.zh-hans
[releases]: https://github.com/project-animap/animap-data/releases
