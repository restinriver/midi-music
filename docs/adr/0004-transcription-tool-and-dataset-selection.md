# 音频转录与数据集选型：Basic Pitch × MAESTRO 为主，Slakh2100 × MT3 补多乐器

主实验用 **MAESTRO v3.0.0** 作配对参考 MIDI（Yamaha Disklavier 硬件采集，音频–MIDI 对齐约 3 ms，1276 场 / 198.7 小时），音频转录先走 **Basic Pitch**（Apache-2.0、CPU 可跑、直接输出 note events）。多乐器 / 含鼓的场景改用 **Slakh2100**（2100 首 / 145 小时，CC BY 4.0；音频由 MIDI 合成，有 domain gap）与 **MT3**（Apache-2.0，支持多乐器含鼓，无 velocity）。规模先取 20–50 首。

理由与边界：实验的变量是 DSL 压缩率，不是转录 SOTA，所以先用门槛最低、许可最宽松的 Basic Pitch 把「音频→note events→DSL→压缩率」闭环跑通并冻结误差口径，再用 MT3 / YourMT3+ 做多乐器验证。代价：MAESTRO 仅古典钢琴、CC BY-NC-SA 4.0（非商用），结论**不能直接外推**到流行歌；MusicNet 对齐差、ATEPP 的 MIDI 是模型转写（做真值会循环论证），不作真值；ASAP 依赖 MAESTRO v2.0.0（不是 v3），版本要钉死。

Considered Options: 全用 Slakh 合成数据（真值干净但 domain gap 大）；用 MusicNet / ATEPP 当真值（对齐或来源不可信）；用通用多乐器模型做主实验（门槛高、无 velocity）。
