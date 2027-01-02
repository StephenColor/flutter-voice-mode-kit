# VoiceMode Kit for Flutter 🎙️

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/#voicemode)
>
> 一次完整语音回合的可点击 HTML 复刻：点麦克风，看 idle → listening → thinking → speaking。不用安装、不用注册；对话套件与看板套件在同一页面，十款套件一页看完。

[English](README.md) | **简体中文**

**Flutter 全屏语音助手界面套件**：呼吸球体、实时声纹波形、实时字幕、五态状态机，配一个可替换的 `VoiceEngine` 适配器和一套脚本化的 Mock 引擎。**零第三方依赖。**

> 本仓库是产品展示页 —— 只放说明文档、商业许可和截图，**不含任何源代码**。完整 Flutter 源码（`flutter_voice_mode_kit` 1.0.1）作为付费套件出售。

| 渠道 | 价格 | 商品页 |
| --- | --- | --- |
| **Gumroad**（一次买断，含源码 ZIP） | **$1.90** | [stephencolor.gumroad.com/l/flutter-voice-mode-kit](https://stephencolor.gumroad.com/l/flutter-voice-mode-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit) |
| **Codester**（一次买断，含源码） | **$15** | [codester.com/items/76671](https://www.codester.com/items/76671/voicemode-flutter-voice-assistant-ui-kit) |

## 界面

七个界面全部随套件提供：首页、权限预解释、聆听、思考、播报、历史、设置。

![VoiceMode Kit for Flutter — 全部界面](showcase/7-screens-overview.png)

一次完整的语音轮次（点按 → 聆听涟漪 → 思考轨道 → 播报球体 → 字幕落出回复）：

![一次完整的语音轮次](showcase/demo-voice-turn.gif)

| 聆听 | 思考 | 播报 |
| --- | --- | --- |
| ![聆听](showcase/screen-3-listening.png) | ![思考](showcase/screen-4-thinking.png) | ![播报](showcase/screen-5-speaking.png) |

| 权限预解释 | 会话历史 | 语音设置 |
| --- | --- | --- |
| ![权限预解释](showcase/screen-2-primer.png) | ![会话历史](showcase/screen-6-history.png) | ![语音设置](showcase/screen-7-settings.png) |

## 它解决什么问题

语音助手的难点很少在“调用语音识别”，而在用户说完那句之后、第一句回答出来之前 —— 屏幕上到底在发生什么。自己动手做，几乎都会踩到同一批坑：

- 波形停在最后一帧，看不出麦克风其实已经关了；
- 识别结果是“部分 → 最终”两段，直接塞进 `Text` 会抖、会闪、会把用户正在往上翻的列表拽回底部；
- 等待回复时整个界面一片空白，用户不确定是不是卡死了；
- 说完一句后还想补一句，却没有入口；
- 权限弹窗被拒绝后直接走进死胡同，没有文字输入这条退路。

VoiceMode Kit 把这段体验拆成五个明确状态，每个状态一种动效，全部由 `VoiceController` 从引擎事件推导出来。你接 Whisper、`speech_to_text`、还是自建 TTS，界面一行都不用改。

## 五态状态机

| 状态 | 由什么触发 | 视觉表现 | 用户此时能做什么 |
| --- | --- | --- | --- |
| `idle` 待机 | 初始状态 / 一轮对话结束 | 球体缓慢呼吸 | 按住或点按麦克风开始说话 |
| `listening` 聆听 | `VoiceLevelEvent`、`UserPartialEvent` | 声纹涟漪随音量起伏，字幕淡显部分识别结果 | 停止说话、取消本轮 |
| `processing` 思考 | `UserFinalEvent` | 轨道环旋转 | 等待回复，可中止 |
| `speaking` 播报 | `AssistantPartialEvent`、`AssistantReplyEvent` | 球体随播报幅度变形，字幕逐字落出 | 打断播报、直接追问 |
| `error` 出错 | `VoiceErrorEvent` | 单次脉冲提示，不摇晃不跳变 | 重试、转文字输入 |

## 核心特性

| 能力 | 说明 |
| --- | --- |
| 五种状态的独立动效 | 待机呼吸、聆听涟漪、思考轨道、播报变形、出错脉冲，各自一条动画曲线 |
| 点按 + 按住两种说话方式 | `MicButton` 同时支持 tap-to-toggle 与 hold-to-talk，指针移出 / 系统中断会自动取消，防误触 |
| 部分识别结果的处理 | `TranscriptView` 把 partial 淡显、final 定稿，新内容自动滚到底，但用户一开始手动上滑就让位 |
| 权限预解释页 | 在系统弹窗之前先讲清楚要什么权限、用来做什么；被拒绝后跳到文字输入，不留死角 |
| 会话历史 | 只收录已完成的轮次，滑动删除并支持撤销 |
| 语音设置 | 音色选择、语速、触感反馈、波形样式（柱状 / 镜像） |
| 明暗双主题 | 通过 `ThemeExtension` 提供预设，状态栏字色自动匹配 |
| 无障碍 | 全量语义标签、跟随系统“减弱动态效果”（`MediaQuery.disableAnimations`） |
| 绘制开销可控 | 绘制器全部包在 `RepaintBoundary` 内，球体只跑一个 `AnimationController` |
| 窄屏与横屏 | 320 px 宽度、横屏均无溢出 |

## 套件内容

| 模块 | 作用 |
| --- | --- |
| `BreathingOrb` | 五态各自的球体动效：待机呼吸、聆听涟漪、思考轨道、播报声纹、出错脉冲 |
| `WaveformBars` | 声幅历史绘制器，柱状与镜像两种风格 |
| `MicButton` | 点按切换 **与** 按住说话，指针取消安全，过滤误触 |
| `TranscriptView` | 部分结果淡显 → 定稿，自动滚动且让位于用户手动滚动 |
| `VoiceController` | `ChangeNotifier`，把引擎事件折叠成五态状态机 |
| `VoiceEngine` | 抽象适配器：接 `speech_to_text`、Whisper 或任意 TTS，都不必改组件 |
| `MockVoiceEngine` | 脚本化对话，带真实感的部分结果与网络延迟，完全离线可跑 |
| `PermissionPrimerScreen` | 权限预解释页，拒绝后转到文字输入 |
| `SessionHistoryScreen` | 已完成会话列表，滑动删除可撤销 |
| `VoiceSettingsScreen` | 音色、语速、触感与波形设置 |

## 快速开始

```bash
flutter create my_app
cd my_app
# 把套件里的 lib/ 放进去，然后：
flutter run   # 演示 App 直接接在 MockVoiceEngine 上 —— 不用 Key，不用配置
```

```dart
import 'package:flutter_voice_mode_kit/voice_mode.dart';

final controller = VoiceController(engine: MockVoiceEngine());

Navigator.of(context).push(MaterialPageRoute(
  builder: (_) => PermissionPrimerScreen(controller: controller),
));

// 上线时只换这一行：
// final controller = VoiceController(engine: MySpeechToTextEngine());
```

## 接入真实语音

实现一次适配器即可，UI 不需要任何改动：

```dart
class MySpeechToTextEngine implements VoiceEngine {
  @override
  Stream<VoiceEvent> get events => _events.stream;   // 发出上面那几种事件

  @override
  Future<void> startListening() async {
    // speech_to_text.listen(onResult: …) → 发 UserPartialEvent / UserFinalEvent
    // 它自己的音量流 → 发 VoiceLevelEvent
  }

  @override
  Future<void> stopListening() async { /* … */ }

  @override
  Future<void> sendUserText(String text) async { /* … */ }

  @override
  Future<bool> requestPermission() async { /* … */ }

  @override
  void dispose() { /* … */ }
}
```

下载包里的 README 附了完整接入步骤，包括用 `shared_preferences` 持久化 `VoiceSettings` 的示例代码。

## 质量基线与实测数据

- **80 项测试、8 个测试文件，全部通过**
- `flutter analyze`：**0 issues**（Flutter 3.50.0 / Dart 3.14.0）
- **零第三方依赖**（`flutter_lints` 仅作为开发依赖）
- 320 px 窄屏、横屏下均无溢出
- 跟随系统“减弱动态效果”开关
- 全量无障碍语义标签
- 绘制隔离（`RepaintBoundary`），单个 `AnimationController` 驱动球体
- 明暗双主题经 `ThemeExtension` 提供

## 环境要求

- Flutter 3.35 → 3.50+（用到 `RadioGroup` 与 `Color.withValues`），Dart 3.9+
- 演示 App 可在 Flutter 能绘制的所有平台运行；真实语音能力取决于你接入的引擎

## 商业授权

商业许可：可用于**任意数量**的自营 App 与客户项目，并直接售卖成品；**不得转售套件源码本身**。完整条款见下载包内的 `LICENSE-COMMERCIAL.md`。

## 常见问题

**需要 API Key 或联网吗？**
不需要。演示直接跑脚本化的 `MockVoiceEngine`，离线可看完整交互；接你自己的后端时才有网络请求。

**能替换成别的语音识别 / 合成服务吗？**
能。所有差异都收在 `VoiceEngine` 一个抽象类里，换引擎不改组件、不改页面。

**音频文件、录音存储怎么办？**
本套件只负责交互层，不落盘音频。录音、上传、清理都留在你的引擎实现里，策略由你定。

## 链接

- Gumroad：https://stephencolor.gumroad.com/l/flutter-voice-mode-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit
- Codester：https://www.codester.com/items/76671/voicemode-flutter-voice-assistant-ui-kit
- 商店主页：https://stephencolor.gumroad.com?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit
- 上一款：https://stephencolor.gumroad.com/l/flutter-ai-starter-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit
- 开发手记：https://dev.to/stephencolor/building-a-full-screen-voice-assistant-ui-in-flutter-with-zero-dependencies-5f4p

## 已验证测试与已修 Bug 日志

- **测试套件 —— 80 项测试：通过 80、跳过 0、失败 0。** `flutter analyze`：0 问题。
- **测试全绿之后才抓出并修掉的真 Bug：5 个** —— 状态机 · 生命周期 · 大字号排版。
- **Bug 日志摘录（据审计记录译出）：**

> 在转写进行中按麦克风停止，会让控制器永久卡在“processing”状态；离开语音页面时引擎从未被停掉，于是上一条回复会继续填进下一次会话。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Flutter 套件合计 1,731 项测试、20 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本仓库是展示页，不是商品本身。** 这里只有 README、授权与截图；完整源码（`lib/` 与 80 项测试）在付费压缩包里。本仓没有任何 `.dart` 文件。
- **技术栈与要求：** Flutter 3.35+（在 3.50 上验证；套件用到 `RadioGroup` 与 `Color.withValues`），Dart 3.9+；零第三方依赖（`flutter_lints` 仅是开发依赖）。
- **演示离线且脚本化。** `MockVoiceEngine` 播放一段固定对话，带模拟的局部结果与延迟；演示里没有麦克风、网络或 API Key。
- **真实语音由你接入。** 套件是交互层：实现 `VoiceEngine`（例如 `speech_to_text`、Whisper 或某个 TTS 服务）与 `requestPermission()`，组件无需改动。套件不落盘、不上传音频 —— 录音、存储与清理都留在你的引擎里。
- **测试套件驱动的是 `MockVoiceEngine`**；真实识别器只通过你写的适配器运行。
- **不含 `android/` 与 `ios/` 目录**；快速开始用 `flutter create` 建工程，再把 `lib/` 放进去。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是完整 Flutter 源码（`lib/`）、80 项测试、`CHANGELOG.md`、README 与商业授权。买前可以先[点开在线演示](https://stephencolor.github.io/flutter-ai-starter-kit/#voicemode)：一轮完整语音（idle → listening → thinking → speaking），HTML 版，无需安装。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的 App 并直接售卖成品，可修改、可闭源发布；不得转售套件本身。完整条款见 `LICENSE-COMMERCIAL.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Flutter Production Suite 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit)：十款一起 **$14.90**（单买合计 $19.00）。

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,731 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-voice-mode-kit">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | **VoiceMode Kit**（本套件） | 全屏语音助手：波形、聆听与打断 |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | 离线优先同步队列与同步状态 UI |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | 命令面板：模糊搜索、排序与标签分面 |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | 预约时段、日程与跨时区墙钟时间 |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
