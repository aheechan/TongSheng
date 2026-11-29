# 与 PrivateVoice 音色互通（beta）

同声只从自己的 `voice-repository\` 读取音色，**不再实时读取** PrivateVoice 的目录。
PrivateVoice 训练出来的角色，手动复制进来即可使用。

## 用法

1. 打开 `PrivateVoice\characters\<角色>\`；
2. 整个文件夹复制到同声安装目录的 `voice-repository\` 下；
3. 重启同声（或重新打开「声音模型训练」），音色列表里就会出现该音色。

## 自动兼容的差异

| 情况 | 处理 |
|---|---|
| PrivateVoice 的嵌套结构 `voice.gpt_ckpt` / `voice.sovits_ckpt` | 自动识别，无需改 JSON |
| profile 里记的是旧机器/旧位置的绝对路径 | 路径失效时回落到该角色 `checkpoints\<同名文件>` |
| `profile.json` 带 BOM（记事本另存为 UTF-8） | 用 `utf-8-sig` 读取，不会跳过 |
| 参考音频位置不同 | `reference.wav` → `dataset\reference.wav` |
| 参考文本 | `voice.reference_text` → `reference.txt` → `dataset\reference.txt` |
| 多余字段 `persona` / `llm` / `greeting` / `dataset` | 忽略，不影响合成 |

## 注意

- 复制进来的是**快照**：PrivateVoice 里重新训练后，需要再次复制覆盖才会更新。
- 同声训练的新音色也写在同一个 `voice-repository\`，两类音色可以共存。
- 音色库里的删除按钮会真的删除该文件夹，操作前确认是副本而不是唯一一份。
