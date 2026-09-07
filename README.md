# AI 产品架构拆解

通过公开页面、交互过程与已有证据，分析 AI 创作产品的用户旅程、Agent 协作和产品架构。

| 项目字段 | 说明 |
| --- | --- |
| 项目类型 | 个人产品分析案例集 |
| 分析对象 | 小云雀、即梦 AI、OiiOii |
| 当前交付 | 三份 HTML 报告与一份方法说明 |
| 阅读入口 | [在线报告目录](https://moro-w.github.io/ai-product-architecture-analysis/) |

## 分析报告

| 产品 | 在线预览 | 仓库文件 |
| --- | --- | --- |
| 小云雀 | [在线阅读](https://moro-w.github.io/ai-product-architecture-analysis/%E5%88%86%E6%9E%90%E7%BB%93%E6%9E%9C/%E5%B0%8F%E4%BA%91%E9%9B%80-%E4%BA%A7%E5%93%81%E6%9E%B6%E6%9E%84%E6%8B%86%E8%A7%A3.html) | [HTML 源文件](分析结果/小云雀-产品架构拆解.html) |
| 即梦 AI | [在线阅读](https://moro-w.github.io/ai-product-architecture-analysis/%E5%88%86%E6%9E%90%E7%BB%93%E6%9E%9C/%E5%8D%B3%E6%A2%A6-%E4%BA%A7%E5%93%81%E6%9E%B6%E6%9E%84%E6%8B%86%E8%A7%A3.html) | [HTML 源文件](分析结果/即梦-产品架构拆解.html) |
| OiiOii | [在线阅读](https://moro-w.github.io/ai-product-architecture-analysis/%E5%88%86%E6%9E%90%E7%BB%93%E6%9E%9C/OiiOii_%E4%BA%A7%E5%93%81%E6%9E%B6%E6%9E%84%E6%8B%86%E8%A7%A3.html) | [HTML 源文件](分析结果/OiiOii_产品架构拆解.html) |

## 阅读重点

- 用户如何从输入走到结果，流程中有哪些确认、修改与失败恢复环节。
- 用户可见的 Agent、工具与系统组件如何协作，输入输出是什么。
- 哪些结论有直接证据，哪些只是合理推断或建议设计。

## 方法与证据边界

[产品架构逆向分析方法](产品架构逆向分析skill.md) 用于理解分析流程。该文件引用的部分配套资源未包含在本仓库，因此目前作为方法说明阅读，不作为完整的可安装 Skill 包交付。

报告是基于观察材料形成的个人分析，不代表官方架构、内部实现或未公开的 System Prompt。涉及推断与建议时，以报告中的证据标记和限制说明为准。

## 本地阅读

下载仓库后，使用浏览器打开 `分析结果/` 中的 HTML 文件。无需配置 API Key，也无需调用模型。
