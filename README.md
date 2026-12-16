# 闪连 4.5.7 · 知遥定制版注入插件

作者：知遥（GitHub [@linjianyi1998](https://github.com/linjianyi1998)）

本仓库仅存放「闪连 4.5.7（`com.shanlian.pro`）」IPA 内两个注入 dylib 的知遥署名 / UI 重制版本，并在 GitHub Actions macOS Runner 上使用 `codesign` 做 ad-hoc 重签后发布。

## 改动内容

### 1. 闪连自动填写邀请码.dylib（内部 JBAutoFill → ZhiYaoTool，知遥助手 v1.1.0）

- LC_ID：`@rpath/JBAutoFill.dylib` → `@rpath/ZhiYaoTool.dylib`
- 悬浮球标题：`自动填写` / `自动\n填写` → `知遥助手` / `知遥\n助手`
- 状态前缀：`操作：` → `知遥：`；`待执行` → `就绪`
- 初始提示：`知遥：点按开始·可拖动·长按隐藏`
- 日志前缀：`[JBAutoFill] %@` → `[知遥] %@`
- 自述日志：`知遥助手 v1.1.0 已加载：56pt 悬浮球；点按开始自动填写邀请码并连接 VPN（仅供学习）`
- 动态类名：`JBAutoFillTarget_` / `JBAutoFillPointer_` → `ZhiYaoToolTarget_` / `ZhiYaoToolPointer_`
- 内部识别标识：`SLAF_floating_ball` / `SLAF_status` / `SLAF_` → `ZY_floating_ball` / `ZY_status` / `ZY_`
- 功能保持：自动填邀请码（`88888888`）、OCR 关闭「恢复上架」公告、点击连接 VPN 的检测关键词全部原样保留。

### 2. 重置插件.dylib（内部 LibXinJi / JiangHutool → ZhiYaoUI / ZhiYaoTools，知遥工具）

- 悬浮球：原下载 `api.isilo.cn` 图标、空标题 → 标题文字「知遥」，图标地址改为 `file:///dev/null`（不再联网）；配色改为蓝底白字
- 确认弹窗：标题 `Hello,Liella!` → `知遥工具`；正文去掉 `YUAN.ISILO.CN/APPSTORE`，改为 `知遥工具`
- 成功提示：`知遥：重置成功，请重新打开APP`
- 内部类名/符号：`JiangHutool` → `ZhiYaoTools`、`jianghu` → `zhiyao`、`LibXinJi` → `ZhiYaoUI`，并清理源码路径中的原作者信息
- 功能保持：清空 NSUserDefaults / Preferences plist / Caches / Documents / Library / Keychain，生成新 UUID 写入 `~/Documents/KKQQ.plist`，Hook `advertisingIdentifier` 与 `identifierForVendor` 返回该 UUID。

## 签名与使用

- `dist/invite.dylib`、`dist/reset.dylib` 为改好的未签名二进制；
- GitHub Actions 在 macOS 上执行 `codesign --remove-signature` + `codesign --force --sign -` 做 ad-hoc 重签，Release 产物为 `zhiyao_signed_dylibs.zip`；
- 注入机器上把重签后的 `invite.dylib` 改回 `闪连自动填写邀请码.dylib`、`reset.dylib` 改回 `重置插件.dylib`，替换 IPA 内 `Payload/Runner.app/Frameworks/` 下的同名文件即可（本包的注入加载命令在 `AppAuth.framework` 中）。

## 免责声明

仅供学习交流，请在 24 小时内删除；请勿用于任何商业用途或违反相关服务条款的行为。
