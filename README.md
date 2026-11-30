# 记账小助手 (WalletKeep)

一款完全离线的 Android 个人收支记账应用，用于演示 Android 三类本地数据持久化技术：**SQLite 关系型数据库**、**应用私有目录文件存储** 与 **SharedPreferences 简单存储**。

> 课程设计规格与实施计划见 [`docs/superpowers/`](docs/superpowers/)。

## 功能预览

| 首页看板 | 收支统计 | 预算与备份 |
|---|---|---|
| ![首页](docs/images/home.png) | ![统计](docs/images/stats.png) | ![设置](docs/images/settings.png) |

## 功能特性

- **首页看板**：月度支出 / 收入 / 结余、预算进度条（正常 / 80% 预警 / 超支三态）、最近 15 笔账单、快捷入口。
- **记一笔**：支出 / 收入切换、分类网格选择、金额校验、日期选择、备注、票据图片附件（私有目录存储、缩略图、大图预览）。
- **自定义分类**：新增自定义分类，长按删除（系统默认分类与已被账单引用的分类受保护）。
- **账单明细**：备注 / 分类关键词实时搜索（自动转义 `LIKE` 通配符），月份 / 收支类型 / 分类三维筛选，筛选结果汇总，点击编辑、长按删除。
- **收支统计**：按月切换、支出 / 收入构成切换、预算使用率、自定义 `Canvas` 图表（100% 堆叠条 + 横向对比条）、分类排行。
- **数据备份**：导出全部账单为 CSV（同时快照票据图片）、选择备份恢复（覆盖 / 增量去重两种模式）、CSV 内容预览。
- **偏好设置**：月度预算、超支预警开关、币种（¥ / $ / €）、深色夜间模式。
- **首次启动引导**：可一键生成 10 笔演示账单，快速体验统计与导出功能。

## 技术栈

| 项 | 版本 / 说明 |
|---|---|
| 语言 | Java 8（源码兼容 Android API 17+） |
| UI | 传统 Android XML View：`ListView` / `GridView` / `ScrollView` + `BaseAdapter` + 自定义 `Canvas` View |
| 构建 | Gradle **5.6.4**（Wrapper）+ Android Gradle Plugin **3.6.3** |
| JDK | **JDK 8** |
| SDK | compileSdk **29** / buildTools **28.0.3** / targetSdk **29** / minSdk **17** |
| 依赖 | `androidx.appcompat:1.0.2`、`androidx.constraintlayout:1.1.3`、JUnit `4.12`、Espresso `3.2.0` |
| 主题 | `Theme.AppCompat.DayNight.DarkActionBar`，light / dark 两套配色 |

无网络库、无运行时存储权限，所有数据保存在应用私有目录。

## 项目结构

```text
app/src/main/java/com/example/walletkeep_demo/
├── model/          Category / Bill / CategoryStat 实体
├── db/             AccountBookDbHelper / CategoryDao / BillDao
├── storage/        CsvCodec / FileStorageManager / PrefsManager
├── ui/adapter/     BillListAdapter / CategoryGridAdapter / CategoryStatAdapter
├── ui/view/        CategoryChartView（自定义 2D 图表）
├── util/           DateAmountUtils / UiUtils / StringUtils / BackupTaskRunner
├── MainActivity              首页看板
├── AddEditBillActivity       记一笔 / 编辑 / 票据附件 / 分类管理
├── BillListActivity          明细筛选与搜索
├── StatsActivity             月度统计与图表
├── SettingsActivity          预算、备份恢复与系统设置
└── WalletKeepApp             Application 入口（应用主题）
```

## 本地持久化设计

### 1. SQLite（`account_book.db`，Version 2）

```sql
CREATE TABLE category (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    type INTEGER NOT NULL,        -- 0 支出, 1 收入
    icon TEXT,
    is_default INTEGER DEFAULT 0  -- 1 系统预置, 0 用户自定义
);

CREATE TABLE bill (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    amount_cents INTEGER NOT NULL, -- 金额，单位：分
    type INTEGER NOT NULL,
    category_id INTEGER NOT NULL,
    note TEXT,
    bill_date TEXT NOT NULL,      -- yyyy-MM-dd
    receipt_path TEXT,            -- 私有目录图片路径
    created_at TEXT NOT NULL,
    FOREIGN KEY(category_id) REFERENCES category(id)
);
```

- 首次建库自动预置 8 个支出分类与 6 个收入分类。
- 开启外键约束；导入 CSV 使用数据库事务，失败自动回滚。
- 支持多条件筛选、按月聚合、按分类分组统计占比。
- 金额以整数“分”存储，避免浮点累计误差；数据库版本为 2，v1 → v2 升级时自动把旧的 `amount` 浮点列迁移为 `amount_cents`，保留全部历史数据，并禁止破坏性降级。
- 首页、账单明细、统计页的数据库查询在后台线程执行，结果通过令牌校验在主线程安全刷新 UI。

### 2. 文件存储（`context.getFilesDir()`）

