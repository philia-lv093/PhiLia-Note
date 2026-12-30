# PhiLia Note

[下载 Windows 版](https://github.com/philia-lv093/PhiLia-Note/releases/latest)

## PhiLia Note 0.4 · Windows x64

把 PDF、Word、PPT、Markdown 和 TXT 拖进资料库，输入问题后点击引用，就能回到对应页、幻灯片或段落。

### 这次用的哪个模型？还剩多少额度？

- 左侧新增「模型与账户」，空资料库也能查看。客户端支持时，会显示脱敏账号、套餐、可用模型、剩余额度和重置时间。
- 在「知识库问答」的提问框下方就能切换服务和模型。常用选择会保存在本机，自定义接口和手填密钥只在当前窗口使用。
- 回答顶部显示服务、模型和耗时。客户端没有返回模型名时，会标明所选模型和信息缺失情况。
- 点击「复制回答」可一起复制出处，方便整理复习笔记。

支持通过 Codex CLI 使用 ChatGPT 订阅，通过 Antigravity CLI 使用 Gemini，也可以选择 DeepSeek、OpenAI、Gemini API、Ollama 或自定义兼容接口。订阅调用失败时不会自动切换到 API。

因为某些不可抗力因素，本软件不支持克劳德大小姐（

### 安装与升级

下载 **PhiLia-Note-Windows-x64.zip**，解压并运行 PhiLia Note.exe。需要 Windows 10/11 x64、WebView2 Runtime 和 .NET Framework 4.8。升级前请关闭旧版。同一 Windows 用户的旧版资料会自动沿用，建议升级后统一使用新版。

### 模型与隐私

- ChatGPT 请安装官方 Codex CLI，运行 `codex login` 并选择 ChatGPT 登录。Gemini 请安装 Antigravity CLI，运行 `agy login`。可通过 `agy models` 查看账号支持的模型名称。
- 选择 API 时可在窗口内填写自己的密钥。Ollama 需要先启动本机服务并填入已安装的模型名称。
- 本机搜索和原文摘录可离线使用。点击生成后，问题和列出的片段将交给所选服务或客户端。客户端可能保存会话。请核对引用，扫描件需要先做 OCR。
