# 墨韵 0.2.0 · SillyTavern 手机扩展测试版

从酒馆「扩展 → 安装扩展」安装 `https://github.com/MoYunLab/SillyTavern-MoYun.git`。已通过 Git 安装则在仓库发布新版后检查更新并刷新，不要再解压一份。原有文风库和当前聊天绑定沿用 0.1.0。面板标题显示 0.2 表示新版已加载。

## 提取 API 设置

打开「墨韵 → 提取 API 设置」，也可在导入页展开「提取 API」。默认跟随酒馆，调用 generateRaw。独立模式不需要主 API 在线，且不会自动回退到主 API。正常聊天仍需可用的酒馆连接。

1. 选择「独立 · DeepSeek 官方」：预填 `https://api.deepseek.com` 和 `deepseek-flash`，也可填 `deepseek-v4-pro`。使用 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 的 API Key，参见[官方文档](https://api-docs.deepseek.com/zh-cn/)。或选「独立 · OpenAI 兼容」，填写可信 HTTPS 基址（如 `https://example.com/v1`）或完整 `/chat/completions` 路径及模型 ID。只支持非流式、Bearer 密钥、Chat Completions 格式。
2. 优先用支持 providerRequests 的酒馆内置密钥管理，点击对应域名的密钥按钮配置，按主机保存到酒馆服务端。旧版自动选浏览器直连：密钥只在本页临时使用，切换接口、改地址或刷新后需重新填。其他同页面脚本可能读取输入，只在可信环境使用。若跨域被拒绝，升级支持密钥管理的酒馆或换支持跨域的可信接口，不要关闭浏览器安全防护。
3. 「测试连接」只发送简短测试，不发文章，可能计费。「保存配置」保存选择、地址和模型，不保存密钥。请勿将密钥放入模型名、地址、截图或仓库。切换服务商后请核对发送目标。
4. 导入文章并确认费用和目标。独立模式每段最多 3500 字符，最多 6 段和 1 次汇总，单次请求 120 秒超时。停止可中断等待，不保证服务商停止计费。检查结果后「保存并应用」。

## 手动安装（未通过 Git 安装时）

安卓 Termux：将压缩包改名为 moyun.zip 放在 Download，给 Termux 存储权限（termux-setup-storage）。先用 Ctrl+C 停酒馆，安装 unzip。以下假定酒馆在 ~/SillyTavern；位置不同请改第一行。此安装方式让本机这个酒馆的所有账号都能加载扩展，卡片按酒馆账号保存。手动升级请备份后替换原 moyun 文件夹内的四个文件。

```sh
cd ~/SillyTavern && test -f public/script.js && mkdir -p public/scripts/extensions/third-party && unzip -n ~/storage/downloads/moyun.zip -d public/scripts/extensions/third-party && bash start.sh
```

最终路径 public/scripts/extensions/third-party/moyun/manifest.json。-n 不覆盖已有文件，适合首次安装。重开浏览器酒馆页面，在扩展设置中找「墨韵 · 打开文风工坊」，或输入框魔棒菜单找「墨韵 · 文风工坊」。未出现时核对路径、刷新页面、检查扩展是否启用。可在扩展管理中禁用并刷新。

先在已有消息的角色聊天内选择「手写文风」，写入“每段只写一句”，保存并应用。下一次普通生成后查看酒馆的提示词明细，搜索“墨韵 · 写作风格”。换一个聊天应无该项；切回恢复。提示词深度 4，System，实际位置和模型遵从度受酒馆版本、连接和预设影响。

支持 UTF-8 TXT/MD（4 MB内）或粘贴。长篇可能只抽样，并非全文精读。保持前台，不要中途切换连接。跟随模式中止只阻止后续请求。报告和模块使用酒馆设置保存，原文不由扩展持久化，模型服务或酒馆日志可能保留请求。先检查提取内容再启用；若模型格式不合要求，可对照报告手动填写规则。编辑保存为新卡，旧卡仍在。返回或关闭前先保存草稿。

未包含断点恢复、自动试写、EPUB 或全局应用。模拟接口测试不代表已在实际 Android 酒馆或真实付费模型上验证。
