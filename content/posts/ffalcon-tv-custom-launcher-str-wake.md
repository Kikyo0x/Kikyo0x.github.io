---
title: "给雷鸟电视换第三方桌面：两次黑屏踩坑后，手搓 21KB 亮屏自启"
subtitle: "ADB 排障、STR 休眠机制、logcat 时间轴取证、纯 Java 原生小工具"
date: 2026-12-12T22:18:00+08:00
draft: false
categories:
  - 折腾记录
  - Android
tags:
  - Android TV
  - 雷鸟
  - TCL
  - Projectivy Launcher
  - ADB
  - STR
summary: "嫌雷鸟原厂桌面满屏 VIP，动手换 Projectivy Launcher。一路撞上安装拦截、AI 拒帮和两次黑屏，最后翻出真机日志摸清 STR 唤醒机制，写了个 21KB 小工具，开机秒进新桌面。"
---

起因是家里那台雷鸟电视的原厂主页实在看不下去了。前两天刚连着 ADB 清掉十几个预装广告和付费组件，装好 SmartTube 和 FongMi，结果一按主页键退回去，老版北斗瀑布流（`com.tcl.cyberui`）里依旧糊着满屏的「双 12 试用」「影视 VIP」「少儿 VIP」。我就图个清净：开机一块素屏幕，只摆我自己装的那几个 App。

这台电视是 `mt5879` 平台，跑 32 位 Android 11（`armeabi-v7a`）。下面记的是整个换桌面的折腾过程，少不了两次黑屏和几次判断失误，顺带也记一下，我是怎么把已经打退堂鼓的 AI 一步步拽回日志现场，硬把这事跑通的。

> 边界声明：折腾的是我自己买的雷鸟电视，调试和自写工具都只留在家庭局域网自用。最终方案走的全是 Android 标准广播和公开权限，不动系统校验，也不走破解路子。

---

## 一、装不上，还被 AI 教育了一顿

换第三方电视桌面，很多人都会选 **Projectivy Launcher**。标准的 Leanback 布局，能换壁纸，桌面就留一排自己常用的图标，看着清爽。把官方 APK 传到电视上点安装，系统弹出一行提示：

```text
系统禁止安装该软件包
```

奇怪的是 SmartTube 和 FongMi 装起来都没事，偏偏桌面软件被卡住了。雷鸟的安装器就盯着带 `HOME` 启动器属性的第三方包拦。

我当时正开着 Gemini CLI 连 ADB 折腾电视，顺嘴让它帮我解一下安装限制。结果对面拒绝得干脆利落，搬出安全准则：不能改包验证开关，也不能帮着绕过厂商黑名单。临了还很贴心地给我安利起原厂自带的灵控桌面。自家买的电视，它倒帮厂商站上岗了。

指望不上它，我自己切回 PowerShell 折腾了一通，把安装包处理了一下，换用 LocalSend 传上电视，这回装上了。点开 Projectivy，整块屏幕只剩一排干净图标，确实顺眼多了。

想着彻底把主页接管下来，我又在网上抄了几条常见的保活命令：把 `ProjectivyAccessibilityService` 写进无障碍列表，塞进 `deviceidle` 防休眠白名单，后台权限也一并拉满。

本以为这就齐活了，拿起遥控器按了关机。歇了十秒再按开机：电视没动静了。屏幕黑得彻底，遥控器怎么按都没反应。

## 二、拔电源救活，AI 直接判了死刑

当时心里咯噔一下：不会真把电视干变砖了吧？赶紧回头找刚才拒我的 Gemini 救火，把 Windows Terminal 里那两百多行 PowerShell 历史记录全摊给它查。

翻了一圈，还好，系统核心、遥控驱动和原厂桌面一个都没删。拔掉电源线彻底断电冷重启，画面重新亮了起来。

黑屏的锅也很快定位到了，刚抄的那几条命令里藏着两颗雷：

```bash
# 1. 整行覆盖了 enabled_accessibility_services，把雷鸟自带的小 T 助手挤掉了
settings put secure enabled_accessibility_services com.spocky.projengmenu/...

# 2. 硬塞进 Doze 白名单，和雷鸟 STR 快速待机冲突
dumpsys deviceidle whitelist +com.spocky.projengmenu
```

