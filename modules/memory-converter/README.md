# 记忆库版本转换

记忆库版本无损互转：V1 的 memory.sqlite 与 V2 的 database.sqlite 一键互转。V1 的 items/gists/kv/meta 按 chatId 拆成多个 scope 写进 V2 的 bot_memory；反向合并回 V1。字段原样搬运，pin/cls/gua/hits 等扩展字段一个不丢。面板拖拽转换、转前自动备份；纯本地文件操作，不联网。
