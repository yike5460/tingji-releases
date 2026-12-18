# 第三方组件与模型

这一页列出听记用到的第三方代码、资源和模型，以及它们的许可。分两部分：安装包里带着的，和第一次使用时才下载、不在安装包里的模型。

## 一、安装包里带着的

下面这些第三方代码和资源在安装包里。它们的许可全文放在应用包的 `Contents/Resources/Licenses/` 里，本仓库的 `licenses/` 文件夹里有同样的副本。

| 组件 | 是什么，在应用包的哪里 | 许可 | 许可全文 |
|---|---|---|---|
| FluidAudio 0.18.3 | 一个 Swift 库，在 Core ML（苹果自带的模型运行框架）上运行切句、语音识别和说话人的模型。它编进了主程序 `Contents/MacOS/TingJi` | Apache-2.0 | [licenses/FluidAudio-LICENSE](licenses/FluidAudio-LICENSE) |
| llama.cpp b12344 | 开源的模型运行程序。应用包的 `Contents/Helpers/llama/` 里放着它的服务程序 `llama-server` 和它要的十个动态库，精细识别和本地纪要的模型靠它运行 | MIT | [licenses/llama.cpp-LICENSE](licenses/llama.cpp-LICENSE) |

FluidAudio 的源码里另有一份第三方许可清单（它的 `ThirdPartyLicenses/` 文件夹），列的是 FluidAudio 里面用到的别人的代码和数据。这份清单里的文件，安装包除了 `LuxTtsEnglishG2P-LICENSE.md` 这一份，都原样带上了；不带这一份的原因写在下表后面。各项是什么、是什么许可，下表照文件的内容写：

| 许可文件 | 讲的是什么 | 许可 |
|---|---|---|
| [NemoTextProcessing-LICENSE.md](licenses/NemoTextProcessing-LICENSE.md) | text-processing-rs v0.3.0 预编译的 xcframework，FluidAudio 用它做文本规整（text normalization），它编进了主程序。它里面带着从 NVIDIA NeMo Text Processing 来的编译好的语法和文本规整的样例数据，并且静态链接了 rustfst、flate2 和别的一些 Rust 库 | text-processing-rs 和 NVIDIA NeMo Text Processing 是 Apache-2.0；rustfst 和 flate2 可以选 MIT 或 Apache-2.0；别的 Rust 库是 MIT 和（或）Apache-2.0 |
| [vbx-LICENSE.md](licenses/vbx-LICENSE.md) | VBx，原项目出自 BUT Speech@FIT。FluidAudio 分说话人时用到它 | Apache-2.0 |
| [fastcluster-LICENSE.md](licenses/fastcluster-LICENSE.md) | fastcluster 的代码，FluidAudio 分说话人时用它做层次聚类。版权人是 Daniel Müllner（1.1.23 和更早的版本）和 Google Inc.（1.1.24 起的改动） | 两条款的 BSD 式许可（文件里是条款原文） |
| [JapaneseG2P-LICENSE.md](licenses/JapaneseG2P-LICENSE.md) | Kokoro ANE（FluidAudio 里的一种语音合成）的日文文本前端：移植自 Misaki 的 `cutlet.py` 和 `num2kana.py`，带着 Misaki 的 `ja_words.txt` 词表，分词用 unidic-lite（UniDic 2.1.2）词典 | Misaki（包括它的 `cutlet.py` 和 `ja_words.txt`）是 Apache-2.0，其中 `cutlet.py` 改自 polm/cutlet（MIT）；`num2kana.py` 拷自 Greatdane/Convert-Numbers-to-Japanese（MIT）；unidic-lite 按 BSD 许可再分发 UniDic，UniDic 可以任选 GPL、LGPL 或 BSD |
| [KokoroAneSpanishFrenchG2P-LICENSE.md](licenses/KokoroAneSpanishFrenchG2P-LICENSE.md) | Kokoro ANE 的西班牙文、法文文本前端用的两个词表文件（放在 Hugging Face 上的 `FluidInference/kokoro-82m-coreml` 里）：词来自 ipa-dict，词表里没有的词用 CharsiuG2P 处理；不带 espeak-ng 的代码 | ipa-dict 是 MIT；CharsiuG2P 是 MIT |
| `KokoroANE-v3/` 文件夹里的 [NOTICE](licenses/KokoroANE-v3/NOTICE)、[conversion-LICENSE](licenses/KokoroANE-v3/conversion-LICENSE)、[mattmireles-LICENSE](licenses/KokoroANE-v3/mattmireles-LICENSE) | Kokoro ANE 语音合成的模型转换与生成部分。NOTICE 写明这部分可选的生成器用了 mattmireles/kokoro-coreml 的 Core ML 计算图，列了 FluidInference 做的修改，并写明底层的 Kokoro 权重是 hexgrad/Kokoro-82M 和 hexgrad/Kokoro-82M-v1.1-zh。conversion-LICENSE 的版权人是 laishere；mattmireles-LICENSE 是 mattmireles/kokoro-coreml 的许可 | 都是 Apache-2.0 |