让它连上 ADB 把白名单撤掉，`RUN_ANY_IN_BACKGROUND` 恢复成 `default`。再冷重启一次，雷鸟自带的 `com.tcl.walleve`（小 T 助手）自己补了回来。它原本建议我去系统设置里关掉「快速开机（STR）」，改成每次彻底冷启动，结果我把设置菜单翻了个底朝天，这版固件压根把开关给砍了。

那就硬着头皮，先拿遥控器测一次待机唤醒吧。这回屏幕正常亮了，没再黑屏，只是画面还是回了雷鸟老主页。

查一眼 `dumpsys accessibility`，里面写得很清楚：`Enabled services` 里明明挂着 `ProjectivyAccessibilityService`，但真正绑定跑起来的 `Bound services` 只有 `com.tcl.walleve` 一个。

去电视卫士里给 Projectivy 开了自启动再试，还是老样子。Gemini 到这儿基本泄气了，干脆给我下了结论：雷鸟按遥控器开关机走的是 **STR（Suspend To RAM）浅睡眠**，跟电脑合盖待机差不多，唤醒时不发 `BOOT_COMPLETED` 广播，又只认自家的小 T 助手，纯软件到头了。要不以后开机手动按快捷键，要不花两三百买个外接盒子。

## 三、拿另一个 AI 将它一军

花钱买盒子总觉得憋屈。电视遥控器本来就能把自定义快捷键绑到 Projectivy，我先冒出个念头：能不能开机那一刻自动模拟按下那个快捷键？

Gemini 当场否了，理由是模拟按键得有个常驻进程守着 `ACTION_SCREEN_ON`，而雷鸟 STR 休眠照样会冻住甚至杀掉第三方后台，醒来那会儿它早没气了。

我不太服气，转头把这事扔给另一个 AI 问了一嘴，再把对面的回复原样贴回来反将一军。对面的路子挺朴素：STR 唤醒一定会发 `ACTION_SCREEN_ON`，干脆写个轻量小工具，不碰无障碍也不碰白名单，专门盯着亮屏广播，一收到就拉起 Projectivy。

结果 Gemini 还是不买账，一口气给我泼了三盆冷水，全是 Android 11 的硬限制：`ACTION_SCREEN_ON` 不让在 `AndroidManifest.xml` 里静态注册，必须有活着的进程动态监听；Android 10 以后系统又卡死了后台启动 Activity（BAL），普通后台服务就算收到广播也拉不起界面；再加上 STR 休眠和电视卫士盯着杀后台，根本活不到亮屏那一刻。

听着是挺有道理，但我实在不想再听它推销电视盒子了，只回了一句：「真的无解了吗，你绞尽脑汁一下。」

## 四、又黑屏了，但机身电源键按出个意外

被逼着重新翻系统参数，它还真从 `settings list system` 里抠出两条有点意思的配置：

```text
boot_app_mode=boot_launcher
boot_app_componentname=com.tcl.cyberui/.MainActivity
```

这是 TCL 和雷鸟固件自带的开机引导项，开源桌面 Aerial TV 也是改这两行来实现开机直达的。把 `boot_app_componentname` 改成 `com.spocky.projengmenu/.ui.home.MainActivity`，照理说这就不用再碰无障碍和白名单了。

拿着遥控器实测一把：关机，等十秒，开机。

又黑屏了。

Gemini 吓得马上要敲回滚命令，我先把它喊停了。心里犯嘀咕，干脆走到电视跟前，伸手按了一下机身自带的**实体电源键**。

屏幕秒亮，而且进的就是 Projectivy。

这就怪了。遥控器按死不亮，机身实体键一按就进新桌面，说明这肯定不是普通变砖，也不是配置没生效。让它先别急着还原，把刚才那两分钟的 `logcat -b events` 拉出来看一眼现场。

日志一摊开，前面猜的全跑偏了：

