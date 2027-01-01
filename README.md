# 墨韵 0.1.0 · SillyTavern 手机扩展测试版

适用于提供 SillyTavern.getContext()、对象参数 generateRaw、setExtensionPrompt、saveMetadata 的近期酒馆。不是独立网页，不需要 Extras。ZIP 不能直接粘贴到酒馆的 Git URL 安装框。

安卓 Termux：把 moyun.zip 放在 Download，给 Termux 存储权限（termux-setup-storage）。先用 Ctrl+C 停酒馆，安装 unzip。以下假定酒馆在 ~/SillyTavern；位置不同请改第一行。此安装方式让本机这个酒馆的所有账号都能加载扩展，卡片按酒馆账号保存。

```sh
cd ~/SillyTavern && test -f public/script.js && mkdir -p public/scripts/extensions/third-party && unzip -n ~/storage/downloads/moyun.zip -d public/scripts/extensions/third-party && bash start.sh
```

最终路径 public/scripts/extensions/third-party/moyun/manifest.json。-n 不覆盖已有文件，适合首次安装。重开浏览器酒馆页面，在扩展设置中找「墨韵 · 打开文风工坊」，或输入框魔棒菜单找「墨韵 · 文风工坊」。未出现时核对路径、刷新页面、检查扩展是否启用。可在扩展管理中禁用并刷新。

先在已有消息的角色聊天内选择「手写文风」，写入“每段只写一句”，保存并应用。下一次普通生成后查看酒馆的提示词明细，搜索“墨韵 · 写作风格”。换一个聊天应无该项；切回恢复。提示词深度 4，System，实际位置和模型遵从度受酒馆版本、连接和预设影响。

连接模型后选择导入文章。只支持 UTF-8 TXT/MD（4 MB内）或粘贴。确认后经当前酒馆模型发送，可能计费；长文最多 6 个均匀选段加 1 次汇总，并非全文精读。保持前台，不要中途切换连接。中止只阻止后续请求。报告和模块使用酒馆设置保存，原文不由扩展持久化，模型服务或酒馆日志可能保留请求。先检查提取内容再启用；若模型格式不合要求，可对照报告手动填写规则。编辑保存为新卡，旧卡仍在。返回或关闭前先保存草稿。

未包含独立 API、断点恢复、自动试写、EPUB 或全局应用。已做模拟接口测试，尚未在实际 Android 酒馆上验证。
