# 淘宝商家屏蔽器（TaobaoBlocker）— 架构设计与 Codex 任务书

> 目标：在手机上**永久屏蔽指定淘宝商家**，让你"再也看不见"被拉黑的店铺/商品，
> 尽量抵消"拉黑后算法/广告又把它推回眼前"的体验。

---

## 0. 必须先认清的现实（不要跳过）

1. **手机原生 App 没有"插件"机制。** 浏览器可以装扩展，淘宝 App 不行。
   所以严格说做不到"给淘宝插一个插件"，只能从**外部干预**它的界面。

2. **客户端无法真正阻止算法生成推荐。** 推荐 / 广告算法跑在阿里的服务器上，
   你删不掉、改不动它的数据。客户端能做的本质只有一件事：
   **在内容已经被推到屏幕上之后，把它拦截 / 遮挡 / 折叠掉**，做到"我永远看不见"。
   这与"它永远不生成"原理不同，但对用户的体感接近。

3. **淘宝没有可用的公开 API。** 淘宝开放平台 / 淘宝客（TBK）是给商家和推广联盟用的
   （商品搜索、带货推广），需要 appkey 审核，且**不提供"控制个人推荐流 / 拉黑商家"
   这类消费者能力**。因此对本需求等于无 API 可用。

4. **平台与账号风险。** 本工具属于"以非预期方式使用淘宝 App"。
   采用无障碍方案（不修改 App 进程、不抓包）风险最小，但仍属灰色地带，
   仅限个人防御性用途，请自行评估。

---

## 1. 技术路线对比与选型

| 路线 | 平台 | 需 root/越狱 | 能力 | 脆弱性 | 选用 |
|---|---|---|---|---|---|
| **无障碍服务 AccessibilityService** | Android | 否 | 读屏幕文字→命中黑名单→悬浮窗遮挡/自动跳过 | 中（淘宝改版可能失效） | ✅ **主线** |
| Xposed / LSPosed 模块 | Android | **是（root）** | hook 淘宝进程，从数据层过滤，最干净 | 高（封号风险、刷机门槛） | ⛔ 不做 |
| 本地 VPN / 抓包过滤 | Android/iOS | 否 | 拦截网络流量过滤 | **基本不可行**：证书绑定+加密 | ⛔ 不做 |
| 浏览器扩展 | 手机浏览器版淘宝 | 否 | 类桌面插件 | 用 App 就失效 | ⛔ 不做 |
| iOS 方案 | iOS | **是（越狱）** | 沙盒极严，几乎无解 | 极高 | ⛔ 不做 |

**最终选型：Android + 无障碍服务（AccessibilityService）。**
理由：唯一"不必 root、普通用户可安装、风险最低"的现实方案。
代价是淘宝 UI 改版时需要更新适配规则——因此规则必须**可配置**，不能写死。

> iOS 直接放弃（除非越狱）。本文档只覆盖 Android。

---

## 2. 核心工作原理（一句话）

> 无障碍服务监听淘宝界面变化 → 遍历控件树读取**店铺名 / 商品标题**文字
> → 用匹配引擎比对本地黑名单 → 命中则在该条目的屏幕坐标上**盖一层遮罩**
> （或自动上滑跳过），用户看不到被拉黑的商家。

---

## 3. 系统架构

