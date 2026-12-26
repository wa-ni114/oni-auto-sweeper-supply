# 更好的自动化清扫器供货系统

**Better Auto-Sweeper Supply System**

一个《缺氧》（Oxygen Not Included）Mod，新增三个带天线的建筑：

- **需求扫描清扫器**（Demand-Scanning Auto-Sweeper）
- **转播需求装载器**（Demand Relay Loader）
- **分发需求固态筛选器**（Demand Distribution Solid Filter）

三个建筑的外观分别沿用原版自动清扫器、运输装载器和固态筛选器，右上角增加信号天线。它们把“附近建筑缺什么资源”通过私有频道转播给装载器，由装载器集中取货，再由筛选器按需求数量精确分流。

> 需要前置 Mod：**PLib**（创意工坊 ID：`1820831167`），用于 Mod 选项面板。
> 适配游戏构建版本：`744825`（U59）；支持本体和全部 DLC。

---

## 建筑与玩法

### 需求扫描清扫器

- 自动搬运碎片，搬运逻辑和原版自动清扫器相同。
- 清扫器空闲时扫描范围内建筑当前缺少的资源，并把“这一刻缺少的资源种类和数量”通过私有频道转播给同频道的转播需求装载器。
- 同频道装载器接单装货时亮黄灯；货物收齐、等待时间锁时亮红灯；已绑定且待命时亮绿灯。
- 每栋建筑的转播需求和时间锁互不影响，其他建筑仍可正常接单。
- 时间锁的额外余量可以在 PLib 的 Mod 选项里调整。

### 转播需求装载器

- 带天线的运输装载器，可以绑定多个清扫器频道。
- 接收同频道需求扫描清扫器的转播需求，按需求取货，并把收到的固体送上运输轨道。
- 装载器、筛选器的天线灯光跟随绑定的清扫器；绑定多个清扫器时按最高优先级显示。

#### 多个装载器绑定同一个清扫器

多个转播需求装载器绑定同一个清扫器时，会共同处理**同一份共享需求**，轮流负责供货：

1. 当前装载器 **1 秒内没有任何原版自动清扫器或小人接手取货差事**：取消它的取货请求，切换到下一个装载器。
2. 有人接手并正在取货/搬运时：保持当前装载器，不打断正在进行的取货。
3. 出现过接单或到货后：进入 **3 秒缓冲期**；每次新到货都会重置这 3 秒。
4. 连续 3 秒没有新的接单或到货：剩余订单交给下一个装载器。
5. 一整轮装载器都没有接单：原地停 **5 秒**，然后从第一个装载器重新开始。
6. 清扫器搬运时暂停轮换计时；时间锁的 5 秒空档期间不创建取货请求。
7. 已经到货的数量始终计入同一份共享进度，切换到下一个装载器后只取剩余数量，不会重新要一整份。
8. 同一建筑、同一频道缺多种资源时，这些需求作为同一批一起轮换。

### 分发需求固态筛选器

- 外观和结构沿用原版固态筛选器，隐藏元素筛选界面，改为绑定清扫器频道。
- 只读取绑定频道中、由本频道清扫器转播并由同频道装载器承载的转播需求；装载器从其他频道接到的需求不会计入。
- 进入筛选器的固体：
  - 属于本频道转播需求、且未超过剩余需求数量的部分 → **专用运输轨道**；
  - 超出需求数量的部分和其他固体 → **输出运输轨道**。
- 可拆分的超量固体（1 kg 单位）会拆出所需数量，剩余部分走输出运输轨道；不能拆分的整组会整体走输出运输轨道。
- 状态栏显示当前订单的订单量、已分流、待分流。
- 时间锁结束后若还有未分流完的资源，会弹出提醒。

### 时间锁

- 每个清扫器频道有自己的时间锁设置，侧屏在清扫器的“时间锁”页面。
- 转播需求装载器收齐这批物资后启动对应建筑的时间锁，同时亮红灯。
- 倒计时结束前，只有对应建筑不会重复接单；其他建筑不受影响。
- 清扫器搬运时暂停时间锁倒计时。
- 侧屏操作：
  - **刷新计算**：按当前绑定的最远距离重新计算推荐时间锁，并把完整推荐信息缓存在清扫器上；**不会修改当前时间锁**。
  - **时间锁**：应用最近一次“刷新计算”缓存下来的推荐值；没刷新过时不会改当前时间锁。
  - 推荐结果缓存会保留，关闭重开侧屏、切换选中建筑、存档读档后仍可显示完整信息。
  - 数字框、滑条和两侧 ±1/±10 按钮仍可手动调节时间锁。
  - 数字框会全选后直接输入覆盖；显示单位随游戏语言切换（英文 `s`，中文 `秒`）。
  - 鼠标移到“时间锁”或“刷新计算”按钮显示完整推荐明细；“时间锁”按钮额外提示点击应用；滑块悬浮提示说明倒计时触发条件和用途。

