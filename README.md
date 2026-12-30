# PhiLia Note

[下载 Windows 版](https://github.com/philia-lv093/PhiLia-Note/releases/latest)

## PhiLia Note 0.3 · Windows x64

把 PDF、Word、PPT、Markdown 和 TXT 拖进资料库，输入问题后点击引用，就能回到对应页、幻灯片或段落。

### 这版新增

- Windows 独立窗口，退出前二次确认，默认继续使用。新图标保留了羽毛笔和书。
- 支持编辑文本笔记、自动保存草稿、回收站恢复、分组搜索和收藏。
- 问答先显示本机找到的原文，再由你选择是否生成回答。支持 ChatGPT 订阅（Codex CLI）和 Gemini（Antigravity CLI），也可选择 DeepSeek、OpenAI、Gemini API、Ollama 或自定义兼容接口。
- 订阅方式使用各自客户端的已登录账号和额度。订阅调用失败会提示错误，不会切换到 API。

### 安装与升级

下载 **PhiLia-Note-Windows-x64.zip**，解压并运行 PhiLia Note.exe。需要 Windows 10/11 x64、WebView2 Runtime 和 .NET Framework 4.8。升级前请关闭旧版。同一 Windows 用户的旧版资料会自动沿用，建议升级后统一使用新版。

### 模型与隐私

- ChatGPT 请安装官方 Codex CLI，运行 `codex login` 并选择 ChatGPT 登录。Gemini 请安装 Antigravity CLI，运行 `agy login`。可通过 `agy models` 查看账号支持的模型名称。
- 选择 API 时可在窗口内填写自己的密钥。Ollama 需要先启动本机服务并填入已安装的模型名称。
- 本机搜索和原文摘录可离线使用。点击生成后，问题和列出的片段将交给所选服务或客户端。客户端可能保存会话。请核对引用，扫描件需要先做 OCR。
