# 密室逃脱 · 基础版

微信小程序 · 多人协作 3D 探险解谜游戏。

玩家在横屏全屏的伪 3D 密室中自由探索，线索分散在每个人手中，必须团队协作拼出密码，逐关解开三道密码门。

---

## 功能特性

- **3D 探险**：自绘 raycasting 伪 3D 场景，第三人称动态人物，自由移动与转向
- **多人协作**：实时同步队友位置、朝向与线索，支持 2 / 3 / 4 人
- **协作解谜**：线索按人数动态分配，任何人单独都拼不出完整答案，必须共享
- **密码门**：走到门前弹出密码盘，任意玩家可尝试；答案放在云端校验，前端无法破解
- **操作手感**：类王者荣耀半透明常驻摇杆 + 右侧滑动转向，移动带缓动与死区
- **横屏全屏**：进入密室自动横屏，隐藏导航栏，适配安全区
- **加载体验**：进入密室前显示加载进度条，完成后再揭层初始化画布

---

## 玩法说明

1. 首页选择「探险解谜」模式，设置人数（2 / 3 / 4），创建房间或输入房间码加入
2. 进入密室后：**左侧摇杆移动**，**右侧滑动转向**
3. 靠近线索牌自动收集，线索同步到全队共享列表
4. 走到门前点击，输入拼出的密码，正确即过关
5. 依次通过三关即通关

---

## 技术架构

- 小程序原生开发（WXML / WXSS / JS），`canvas type="2d"` 自绘 3D 场景
- WorkBuddy Cloud 云数据库 + RPC 函数，无需自建后端
- 云服务配置见 `utils/cloud.js`

---

## 目录结构

```
escape-game/
├── app.js                          # 小程序入口
├── app.json                        # 全局配置（页面注册、窗口样式）
├── app.wxss                        # 全局样式
├── manifest.json                   # 应用清单
├── project.config.json             # 微信开发者工具项目配置
├── sitemap.json                    # 搜索配置
├── package.json                    # 依赖声明
├── .gitignore                      # Git 忽略规则
│
├── pages/
│   ├── index/                      # 首页：模式选择、人数选择、创建/加入房间
│   │   ├── index.js
│   │   ├── index.json
│   │   ├── index.wxml
│   │   └── index.wxss
│   ├── room/                       # 文字版房间（备选玩法）
│   │   ├── room.js
│   │   ├── room.json
│   │   ├── room.wxml
│   │   └── room.wxss
│   └── maze/                       # 3D 密室探险主界面
│       ├── maze.js                 # 游戏主逻辑、触摸控制、云端同步、加载流程
│       ├── maze.json
│       ├── maze.wxml               # 画布、摇杆、密码盘、线索、加载层
│       └── maze.wxss               # 全屏横屏布局
│
└── utils/
    ├── cloud.js                    # WorkBuddy Cloud 初始化
    ├── session.js                  # 本地玩家身份与会话
    ├── puzzles.js                  # 关卡、线索定义与动态分配
    ├── maze-levels.js              # 三关地图、起点、线索牌与门位置
    ├── raycaster.js                # 伪 3D 渲染、角色绘制、摇杆与移动
    └── workbuddy-cloud-diagnostics.js
```

---

## 云端数据结构

**数据表**

| 表名 | 主要字段 | 说明 |
| --- | --- | --- |
| `escape_rooms` | `code`, `level`, `status`, `cleared_levels`, `max_players`, `mode`, `last_guess` | 房间状态 |
| `escape_players` | `room_code`, `player_key`, `seat`, `nickname`, `pos_x`, `pos_y`, `facing`, `pos_level` | 玩家位置与身份 |
| `escape_clues` | `room_code`, `level`, `label`, `found_by`, `found_at` | 全队共享线索 |

**RPC 函数**

| 函数 | 用途 |
| --- | --- |
| `create_room` | 创建房间 |
| `join_room` | 加入房间 |
| `leave_room` | 退出房间 |
| `submit_answer` | 提交密码，云端校验 |
| `update_player_pos` | 上报位置与朝向 |
| `collect_clue` | 收集线索 |

---

## 关卡答案（开发维护用）

| 关卡 | 密码 |
| --- | --- |
| 第一关 · 密码门 | `3142` |
| 第二关 · 古董保险柜 | `3141` |
| 第三关 · 终极密码 | `5201314` |

---

## 本地运行

1. 用微信开发者工具导入项目根目录 `escape-game`
2. 填写 AppID（体验版需已注册的个人小程序）
3. 云环境由 WorkBuddy Cloud 提供，无需自建后端

---

## 已知限制

- 试用版小程序有效期 14 天，最多 15 人
- 真机预览需安装微信开发者工具
- 原生连麦暂不可用，当前采用「共享线索」替代

---

## 版本记录

- **v1.0.0 · 密室逃脱基础版**：三关探险解谜、多人协作、云端校验密码、横屏摇杆操作