### 灯光

- 绿灯：已绑定且待命。
- 黄灯：已转播需求，等待装货。
- 红灯：货物已收齐，正在等待时间锁。
- 多种状态同时存在时，按 **黄 > 红 > 绿** 显示。
- 装载器和筛选器的灯光以绑定的清扫器为准：清扫器亮什么，它们就亮什么；绑定多个清扫器时取最高优先级。

### 重复需求提醒

全局适用于所有需求扫描清扫器：

- 某栋建筑的时间锁正常结束后，只标记“等待下一次正常扫描检查”；时间锁期间不持续监控。
- 在下一次正常空闲扫描时，记录一次该建筑当前的**整体剩余需求**（元素种类和数量）。
- 下一次时间锁结束后的扫描与上次记录完全一致（元素顺序无关，数量误差 0.5 kg 内视为相同）→ 连续次数 +1。
- 连续 **2 次**完全一致 → 弹出一次中性提醒，列出仍缺少的元素和数量。
- 同一条连续记录只提醒一次；剩余需求变化、消失、合同取消、建筑拆除、频道解绑或没有装载器绑定时会清空/重置。
- 例如 a、b 已送到、只剩 c：第一次扫描记录 `{c: 100kg}`，下一轮扫描仍完全相同就会提醒 c。
- 提醒文案：
  - 中文：`重复需求提醒` / `某某建筑 已连续 2 次缺少相同资源：... 请检查物资是否送达。`
  - 英文：`Repeated Demand Notice` / `... has been missing the same resources 2 times in a row: ... Check that supplies are reaching it.`

### 本地化