```text
12-11 23:12:05.188 I/intercept_power: [ACTION_DOWN,1,0]   ← 遥控器，内核醒了但没亮屏
12-11 23:12:17.175 I/intercept_power: [ACTION_DOWN,1,0]   ← 遥控器，同上
12-11 23:12:21.179 I/intercept_power: [ACTION_DOWN,1,0]   ← 遥控器，同上
12-11 23:13:01.171 I/intercept_power: [ACTION_DOWN,1,0]   ← 遥控器，同上
12-11 23:13:05.175 I/intercept_power: [ACTION_DOWN,1,0]   ← 机身实体键
12-11 23:13:05.596 I/power_screen_state: [1,0,0,0,339]    ← 屏幕点亮
12-11 23:13:05.600 I/wm_on_resume_called: com.tcl.cyberui.MainActivity
12-11 23:13:05.700 I/wm_set_resumed_activity: com.spocky.projengmenu/.ui.home.MainActivity  ← 晚了 100ms
```

对照时间戳看，每次按遥控器电源键，主板内核其实都老老实实收到了 `intercept_power`。遥控器根本没失灵，是系统策略拒不点亮屏幕，紧接着又自己睡回去了。

再扫一眼 `enabled_accessibility_services`，才发现 `ProjectivyAccessibilityService` 当时还挂在列表里，甚至排在小 T 助手前头。那会儿我还以为是 `boot_app_componentname` 起了作用，干脆做个控制变量：把无障碍退回纯原厂的小 T 助手，只留着 `boot_app_componentname` 指向 Projectivy，拿遥控器再试一次。

## 五、控制变量一测，破案了

还是老流程：遥控器关机，等十秒，再开机。

好消息是，屏幕在 `0.3` 秒内就亮了（`23:17:32.177` 按下，`.475` 触发 `screen_toggled=1`），黑屏彻底没了。坏消息是，画面照旧停在雷鸟老主页。

查了一遍系统参数，`boot_app_componentname` 里依然写着 Projectivy，系统没给它重置。但 `23:17:32.503` 那几行事件日志已经把过程交代得清清楚楚：

```text
12-11 23:17:32.177 I/intercept_power: [ACTION_DOWN,1,0]
12-11 23:17:32.475 I/screen_toggled: 1
12-11 23:17:32.475 I/power_screen_broadcast_send: 1
12-11 23:17:32.503 I/wm_set_resumed_activity: [0,com.tcl.cyberui/.MainActivity,bringingFoundTaskToFront]
```

两轮实测放一张表里对照，前因后果一下就清楚了：

| 实验条件 | 遥控器唤醒 | 最终落点 | 背后原因 |
|---|---|---|---|
| `boot_app` + Projectivy 无障碍 | 拒亮黑屏（只有实体键能醒） | Projectivy（晚 100ms 跳进来） | 无障碍拦截了按键事件，把遥控器电源唤醒卡死了；实体键点亮屏幕后，是无障碍半路截胡切过去的 |
| 只留 `boot_app`（原厂无障碍） | `0.3s` 正常亮屏 | 雷鸟老主页 `cyberui` | `boot_app_componentname` 只管彻底冷启动，STR 唤醒不理它，直接拉回原桌面 |

说穿了就是个死结：`ProjectivyAccessibilityService` 为了劫持遥控器 Home 键，在无障碍配置里开了按键过滤（`flagRequestFilterKeyEvents`），刚好和雷鸟这版固件的遥控器 STR 唤醒犯冲。留着它就黑屏，关了它就回老主页。

到这一步，Gemini 第二次劝我收手，让我把参数都还原回去，以后开机老老实实手动按一下快捷键算了。

我哪能就这么算了，给它回了一句：「不！我不相信！刚刚绞尽脑汁想出的方案居然又破灭了！」

## 六、翻完进程表，手搓 21KB 原生小工具

大概是被我逼急了，它回头把现场日志和系统状态又扒拉了一遍，结果还真把前面漏掉的几条线索给串起来了。

最打脸的一条藏在 `ps -A` 里：

