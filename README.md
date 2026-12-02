# VoiceBridge · 通话实时字幕

把电脑正在播放的声音（通话对方）实时识别并翻译成中文字幕，支持置顶悬浮字幕窗和托盘后台运行。默认场景是**西班牙语 → 简体中文**。

> 本程序只捕获系统“播放”的声音，不采集麦克风；音频会上传到所配置的云端识别服务。

## 功能

- **系统声音捕获**：WASAPI 回环，自动跟随 Windows 默认输出设备
- **云端识别**
  - 豆包流式语音识别 2.0（小时版 / 并发版）
  - 通用模型接口（OpenAI 兼容 `/audio/transcriptions`）
  - 内置 OpenAI / Groq / 硅基流动 / Together 预设
- **人声门控**：Silero VAD 丢弃纯噪声段，减少按音频时长计费
- **翻译**
  - 本地：LLamaSharp + GGUF（Qwen2.5-7B 默认，可选 Gemma 2 9B、TowerInstruct 7B）
  - 云端：DeepSeek 等 OpenAI 兼容接口
  - 本地模型过慢时自动降级到更小模型（可开关）
- **字幕窗**：置顶悬浮、透明度可调、只显示最新两条译文
- **托盘**：开始/停止翻译、显示/关闭悬浮窗、退出；最小化或关闭到后台时自动停止翻译
- **单实例**：重复启动只会唤醒已有窗口

## 工作原理

```
系统播放声音
   ↓ WASAPI 回环
能量 VAD 断句 → Silero VAD 人声确认（丢弃纯噪声）
   ↓
云端识别（豆包 / 通用接口） → 西班牙语文本
   ↓
翻译（本地 GGUF 或云端 API）
   ↓
WebSocket 推送 → 主窗口 / 悬浮字幕窗
```

## 环境要求

- Windows 10 / 11 x64
- .NET Framework 4.8
- Microsoft Edge WebView2 Runtime（Win10/11 通常已内置；缺失时程序会提示下载）
- 可选：支持 Vulkan 的显卡（本地翻译加速）
- 构建需要 .NET SDK（可使用 `dotnet build`）

## 构建

```powershell
dotnet build host\VoiceBridge.csproj -c Release
```

输出目录：`dist\Release\`，运行 `VoiceBridge.exe`。

> `host\NuGet.config` 默认使用华为云 NuGet 镜像；海外网络可改为 `https://api.nuget.org/v3/index.json`。

## 运行与配置

1. 启动 `VoiceBridge.exe`；
2. 打开「设置」：
   - **语音识别**：选择豆包或通用模型接口，填写对应鉴权信息；
   - **翻译模型**：选择本地模型（可一键下载）或云端 API（填写 Key）；
3. 点击「开始」，或通过托盘菜单开始翻译；
4. 点「悬浮」切换为置顶字幕窗。

配置保存在程序目录 `data\config.json`，其中包含 API Key，**不要提交到仓库**。

### 豆包识别

- 资源版本：`volc.seedasr.sauc.duration`（小时版，按时长计费）或 `volc.seedasr.sauc.concurrent`（并发版，按并发包月）
- 语种建议：`es-MX`
- 鉴权方式取决于控制台版本：语音技术控制台的 API Key / 旧版 APP ID + Access Token

### 通用模型接口

任意兼容 OpenAI `/audio/transcriptions` 的服务，例如：

| 预设 | 接口地址 | 模型 |
|---|---|---|
| OpenAI | `https://api.openai.com/v1` | `whisper-1` |
| Groq | `https://api.groq.com/openai/v1` | `whisper-large-v3-turbo` |
| 硅基流动 | `https://api.siliconflow.cn/v1` | `FunAudioLLM/SenseVoiceSmall` |
| Together | `https://api.together.xyz/v1` | `openai/whisper-large-v3` |

设置页提供「测试语音识别」按钮，会发送一段约 2 秒的合成测试语音验证接口。

## 本地翻译模型

| 模型 | Q4_K_M 大小 | 说明 |
|---|---|---|
| Qwen2.5-7B-Instruct | 约 4.4 GB | 默认，质量与速度均衡 |
| Gemma 2 9B Instruct | 约 5.4 GB | 质量高，显存占用大 |
| TowerInstruct 7B | 约 3.8 GB | 翻译专用；**许可证为非商用（CC BY-NC 4.0）** |

模型文件放在程序目录 `models\` 下，不随仓库分发。模型各自遵循其原始许可证。

## 隐私与费用

- 识别的音频会上传到云端服务商；使用本地翻译时，文本不会离开本机，使用云端翻译时文本会上传。
- 豆包小时版按上传音频时长计费，静音/噪声段也可能计费，因此内置了人声门控；可在「断句设置」中关闭或调整。
- 通用识别接口和云端翻译按各服务商规则计费。

## 目录结构

```
host/                      C# WinForms + WebView2 主程序
  Core/                    音频捕获、VAD、识别、翻译、HTTP/WebSocket
  MainForm.cs              窗口、悬浮模式、托盘
  Program.cs               启动与单实例
resources/
  web/                     前端 HTML / CSS / JavaScript
  silero_vad.onnx          内嵌的人声检测模型（构建时打包进 exe）
```

## 已知限制

- 只捕获系统播放的声音，不采集麦克风；通话应用需使用 Windows 默认输出设备。
- 默认只翻译西班牙语，其它语种仅显示原文。
- 本地翻译的延迟和质量取决于模型大小、显存和 CPU。
- 悬浮窗透明度是窗口级透明度，文字会一起变淡（已加文字阴影并限制最低 50%）。

## 第三方组件

- [LLamaSharp](https://github.com/SciSharp/LLamaSharp) / llama.cpp（本地翻译推理）
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) + [Silero VAD](https://github.com/snakers4/silero-vad)（人声检测）
- [NAudio](https://github.com/naudio/NAudio)（音频捕获）
- [Newtonsoft.Json](https://www.newtonsoft.com/json)
- [Microsoft WebView2](https://learn.microsoft.com/microsoft-edge/webview2/)

## License

本仓库代码尚未指定开源许可证，上传前请按需要补充（如 MIT）。

第三方组件遵循各自许可证；TowerInstruct 模型为非商用许可（CC BY-NC 4.0），请勿用于商业用途。