- 建筑名称、简介、效果、风味、侧屏、状态栏、通知和筛选器状态文字均支持英文和中文。
- 默认英文；游戏语言为中文时读取 `translations/zh.po`。
- 建筑名称、简介中的三个建筑名使用原版 `<link>` 链接格式，显示为可点击条目。
- 缺少某条翻译时自动回退英文。
- 以后要增加日语等其他语言，只需要在 `资源项目\translations\` 增加对应的 `<语言代码>.po` 文件，不需要改代码。

---

## 建造位置

- **需求扫描清扫器**：自动化分类，排在原版自动清扫器之后，科技跟随原版自动清扫器。
- **转播需求装载器**：运输分类，排在原版运输装载器之后，科技跟随原版运输装载器。
- **分发需求固态筛选器**：运输分类，排在原版固态筛选器之后，科技跟随原版固态筛选器。

新增建筑不替换、不修改原版建筑。

---

## 源码与目录

源码和资源都在 `本地mod` 文件夹里：

```text
本地mod\
├─ README.md                  ← 本说明
├─ LICENSE                    ← MIT 代码许可证
├─ NOTICE.md                  ← 素材与第三方说明
├─ .gitignore
├─ 代码项目\                  ← C# 源码、解决方案和打包脚本
└─ 资源项目\                  ← Mod 元数据、贴图、本地化
```

当前工程源码位置：

```text
E:\桌面\缺氧mod更好的自动化清扫器供货系统\本地mod
```

两边分工：

- **代码项目**：`.sln`、`.csproj`、C# 源码、开发说明、`.editorconfig`、`.gitignore`、`打包.ps1`、`导出GitHub.ps1`。编译时游戏 DLL 引用来自游戏安装目录，运行时不复制游戏 DLL。
- **资源项目**：
  - `mod.yaml`：Mod 标题、短简介、`staticID`
  - `mod_info.yaml`：支持的游戏构建、Mod 版本、API 版本
  - `preview.png`：创意工坊/Mod 列表封面
  - `dish.png`：三个建筑共用的天线贴图
  - `icon_sweeper.png`、`icon_loader.png`、`icon_filter.png`：建造菜单/科技树图标
  - `translations\zh.po`：中文翻译（当前约 46 条）
  - 可选目录：`anim\`、`fonts\`
  - 如果存在 `游戏资源\`，它只是从游戏提取的原始参考素材，不参与编译、不部署、不要上传。

> 你机器上的 `D:\Users\wani1\Documents\Klei\OxygenNotIncluded\mods\Dev\SupplyRequestRelay` 是**本地开发测试 Mod 的部署副本**，不是源码。源码以 `E:\桌面\缺氧mod更好的自动化清扫器供货系统\本地mod` 为准。

### 为什么 Mod 部署在 D 盘

Windows“文档”目录被重定向到 `D:\Users\wani1\Documents`，缺氧会把存档、日志和 Mod 放在“文档\Klei\OxygenNotIncluded”里。所以 D 盘那个目录是游戏用户数据，不是游戏安装目录。游戏本体仍在：

```text
F:\Program Files (x86)\Steam\steamapps\common\OxygenNotIncluded
```

---

## 编译和测试

### 使用 Visual Studio

1. 打开 `代码项目\SupplyRequestRelay.sln`。
2. 配置选择 `Debug`，平台 `Any CPU`。
3. 按 `Ctrl+Shift+B` 编译。
4. 编译成功后自动把 `SupplyRequestRelay.dll` 及资源复制到：
   `D:\Users\wani1\Documents\Klei\OxygenNotIncluded\mods\Dev\SupplyRequestRelay`
5. 启动缺氧，在 **Mods** 里启用“**更好的自动化清扫器供货系统**”，按提示重启游戏。

### 使用命令行

```powershell
dotnet build 'E:\桌面\缺氧mod更好的自动化清扫器供货系统\本地mod\代码项目\SupplyRequestRelay.sln' -c Debug
```

或者：

```powershell
& 'F:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\MSBuild.exe' 'E:\桌面\缺氧mod更好的自动化清扫器供货系统\本地mod\代码项目\SupplyRequestRelay.sln' /restore /p:Configuration=Debug
```

`SupplyRequestRelay.csproj` 会检查游戏程序集路径、PLib 路径和资源项目路径；如果游戏或 PLib 不在默认位置，可在 csproj 或命令行参数中覆盖 `GameDir`、`PLibPath`、`ModsDevDir`、`ModResourceDir`。

> 缺氧只在启动时加载 Mod 的 DLL。重新编译后需要重启游戏才会生效。

### 日志

- 游戏日志：`C:\Users\wani1\AppData\LocalLow\Klei\Oxygen Not Included\Player.log`
  - 搜索 `更好的自动化清扫器供货系统` 或 `[SupplyRequestRelay]`。
  - 中文文案加载成功时会看到类似 `[SupplyRequestRelay] Loaded building localization: zh.po (46 strings)` 的记录。
- 开发诊断日志：`mods\Dev\SupplyRequestRelay\SupplyRequestRelay_events.log`
  - 包含轮换、时间锁、筛选器诊断等开发日志；发布给玩家时可考虑用发布构建并排除诊断代码。

---

## 打包上传创意工坊

运行：

```powershell
& 'E:\桌面\缺氧mod更好的自动化清扫器供货系统\本地mod\代码项目\打包.ps1'
```

会生成：

```text
代码项目\发布\SupplyRequestRelay\        ← 创意工坊上传这个文件夹里的内容
代码项目\发布\SupplyRequestRelay.zip     ← 可直接发给别人
```

发布包包含：

- `SupplyRequestRelay.dll`（Release 构建）
- `mod.yaml`、`mod_info.yaml`、`preview.png`
- `dish.png`、`icon_sweeper.png`、`icon_loader.png`、`icon_filter.png`
- 存在时的 `translations\`、`anim\`、`fonts\`

不包含：

- 源码、`bin\`、`obj\`、`.vs\`
- `游戏资源\`
- 个人 `.docx`
- 诊断日志文件

---

## 开源许可证与素材

- **代码**：MIT 许可证，见 `LICENSE`。
- **游戏素材**：缺氧的建筑贴图、游戏 DLL、名称等归 Klei Entertainment 所有，不在 MIT 许可范围内。
- `资源项目\游戏资源\` 是从游戏提取的原始资源，**不要上传**；`.gitignore` 已排除。
- `preview.png`、`dish.png`、`icon_*.png` 中使用的游戏建筑贴图仅作为 Mod 展示/素材使用，不纳入 MIT 代码许可。

---

## 导出 GitHub 源码

如果不用 Git，可运行：

```powershell
& 'E:\桌面\缺氧mod更好的自动化清扫器供货系统\本地mod\代码项目\导出GitHub.ps1'
```

会生成：

```text
代码项目\发布\GitHub源码\
代码项目\发布\GitHub源码.zip
```

里面只包含源码、配置、文档和素材，排除 `bin`、`obj`、`.vs`、`发布`、`游戏资源` 和个人 `.docx`。

如果使用 Git：

```powershell
cd 'E:\桌面\缺氧mod更好的自动化清扫器供货系统\本地mod'
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

本mod由deepseek V4.1 flash创作
---

更详细的开发说明（源码文件职责、补丁方式、本地化格式、天线调整等）见 `代码项目\README.md`。
