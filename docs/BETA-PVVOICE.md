# 与 PrivateVoice 音色互通（beta）

两种用法都支持：

1. **原地读取**：同声直接读取 `PrivateVoice\characters\*`，不复制权重；
2. **复制进来**：把 `characters\<角色>` 整个复制到同声的 `voice-repository\` 下即可使用，
   profile.json 里的 A 版嵌套结构（`voice.gpt_ckpt` 等）会被自动识别。

## 使用

1. 打开主窗口或「声音模型训练」窗口的音色列表；
2. PrivateVoice 的角色会以 `名称 · PV` 出现（内部 id 为 `pv:<角色目录名>`）；
3. 选中即可用于合成，选择会写入 `config.yaml` 的 `tts.voice`。

## 路径解析

| 项 | 规则 |
|---|---|
| GPT / SoVITS 权重 | profile 中的绝对路径（存在则用）→ 该角色 `checkpoints\<同名文件>` |
| 参考音频 | `<角色>\reference.wav` → `<角色>\dataset\reference.wav` |
| 参考文本 | profile 的 `voice.reference_text` → `reference.txt` → `dataset/reference.txt` |

## 注意

- `pv:` 音色只读：音色库里的删除按钮会提示去 PrivateVoice 管理，避免误删 A 的角色目录。
- 训练新音色仍写入同声自己的 `voice-repository`，两套来源并存。
- PrivateVoice 里的角色若缺权重或参考音频，会以 zero-shot 或不出现在列表中呈现。

## 直接复制进来时的行为

- `profile.json` 的紧凑结构（`gpt_ckpt`/`sovits_rec`）与 PrivateVoice 的嵌套结构（`voice.*`）都能解析；
- 绝对路径失效（换机器、A 被移动或卸载）时，自动回落到该角色目录下 `checkpoints\<同名文件>`；
- 参考音频依次找 `reference.wav` → `dataset\reference.wav`，参考文本取 `voice.reference_text` → `reference.txt`；
- `profile.json` 带 BOM（记事本另存为 UTF-8）也能读取；
- 多余的字段（`persona`、`llm`、`greeting`、`dataset` 等）会被忽略，不影响合成。