```
┌──────────────────────────────────────────────────────────────┐
│  TaobaoBlocker（独立 Android App，Kotlin + Jetpack Compose）   │
├──────────────────────────────────────────────────────────────┤
│  ① UI 层（管理界面）                                            │
│     - 黑名单列表：查看 / 搜索 / 增删                            │
│     - 手动添加：店铺名 / 关键词 / 正则                          │
│     - 导入 / 导出（JSON 文件）                                  │
│     - 引导用户开启「无障碍」「悬浮窗」权限                       │
│                                                                │
│  ② BlockerAccessibilityService（无障碍服务）                   │
│     - 仅在 packageName == "com.taobao.taobao" 时工作           │
│     - 监听 TYPE_WINDOW_CONTENT_CHANGED / SCROLLED              │
│     - 遍历 AccessibilityNodeInfo 树，提取文本与坐标            │
│     - 调 MatchEngine 判定命中 → 通知 OverlayManager            │
│                                                                │
│  ③ MatchEngine（匹配引擎）                                      │
│     - 精确匹配（店铺名 / shopId）                              │
│     - 模糊匹配（去空格/标点、繁简、emoji 归一化）              │
│     - 关键词 + 正则                                            │
│     - 防改名：优先用稳定 shopId（见 §6）                       │
│                                                                │
│  ④ OverlayManager（悬浮窗遮挡）                                 │
│     - TYPE_ACCESSIBILITY_OVERLAY（Android 12+）或              │
│       SYSTEM_ALERT_WINDOW 悬浮窗                               │
│     - 按命中节点 getBoundsInScreen() 坐标盖不透明遮罩          │
│       + "🛇 已屏蔽该商家" 文案                                  │
│     - 可选模式：自动 performAction(SCROLL_FORWARD) 跳过        │
│                                                                │
│  ⑤ Repository + Room DB（本地持久化）                          │
│     - blocked_shops 表                                         │
│     - WorkManager 定期自动备份到本地文件                       │
│                                                                │
│  ⑥ RuleConfig（适配规则，可远程/本地更新）                     │
│     - 哪些 viewId / 文案模式代表"店铺名""商品卡片"             │
│     - 淘宝改版时只改这份配置，不动代码                          │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. 技术栈

- 语言：**Kotlin**
- UI：**Jetpack Compose** + Material 3
- 后台：**AccessibilityService API**
- 悬浮窗：**WindowManager**（`TYPE_ACCESSIBILITY_OVERLAY` 优先，回退 `TYPE_APPLICATION_OVERLAY`）
- 存储：**Room**
- 异步：Kotlin Coroutines + Flow
- 备份任务：WorkManager
- 最低 SDK：API 26（Android 8.0）；目标 API：最新稳定版

---

## 5. 数据模型

```kotlin
@Entity(tableName = "blocked_shops")
data class BlockedShop(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val shopName: String,        // 显示名（用户可读）
    val shopId: String? = null,  // 稳定标识，优先用它防改名（见 §6）
    val keywordRegex: String? = null, // 可选：关键词 / 正则
    val matchType: MatchType = MatchType.EXACT,
    val enabled: Boolean = true,
    val hitCount: Int = 0,       // 命中次数，统计用
    val createdAt: Long = System.currentTimeMillis()
)

enum class MatchType { EXACT, FUZZY, KEYWORD, REGEX, SHOP_ID }
```

匹配判定接口：

```kotlin
interface MatchEngine {
    /** 返回命中的 BlockedShop，未命中返回 null */
    fun match(text: String, shopId: String?): BlockedShop?
}
```

---

## 6. 关键难点：防止商家"改名绕过"（最重要）

光靠店铺名屏蔽，商家换个名字就绕过了——这恰恰违背"永久拉黑"的初衷。
**真正接近"永久"的关键是抓到店铺的稳定标识（shopId / 店铺 URL）。**

- 让 Codex 在 M1 阶段**重点调研淘宝控件树**：在店铺页 / 商品详情页 / 搜索结果卡片里，
  `AccessibilityNodeInfo` 是否能拿到稳定 ID（如点击跳转链接里的 `shop_id` / `sellerId`）。
- 若能拿到 → 黑名单以 `shopId` 为主键，店名仅作展示，改名也屏蔽。
- 若拿不到 → 退化为"店名 + 关键词模糊匹配"，并在 UI 明确告知用户局限性。

---

## 7. 关键实现要点（交给 Codex 的硬约束）

1. **只在淘宝前台时工作**：`event.packageName == "com.taobao.taobao"`（含极速版包名需调研），
   其他 App 一律不处理，降低开销与误伤。
2. **节点遍历**：递归读取 `text` 与 `contentDescription`，记录 `getBoundsInScreen()` 坐标。
   注意 RecyclerView 滚动复用，需在 SCROLLED 事件重算遮罩位置。
3. **遮挡实现**：优先 `TYPE_ACCESSIBILITY_OVERLAY`（Android 12+ 稳定、随无障碍生命周期）；
   低版本回退 `TYPE_APPLICATION_OVERLAY` 并申请悬浮窗权限。
4. **两种屏蔽模式**（用户可选）：
   - **遮罩模式**：盖一层灰底 + "已屏蔽该商家"，留个"临时查看"小按钮。
   - **跳过模式**：检测到命中卡片在视口内，自动 `SCROLL_FORWARD` 划过去。
5. **适配规则配置化**：店铺名 viewId、卡片容器特征等放进 `RuleConfig`（JSON），
   支持 App 内更新，避免淘宝改版后必须重新发版。
6. **性能**：节点遍历加防抖（debounce 200~300ms），避免 ANR / 耗电。
7. **隐私**：所有数据**仅存本地**，不上传任何服务器；读屏内容用完即弃，不做持久化日志。
8. **权限引导**：首次启动用清晰的图文引导用户开启「无障碍」「悬浮窗」权限，
   并说明用途（监管/合规友好）。

---

## 8. AndroidManifest 关键配置（示例）

```xml
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>

