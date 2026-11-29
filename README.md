# UIBE Classroom Studio · 新网站（强化演示版）

对外经济贸易大学（UIBE）教室空闲时间表 **新网站（Architectural Motion 强化演示版）**，独立部署、与旧网站完全隔离，完整内置全校 **211 间实体排课教室 × 5 栋教学楼 × 18 个教学周（112 天快照 / 43,795 条课次）**，深度融合 6 大前端动效与等轴测 3D 工程技能引擎。

---

## 新 / 旧网站区分

两个网站分别部署在独立 GitHub 仓库与独立 GitHub Pages 域名下，**完全隔离、互不跳转**：

| 版本定位 | 在线访问地址 | 对应 GitHub 仓库 | 定位说明 |
| :--- | :--- | :--- | :--- |
| **新网站（本仓库 · 强化演示版）** | https://4gcy6tzy6n-coder.github.io/uibe-classroom-studio/ | https://github.com/4gcy6tzy6n-coder/uibe-classroom-studio | 多分页路由切换、星期与本周 7×13 热力矩阵、3D 教学楼拆解、机械排课监测台、每日数据视频与一键自动演示 |
| **旧网站（精简原版）** | https://4gcy6tzy6n-coder.github.io/system/ | https://github.com/4gcy6tzy6n-coder/system | 原始极简轻量版：单间查询 + 按时段找空，零重型图形、极速加载，并包含本地采集与实时代理脚本 |

---

## 新网站核心功能

1. **5 大独立分页视图（Hash 路由 + 弹簧转场）**
   - **`首页总览`**：全校实时空闲 KPI、13 节空闲柱状图、Hairline 等轴测动态线条装置、4 张快捷功能入口卡。
   - **`查单间教室`**：星期（周一~周日）/ 教学周 / 日历三位一体切换、**Fig 01 Anatomy 机械排课监测台**、13 节时间轴、课程与空闲列表，以及**本周 7×13 教室全景空闲热力矩阵**（点击任意格子瞬间切换星期与节次）。
   - **`按时段找空`**：按星期/日期 + 连续节次范围 + 教学楼 + 最低座位数 + 关键词实时筛选整段空教室，点击教室一键跳入单间监测台。
   - **`3D 教学楼`**：按 UIBE 真实楼层结构（宁远楼 8F / 新求索楼 7F / 博学楼 4F / 知行楼 4F / 诚信楼 2F）实时生成 **TURN 3D 凸多面体剖解模型**，支持 360° 拖拽旋转、楼层爆炸拆解与逐层教室透视。
   - **`每日数据视频`**：内置 30fps / 300 帧确定性可编程数据导览短片，支持 `16:9` / `9:16` 切换、逐帧拖动与一键录制导出 `.webm` 视频，附标准 Remotion 4 TSX 源码。
2. **一键 5 幕自动演示模式（`▶ 演示`）**：点击顶栏「演示」按钮，自动巡览全部 5 个视图并触发 Hairline 导览、3D 宁远楼分层拆解与 Remotion 视频播放。
3. **实时物理弹簧调参台（`✦ 调参`） & 纸墨浅色 / 蓝图暗色双主题同步**。

---

## 融合的 6 大 Agent Skill 引擎

| 编号 | 技能 | 对应模块 |
| :--- | :--- | :--- |
| **01** | `/motion-design` (LottieFiles) | `js/motion-system.js` — 4 种 Motion Personality、`<360ms` Stagger 预算、减弱动态适配 |
| **02** | `Motion` / `css-spring` / `transition-preview` | `js/motion-system.js` — 阻尼谐振子求解真实 CSS `linear()` 弹簧缓动与实时调参抽屉 |
| **03** | `Remotion` | `js/remotion-reel.js` · `remotion/CampusReel.tsx` · `remotion/Root.tsx` |
| **04** | `/hairline-create` (`@lucasmarkes/hairline`) | `js/hairline-periods.js` + 原版 `lib/hairline-kernel.js` |
| **05** | `/anatomy` (`wheresryan22/anatomy`) | `js/anatomy-gauge.js` + 原版 `lib/anatomy/iso-kit.mjs` & `iso.css` |
| **06** | `/anatomy-reveal` (`annnguyentt/anatomy-reveal-skill`) | `js/anatomy-reveal-building.js` + 原版 `lib/anatomy/turn.mjs` & `turn-build.mjs` |

---

## 本地运行

零构建依赖，直接用 Python 启动本地服务（显式支持 `.mjs` MIME 类型）：

```bash
python serve.py
# 打开 http://127.0.0.1:8788
```
