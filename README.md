# PhiLia Note

[下载 Windows 版](https://github.com/philia-lv093/PhiLia-Note/releases/latest)

## PhiLia Note 0.9 · Windows x64

把 PDF、Word、PPT、Markdown 和 TXT 拖进资料库，输入问题后点击引用，就能回到对应页、幻灯片或段落。

### 中英互搜

- 「跨语言」默认使用内置离线词典。输入「交集」或 intersection，点击译词即可单独筛选，点击结果直接定位到原文。可用「交集 | intersection」手动指定多个词。
- 「本地语义」按句意查找。首次使用会询问是否从 Hugging Face 下载约 135 MB 的模型到当前资料库旁的 PhiLia-MiniLM-v1 文件夹。下载校验后可离线使用，不需要 API 或订阅。只在内存缓存向量，重启后首次搜索较慢，大型资料库建议先选择分组。更换资料库位置后可复制该模型文件夹或重新下载。
- 词典可能列出多个词义，语义匹配显示最多 50 条相似片段，请对照原文判断。扫描页请先识别文字。
- 「AI 翻译」需手动选择，翻译时只将搜索词和目标语言交给所选服务，资料在本机检索。
- 词典根据 [ECDICT](https://github.com/skywind3000/ECDICT) 提取并补充部分术语。语义模型为 [MiniLM](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) 的 [Xenova ONNX 量化版](https://huggingface.co/Xenova/paraphrase-multilingual-MiniLM-L12-v2)。

### PDF 阅读与检索

- 默认按原版查看 PDF，支持翻页、跳页和点击放大。引用直接定位到对应页，可切换文字版查看高亮。
- 改用 PDFium 提取文字，改善中文乱码和跨行搜索。已导入的 PDF 可点击「重建索引」重新提取。
- 支持导入纯扫描件。点击「识别本页」可调用 Windows 本地 OCR，需安装相应语言包。公式、表格请对照原版核实。

### 资料库可以搬家了

- 在「存储与迁移」选择本机目录，一键复制并校验资料库，自动切换后在原位置保留备份。目标目录若已有同名资料库，请另选目录。
- 单文件导入上限从 50 MB 提高到 500 MB。原件分块传输和入库，解析及全文索引仍需额外内存与磁盘空间。
- 迁移后请使用 0.6 或更高版本，旧版只识别默认目录。

### 推理等级和自动更新

- ChatGPT 订阅可按模型选择推理等级并自动记住选择。Gemini 按客户端提供的模型变体切换。
- 启动时检查 GitHub 新版本，点击更新后下载并验证签名，正常退出时安装。请放在有写入权限的文件夹。
- 优先使用本机较新版 Codex CLI，并在账户页显示版本号。

### 模型与账户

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
- 本机搜索和原文摘录可离线使用。点击生成后，问题和列出的片段将交给所选服务或客户端。客户端可能保存会话。请核对引用，扫描页可按需识别。