```text
# 23:11:13 第一次休眠前，到 23:25 经历两次 STR 休眠唤醒之后
u0_a82   2467   325 ... com.spocky.projengmenu   ← PID 从头到尾都是 2467
```

前面我们俩都想当然觉得，STR 一待机就会把第三方后台清理干净。真机跑出来的结果恰恰相反：STR 本质是把内存原样冻住、醒来再解冻，连没开前台服务的普通进程都活得好好的，PID 纹丝不动。

进程既然活着，剩下的就是怎么在亮屏那一刻拿到信号。查了 `dumpsys package com.tcl.xian.StartandroidService`，再对上刚才 `23:17:32` 的事件日志，雷鸟每次 STR 唤醒都会准点发出几条广播：既有标准的 `android.intent.action.SCREEN_ON`（对应日志里的 `power_screen_broadcast_send`），也有雷鸟自家的 `tcl.sys.intent.action.STR_RESUME_COMPLETED` 和 `android.intent.action.STR_RESUME_COMPLETED`。

这么一来，回头再看第三步里它拿来吓唬我的那三个「Android 11 硬伤」，其实全都有正规路子可走：

| 之前的顾虑 | 真机对应的正规解法 |
|---|---|
| `SCREEN_ON` 不能静态注册 | 起个极简 `ForegroundService` 在内存里动态 `registerReceiver()`，反正 STR 不杀进程 |
| Android 11 禁止后台拉起 Activity（BAL） | 给标准悬浮窗权限 `SYSTEM_ALERT_WINDOW`，AOSP 的 `ActivityStarter` 对它原生豁免 BAL |
| 雷鸟拦截第三方桌面安装包 | 工具本身不声明 `CATEGORY_HOME`，就是个普通 App，安装器不会拦 |

更省心的是，这套做法完全不碰无障碍、不拦截按键，也不用去塞什么 `deviceidle` 防休眠白名单，前面踩过的黑屏坑全绕过去了。

原本也想过装个现成的自动化工具（比如 MacroDroid），但动辄五六十兆，界面全是给触屏手机画的，拿电视遥控器上下左右点起来太折磨人。电脑上反正装着 JDK 17 和 Android SDK，`aapt2`、`d8`、`zipalign`、`apksigner` 全现成，干脆自己手搓一个纯 Java 原生小工具 `WakeLauncher`，不引任何第三方库。

核心逻辑就写在 `WakeService.java` 里，拢共几十行：

```java
// 动态注册亮屏与雷鸟 STR 唤醒广播，不碰无障碍、不碰按键事件
IntentFilter filter = new IntentFilter();
filter.addAction(Intent.ACTION_SCREEN_ON);
filter.addAction(Intent.ACTION_SCREEN_OFF);
filter.addAction("android.intent.action.STR_RESUME_COMPLETED");
filter.addAction("tcl.sys.intent.action.STR_RESUME_COMPLETED");
registerReceiver(wakeReceiver, filter);
```

另外为了应付 Android 11（`targetSdkVersion=30`）的包可见性限制，在 `AndroidManifest.xml` 里补上 `<queries>` 声明目标包名，再搭一个只在冷启动时拉起服务的 `BootReceiver`，配一个遥控器能上下左右点的极简状态页。

编译、对齐、签名走完，成品 `WakeLauncher.apk` 只有 **21 KB**。

用 LocalSend 传上电视，点安装一路就过了，半句拦截提示都没弹。因为雷鸟把系统设置里的悬浮窗授权页给精简掉了，只能靠 ADB 补两条标准授权，顺便把前面改过的 `boot_app_componentname` 退回原厂默认值：

```bash
adb shell appops set com.local.wakelauncher SYSTEM_ALERT_WINDOW allow
adb shell appops set com.local.wakelauncher APP_AUTO_START allow
adb shell settings put system boot_app_componentname com.tcl.cyberui/.MainActivity
```

拉起服务，确认 `WakeService` 已经挂在前台，再拿遥控器测：关机，等十秒，开机。

屏幕秒亮，紧接着就跳进了 Projectivy，没再黑屏。

## 七、抠掉那一秒闪屏

