# itest英语作业考试助手

> iTEST 自主练习自动作答工具 · Windows 本地运行 · Python + Playwright + DeepSeek + faster-whisper

一个跑在 Windows 上的本地小工具：在 iTEST（[itestcloud.unipus.cn](https://itestcloud.unipus.cn/)）里进入「自主练习」后，它会接管专用的 Edge 浏览器窗口，按网站自己的分页逐页作答，听力题整段录制并本地转写成文字，最后强制核对答题卡，把没有记录到答案的题号明确列出来。**不会自动交卷**，交卷始终由你完成。

<!-- closed-source release page -->
> [!IMPORTANT]
> **本仓库是闭源（专有）软件的发布与下载页**，仅包含 README、许可协议与下载页（index.html），**不提供源代码，也不在任何公开渠道提供源码**。
> 仅许可免费下载与使用；禁止复制、修改、再分发及商业使用。条款见 [LICENSE](LICENSE)。

## 下载

最新版本 **v1.0.0**（2026-11-23）· [全部历史版本](https://github.com/1752370874-blip/itest-english-assistant/releases)

| 文件 | 大小 | 下载 |
| :-- | --: | :-- |
| `itest-english-assistant-portable-v1.0.0.zip` | 579.4 MB | [下载](https://github.com/1752370874-blip/itest-english-assistant/releases/download/v1.0.0/itest-english-assistant-portable-v1.0.0.zip) |
| `SHA256SUMS.txt` | 111 B | [下载](https://github.com/1752370874-blip/itest-english-assistant/releases/download/v1.0.0/SHA256SUMS.txt) |

<sub>下载页：<https://1752370874-blip.github.io/itest-english-assistant/></sub>

---
## 功能特性

- **以网站分页模型为准，逐页遍历**：读取各 section 的 `pageNumber` 之和作为总页数、`ITest.Answer.curPageNumber` 作为当前页，按 1、2、3 … 逐页作答，需要时用「上一题」或答题卡题号跳回，**不依赖「下一题」按钮碰运气**。
- **答题卡强制核对**：全部页处理完后，逐题检查 `#datika` 里网站是否真的记录了答案（`li.xn` 标记）；没记录的题从答题卡跳过去补答，补不了就报出题号并停止，绝不「看起来完成」就往下走。
- **听力整段录制 + 本地转写**：识别到听力大题后，注入页面内 `MediaRecorder` 录制整段音频（网站自动连续换页也不影响），用 faster-whisper `small.en`（CPU int8）整段转写，再回到该大题每一页逐页作答；补答时复用首次转写，不重新播放、不重新获取音频。
- **多种题型适配**：单选、多选、填空、阅读简答、完形填空（写 `selIntVal`）、15 选 10（选词填空）、听力填空、改错（同时写 `value` 属性）、文本翻译、作文输入框（`input` / `textarea` / `contenteditable`）。
- **未适配题型不静默跳过**：口语录音、附件上传、拖拽匹配等需要人工完成的题型会被识别出来，程序报出具体题号并停止。
- **密钥由 Windows 加密保存**：DeepSeek API Key 通过 DPAPI（`CryptProtectData`）加密存到 `deepseek-key.encrypted`，只有当前 Windows 用户能解开，不存明文；也支持 `DEEPSEEK_API_KEY` 环境变量。
- **专用浏览器目录**：使用独立的 `browser-profile`（Playwright `launch_persistent_context` + 系统 Edge），保存 iTEST 登录态，和你日常的 Edge 互不影响；目录被占用时会自动换一个恢复目录。
- **诊断留痕**：结尾仍未记录答案的题目，会把题号、页码、失败原因写进 `diagnostics/未完成-*.json`，方便继续适配题型。
- **隐私细节**：页面文本提取时会去掉姓名/学号段和倒计时数字；录音与转写稿只存在内存里，不落盘。


## 工作原理

```
┌──────────────┐   注入 PROBE 脚本    ┌────────────────────┐
│  专用 Edge   │ ───────────────────▶ │  assistant.py      │
│ (itest 页面) │ ◀─────────────────── │  逐页作答 / 核对    │
└──────────────┘   填控件 / 点分页     └─────────┬──────────┘
       │  ▲                                      │
       │  └──────── 答题卡状态 (#datika) ◀────────┘
       │
       ▼ MediaRecorder 整段录音
┌────────────────────┐   faster-whisper small.en   ┌──────────────┐
│  听力音频（内存）   │ ──────────────────────────▶ │  英文转写稿   │
└────────────────────┘        CPU int8 本地         └──────┬───────┘
                                                          ▼
                                            ┌────────────────────────┐
                                            │ DeepSeek (deepseek-flash)│
                                            │ 返回 JSON 答案 → 填页    │
                                            └────────────────────────┘
```

1. `启动.cmd` 用内置 `runtime\python.exe` 运行 `assistant.py`。
2. 读取（或让你输入并加密保存）DeepSeek Key，预载本地语音模型。
3. 以持久化用户目录启动系统 Edge，打开 iTEST；你登录、完成设备检测、进入自主练习页。
4. 程序探测到题目后开始：读取页面文本与可见控件 → 发给 DeepSeek 要 JSON 答案 → 校验答案完整性后写回控件 → 翻到下一页。
5. 听力大题先整段录音、整段转写，再回到该大题的每一页作答。
6. 最后一轮轮核对答题卡（最多 4 轮补答），仍有未记录答案就打印题号、写诊断文件并停止。
7. 你核对答题卡后自行交卷，回到控制台按回车关闭助手。


## 支持的题型

| 题型 | 处理方式 |
| --- | --- |
| 单选 / 多选 | 按 `row + qid/qindex/qsub` 分组点击 |
| 填空 / 阅读简答 / 翻译 | 写 `input` / `textarea` / `contenteditable` |
| 完形填空 | 点下拉选项并写入 `selIntVal` |
| 15 选 10 | 按 `control.options` 里的选项字母作答 |
| 听力填空 | 先整段转写，再按页作答 |
| 改错 | 写值并同步 `value` 属性，避免网站判定未作答 |
| 作文 | `contenteditable` 或文本框输入 |
| 口语录音 / 附件上传 / 拖拽匹配 | **不支持**，报出题号后停止 |


## 诊断与日志

结尾如果提示「以下题目仍没有记录到答案」，先别交卷，检查 `diagnostics/` 里最新的 JSON：

```json
{
  "time": "20261114-162639",
  "total": 58,
  "unanswered": [{ "num": "1", "qid": "1001081319", "qindex": "1" }],
  "attempts": [{ "question": "1", "reason": "..." }]
}
```

常见原因：听力没有可用转写、网站不允许回到该题、该题型尚未适配。


## 常见问题

**Q：为什么浏览器窗口里登录后没反应？**
A：程序只认「自主练习的答题页」。停在登录页、说明页、设备检测页时不会开始，请进入实际作答页面。

**Q：听力没有自动录音？**
A：音频必须由页面正常提供（页面能正常播放）。浏览器缓存、禁音、网站资源不可访问都可能导致失败，程序会明确报错而不是猜答案。

**Q：会不会自己交卷？**
A：不会。到末题、无法翻页、存在未适配题或仍有未记录答案时都会停止，交卷由你操作。

**Q：能换模型 / 换 Key 吗？**
A：Key 用 `更换密钥.cmd` 重设；模型在 `assistant.py` 里写死为 `deepseek-flash` 与 `small.en`，可自行修改。

**Q：`browser-profile` 能分享吗？**
A：不能。它保存着 iTEST 登录态，属于敏感数据，仓库与成品包都已排除。


## 隐私与安全

- **密钥**：DPAPI 加密，绑定当前 Windows 用户；程序不写明文、不打印密钥。注意同用户身份下的恶意程序仍可能读取。
- **登录态**：只存在本机 `browser-profile/`，不上传、不分享。
- **题目内容**：页面文本会发送给 DeepSeek API 用于作答；提取时已剔除姓名/学号段与倒计时数字。
- **录音与转写稿**：仅驻留内存，不写入文件；程序退出时清理引用。浏览器自身的媒体缓存不在本程序控制范围内。
- **不删除**：程序不会删除你的 iTEST 账号数据；答案由你自己最终提交。


## 免责声明

本项目仅供个人英语自主学习与技术研究使用。使用本工具可能违反所在学校、考试机构或 iTEST 平台的相关规定，请自行确认合规性并承担使用后果；作者不对任何成绩、处分或数据后果负责。AI 与语音识别都可能出错，提交前请务必自行核对。


## 致谢

- [Playwright](https://playwright.dev/)：浏览器自动化
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) / [Systran small.en](https://huggingface.co/Systran/faster-whisper-small.en)：本地英文语音识别
- [DeepSeek API](https://platform.deepseek.com/)：文本作答

---

## 许可

专有软件许可协议（EULA）：**仅许可免费下载与使用**，禁止复制、修改、再分发及商业使用。完整条款见 [LICENSE](LICENSE)。

© 2026 1752370874-blip（岁月在天河）。保留所有权利。