- `files/exports/bill_backup_<时间戳>.csv`：CSV 账单备份，遵循 RFC 4180 转义。
- `files/exports/receipts_<时间戳>/`：导出时同步快照的票据图片。
- `files/receipts/IMG_<时间戳>.jpg`：记账时选择的票据图片。
- CSV 导入支持覆盖恢复与增量去重追加，可自动按文件名与内容比对还原丢失的票据图片。

### 3. SharedPreferences（`app_settings`）

| Key | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `monthly_budget_cents` | `long` | `300000` | 月度预算（以“分”存储避免浮点误差） |
| `default_currency` | `String` | `¥` | 默认币种符号 |
| `theme_mode` | `String` | `light` | `light` / `dark` |
| `reminder_enabled` | `boolean` | `true` | 预算 80% / 100% 预警 |
| `first_launch` | `boolean` | `true` | 首次启动引导标记 |

## 快速开始

### 环境要求

- Windows / macOS / Linux
- JDK 8（如 Android Studio 内置 JRE）
- Android SDK：platform **android-29**、build-tools **28.0.3**
- 任意 Android 4.2+（API 17）设备或模拟器

### Android Studio

1. 用 Android Studio 打开项目根目录并等待 Gradle Sync。
2. 确认 `local.properties` 中的 `sdk.dir` 指向本机 SDK（Android Studio 会自动生成）。
3. 选择设备 / 模拟器，点击 Run。

### 命令行构建

```powershell
# PowerShell（JDK 8 路径按本机修改）
$env:JAVA_HOME="D:\android-studio-ide\jre"
cd WalletKeep_demo

# 构建 Debug APK
.\gradlew.bat assembleDebug
```

APK 输出：`app/build/outputs/apk/debug/app-debug.apk`

### 安装并启动

```powershell
adb install -r app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n com.example.walletkeep_demo/.MainActivity
```

首次启动会询问是否生成演示数据，选择“生成演示数据”即可看到完整图表与列表效果。

## 运行测试

```powershell
# 纯 JVM 单元测试（CSV 编解码、日期金额、预算精度、Unicode 码点截取）
.\gradlew.bat testDebugUnitTest

# 设备端隔离回归测试（需要已连接的模拟器 / 真机）
.\gradlew.bat connectedDebugAndroidTest
```

当前单元测试共 21 个用例，覆盖 CSV 转义 / 解析异常 / 表头校验 / 资源上限、月份滚动、金额校验与上限、预算 80% / 100% 边界、浮点精度与 emoji 码点截取。设备端另有 11 个隔离回归测试，覆盖 v1 → v2 金额迁移、CSV 覆盖恢复保护、重复账单补回、票据路径越界防护、同秒备份唯一性、LIKE 通配符转义等。

## 使用说明

1. **记一笔**：首页右下角 `+` 或“记一笔”，选择支出 / 收入与分类，输入金额（必填且 > 0），可修改日期、填写备注、选择票据图片。
2. **自定义分类**：记账页点击“+ 新增分类”；长按自定义分类可删除（有账单引用时会拒绝）。
3. **查账单**：首页“账单明细”或“查看全部”，支持关键词搜索与月份 / 类型 / 分类组合筛选。
4. **看统计**：首页“收支统计”，切换月份与支出 / 收入构成，查看图表与分类排行。
5. **备份恢复**：设置页“导出全部账单为 CSV 文件”，之后可“从 CSV 备份文件恢复账单”，支持覆盖或增量去重；也可预览 CSV 原文。
6. **偏好设置**：设置页可修改月度预算、预警开关、币种与深色模式。

### 数据存放位置（应用私有目录）

```text
/data/user/0/com.example.walletkeep_demo/
├── databases/account_book.db
├── files/exports/            # CSV 备份与票据快照
├── files/receipts/           # 票据图片
└── shared_prefs/app_settings.xml
```

无需存储权限，卸载应用即清除全部数据。

## 数据安全与边界处理

- **金额范围**：单笔金额限制在 `0.01 ~ 999,999,999.99`，CSV 解析与 DAO 写入双重校验，避免 `toCents` 饱和及 SQLite `SUM` 64 位整数溢出。
- **票据路径**：导入、导出与删除前都会做 canonical path 校验，只允许操作 `files/receipts/` 内的文件，防止恶意备份读取或删除数据库与偏好设置；删除账单前检查票据引用计数，避免误删共享票据。
- **CSV 限制**：备份文件最大 10 MB、最多 50,000 行、单字段最多 10,000 字符；表头列顺序严格校验。
- **原子备份**：先写 `.tmp` 并 `fsync`，全部票据复制完成后再重命名为正式文件；文件名精确到毫秒并带冲突后缀。
- **任务串行化**：导出、导入、预览、清空、生成演示数据共享进程级单线程队列与 busy 标记，屏幕旋转不会产生并发写库/清空。
- **图片附件**：单张最大 25 MB，30 秒超时看门狗；ContentResolver 的 `SecurityException` 会转换为可展示错误。
- **异常兜底**：首页/列表/统计的后台查询与编辑页数据库操作均捕获 `RuntimeException`，失败时提示而不是崩溃进程。

## License

本项目为课程设计演示项目，仅用于学习与交流。