FluidAudio 的资源包里原本带着 LuxTTS（FluidAudio 里的另一种语音合成）用的两个英文发音数据文件，里面有来自 eSpeak NG（GPL-3.0-or-later）和 FrequencyWords（CC-BY-SA-4.0）的内容；听记不用语音合成，这两个数据文件没有放进安装包，它们的许可说明 `LuxTtsEnglishG2P-LICENSE.md` 也就没有带。这个资源包的文件夹 `Contents/Resources/FluidAudio_LuxTtsG2pResources.bundle/` 还在应用包里，里面只剩一个写着资源包名字和类型的 `Info.plist`。

表里最后三项讲的是 Kokoro ANE。听记的源码里没有用到语音合成，Kokoro ANE 的这几份许可是随 FluidAudio 的许可清单一起带上的。

AVAudioEngine、Core Audio、Core ML、SwiftUI 和 AppKit 是 macOS 自带的，不在安装包里。

## 二、第一次使用时下载的模型

下面这些模型不在安装包里，是第一次用到时下载到这台 Mac 上的：从 Hugging Face（一个公开存放模型的网站）下载，连不上时改从镜像站点 `hf-mirror.com`（存着同样文件的另一个网站）下载同样的文件。「下载的文件」一栏写的是 Hugging Face 上的仓库名。「许可」一栏只写能在出处里查到的；查不到许可名的，写「按发布方的许可使用」。

| 用途 | 模型和原发布方 | 下载的文件 | 许可 |
|---|---|---|---|
| 切句 | Silero VAD，用的是 v6.2.1；原项目是 snakers4/silero-vad | FluidInference 转换的 Core ML 版本：`FluidInference/silero-vad-coreml` | 按发布方的许可使用 |
| 识别（第一遍） | SenseVoice-Small；原模型是 FunAudioLLM 发布的 SenseVoiceSmall，出自 FunASR | FluidInference 转换的 Core ML 版本：`FluidInference/sensevoice-small-coreml` | 按发布方的许可使用 |
| 说话人 | pyannote community-1，由一个切分模型和 WeSpeaker 的声音特征模型组成；原模型是 pyannote/speaker-diarization-community-1 | FluidInference 转换的 Core ML 版本：`FluidInference/speaker-diarization-coreml` | 按发布方的许可使用 |
| 精细识别（可选，默认关着） | Qwen3-ASR-0.6B（标准档）和 Qwen3-ASR-1.7B（更准档） | ggml-org 转换的 GGUF 版本：`ggml-org/Qwen3-ASR-0.6B-GGUF` 和 `ggml-org/Qwen3-ASR-1.7B-GGUF`，每一档两个文件（模型本身，和它处理声音用的 mmproj） | 原模型是 Apache-2.0；转换后的文件按发布方的许可使用 |
| 本地纪要（可选） | Qwen3.5-9B，用的是 4 位量化的 Q4_K_M 版本 | unsloth 转换的 GGUF 版本：`unsloth/Qwen3.5-9B-GGUF` 里的 `Qwen3.5-9B-Q4_K_M.gguf` | 原模型是 Apache-2.0；转换后的文件按发布方的许可使用 |
| 麦克风降噪（设置 › 识别 里一个默认关着的实验性开关，打开之后才下载） | LocalVQE，用的是 v1.3；原项目是 localai-org/LocalVQE | FluidInference 转换的 Core ML 版本：`FluidInference/localvqe-coreml` | Apache-2.0 |

切句、识别和说话人的模型在第一次使用时下载，下好之后不联网也能转写。精细识别和本地纪要的模型只在你打开了精细识别、选了本地模型之后才下载；这两样固定用模型仓库里某一个版本的文件，下载时核对文件的校验值，对不上的不用。`~/Library/Application Support/TingJi/models/sensevoice-small/` 里也可以放置自行微调并编译成 Core ML 的 `SenseVoiceSmall.mlmodelc` 第一遍识别编码器（底模同样出自 FunAudioLLM 发布的 SenseVoiceSmall，按发布方的许可使用；若微调使用了公开中英对话数据集 ASCEND，该数据集由 CAiRE 按 CC-BY-4.0 许可发布）。

用云上的模型写纪要或整理语音输入时，模型由你选的服务商（Anthropic 的 Claude、OpenAI 的 GPT，或者 Amazon Bedrock 上的模型）运行，不下载到这台 Mac 上。