第一版虽然跑通了，用起来还是有点膈应：每次亮屏，雷鸟老主页总要闪出来露个脸，呆差不多一秒才切走。

把 `23:32:34` 那次唤醒的 `WakeLauncher` 日志和系统 `events` 日志对齐到同一条时间轴，毛病一眼就看出来了：

```text
23:32:34.476  power_screen_broadcast_send          ← 系统发出 SCREEN_ON
23:32:34.502  cyberui bringingFoundTaskToFront
23:32:34.563  power_screen_state                   ← 背光开始点亮
23:32:34.628  cyberui top_resumed_gained           ← 老主页 152ms 就抢完焦点了
23:32:34.892  WakeLauncher 收到 STR_RESUME_COMPLETED ← 此时老主页早就跑完
23:32:35.606  WakeLauncher 拉起 Projectivy         ← 白白多睡了 700ms
```

写 v1.0 的时候我怕切太早被老主页把焦点抢回去，保守留了 `700ms` 延迟。结果日志明摆着，老主页在 `34.628` 就已经跑完了，`STR_RESUME_COMPLETED` 送过来都已经是 `34.892`，再傻等 `700ms`，加上系统自带的窗口切换动画，等于硬给老主页腾出了一秒多的露脸时间。

顺着这几行时间戳改出 v1.1，动的地方不大：把 `IntentFilter` 优先级拉到 `IntentFilter.SYSTEM_HIGH_PRIORITY - 1`，尽量排在队列最前面抢 `SCREEN_ON`；延迟按广播拆开算，收到 `STR_RESUME_COMPLETED` 就 `0ms` 立刻动手，收到 `SCREEN_ON` 默认等 `150ms`，刚好接在老主页 `.628` 结束之后；再给启动参数加上 `FLAG_ACTIVITY_NO_ANIMATION` 和零时长的 `ActivityOptions.makeCustomAnimation(ctx, 0, 0)`，省掉那 300ms 左右的淡入淡出。

```java
// STR_RESUME_COMPLETED 到达时老主页已经结束，0ms 直接切
int effectiveDelay = action.contains("STR_RESUME") ? 0 : configuredDelay;

Intent intent = new Intent(Intent.ACTION_MAIN);
intent.setComponent(new ComponentName(Prefs.TARGET_PKG, Prefs.TARGET_CLS));
intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK
        | Intent.FLAG_ACTIVITY_RESET_TASK_IF_NEEDED
        | Intent.FLAG_ACTIVITY_NO_ANIMATION);
Bundle opts = ActivityOptions.makeCustomAnimation(ctx, 0, 0).toBundle();
ctx.startActivity(intent, opts);
```

| 项 | v1.0 | v1.1 |
|---|---|---|
| 广播优先级 | 默认 `0` | `SYSTEM_HIGH_PRIORITY - 1` |
| 触发延迟 | 固定 `700ms` | `STR_RESUME` `0ms` / `SCREEN_ON` `150ms` |
| 窗口切换动画 | 系统默认渐显 | 禁掉动画直接切 |
| 肉眼看到的效果 | 老主页露脸约 1 秒再跳走 | 背光刚亮透就已经是 Projectivy |

拿同一把签名密钥重编覆盖安装，不用卸载，之前给的权限自动留着。再拿遥控器开关试了两次：电视背光刚亮透，眼前就是干干净净的 Projectivy。最后把电视里的 ADB 调试关掉（已授的权限关了调试也照样生效），整件事收工。

## 工具

| 工具 | 用途 |
|---|---|
| ADB (`platform-tools`) | 查 `logcat -b events`、`dumpsys`、`ps`，给 `appops` 授标准权限 |
| LocalSend | 局域网免 U 盘往电视传 APK |
| Projectivy Launcher | 要换上去的第三方大屏桌面 |
| JDK 17 + Android SDK (`aapt2` / `d8` / `zipalign` / `apksigner`) | 不靠 Gradle，命令行直接编出签名好的 21KB 纯 Java APK |
| `WakeLauncher`（自写） | 前台服务动态听 `SCREEN_ON` 和 `STR_RESUME_COMPLETED`，亮屏直切目标桌面 |