<service
    android:name=".service.BlockerAccessibilityService"
    android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
    android:exported="false">
    <intent-filter>
        <action android:name="android.accessibilityservice.AccessibilityService"/>
    </intent-filter>
    <meta-data
        android:name="android.accessibilityservice"
        android:resource="@xml/accessibility_service_config"/>
</service>
```

`res/xml/accessibility_service_config.xml`：

```xml
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:accessibilityEventTypes="typeWindowContentChanged|typeWindowStateChanged|typeViewScrolled"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:canRetrieveWindowContent="true"
    android:notificationTimeout="100"
    android:packageNames="com.taobao.taobao"
    android:canPerformGestures="true"/>
```

---

## 9. 模块 / 文件骨架建议

```
app/src/main/java/com/example/tbblocker/
├── MainActivity.kt
├── ui/
│   ├── BlocklistScreen.kt        # 黑名单管理界面（Compose）
│   ├── AddShopScreen.kt          # 添加店铺/关键词
│   └── PermissionGuideScreen.kt  # 权限引导
├── service/
│   ├── BlockerAccessibilityService.kt
│   └── OverlayManager.kt
├── match/
│   ├── MatchEngine.kt
│   └── DefaultMatchEngine.kt
├── data/
│   ├── BlockedShop.kt
│   ├── BlockedShopDao.kt
│   ├── AppDatabase.kt
│   └── BlockRepository.kt
├── config/
│   └── RuleConfig.kt             # 可配置的淘宝控件适配规则
└── backup/
    └── BackupWorker.kt           # WorkManager 定期备份
```

---

## 10. 开发里程碑（给 Codex 的执行顺序）

- **M0 项目初始化**：Gradle + Compose + Room + 上述目录骨架，能编译运行空壳。
- **M1 可行性验证（最关键）**：跑通无障碍服务，在淘宝页面把所有节点的
  `text / contentDescription / bounds / 可能的 shopId` 打到 Logcat，
  **确认能否稳定抓到店铺名与稳定 ID**。这一步决定整个方案成败，必须先做。
- **M2 数据与 UI**：Room 黑名单 + 管理界面（增删查、导入导出）。
- **M3 匹配 + 遮挡**：MatchEngine（精确/模糊/关键词/正则）+ OverlayManager 悬浮窗遮罩。
- **M4 防改名与健壮性**：shopId 抓取与主键化、跳过模式、适配规则配置化、性能防抖、权限引导。
- **M5 打磨**：备份恢复、命中统计、异常兜底、淘宝改版回归测试。

---

## 11. 验收标准

1. 开启无障碍后，浏览淘宝首页 / 搜索结果 / 推荐流时，黑名单内商家的卡片被遮挡或自动跳过。
2. 商家改名后（若 M1 验证 shopId 可用）仍被屏蔽。
3. 关闭服务或退出淘宝，淘宝恢复正常显示，无残留遮罩。
4. 全程无数据上传，黑名单仅存本地且可导入导出。
5. 淘宝常见页面下不卡顿、不 ANR。

---

## 12. 已知局限（务必向用户如实说明）

- 只屏蔽"显示层"，无法阻止算法在服务器侧继续推荐——你只是看不到了。
- 依赖淘宝 UI 结构，**淘宝改版后可能短暂失效**，需更新适配规则。
- 仅 Android；iOS 不支持。
- 存在账号 / 合规灰色地带，仅限个人使用。
- 若淘宝节点拿不到稳定 shopId，"永久"会退化为"按名字屏蔽"，改名可绕过。
