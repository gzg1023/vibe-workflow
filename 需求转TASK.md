# Vibe Coding 完整工作流指南

## 核心理念

**用标准的软件工程思想建立 Vibe 工作流，但保留灵活性和快速迭代的能力。**

关键原则：
- ✅ **前两步（需求澄清 + 技术设计）最重要** —— 决定整个项目的质量和效率
- ✅ **清晰的文档** —— A 可以独立执行，不需要来回问
- ✅ **最小化工具** —— Markdown + GitHub + 简单的模板
- ✅ **快速反馈循环** —— 每个阶段都要用户验证
- ✅ **持续迭代** —— 不是"完美上线"，是"快速发布 + 快速迭代"

---

## 完整流程图

```
┌──────────────────────────────────────────────────────────────┐
│                      软件立项                                  │
│  (背景分析、目标明确、初步范围界定)                             │
└────────────────────┬─────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────────┐
│                   产品设计（★★★ 关键）                        │
│  (需求澄清文档、用户场景、功能范围、成功指标)                   │
└────────────────────┬─────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────────┐
│                    UI 设计                                    │
│  (Wireframe / 高保真稿、用户流程、交互说明)                    │
└────────────────────┬─────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────────┐
│                 技术设计（★★★ 关键）                          │
│  (系统架构、数据模型、API、流程、任务拆解)                     │
└────────────────────┬─────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────────┐
│                   产品研发                                    │
│  (按任务拆解逐个开发、本地验证、代码审查)                       │
└────────────────────┬─────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────────┐
│                   软件测试                                    │
│  (Staging 集成验收、用户测试、性能验证)                       │
└────────────────────┬─────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────────┐
│                   运维上线                                    │
│  (部署到生产、监控告警、反馈收集)                              │
└────────────────────┬─────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────────────────────┐
│              软件迭代（Loop 返回产品设计）                     │
│  (基于用户反馈和数据，循环上面的流程)                          │
└──────────────────────────────────────────────────────────────┘
```

---

# 一、软件立项

## 目的
明确做什么、为什么做、给谁做、初步范围。

## 交付物
- **立项文档**（1 页）：背景、目标、目标用户、初步范围

## 具体做什么

### 1. 背景分析
```markdown
## 背景
- **市场机会**：旅行者缺少一个简单的回忆保存工具
- **问题陈述**：Google Photos 太重，Notion 不专业
- **数据支撑**：访谈 10 个用户，8 个说需要这个功能
```

### 2. 目标和 KPI
```markdown
## 目标
- 主目标：帮助旅行者快速保存和回顾旅行回忆
- 成功指标：
  - DAU > 100
  - 第 7 天留存 > 60%
  - 平均每个用户存 10+ 个 Stamp
```

### 3. 目标用户
```markdown
## 目标用户
- **主用户**：活跃背包客、旅行博主（15-40 岁）
- **使用场景**：旅行时记录当天体验，回来后回顾
- **用户需求**：简单、快速、美观
```

### 4. 初步范围（不详细）
```markdown
## 初步范围（MVP）
- 用户认证（邮箱注册）
- 创建 Journey（一次旅行）
- 添加 Memory（回忆记录）
- 查看 Stamp 集合
- 基础的搜索和筛选
```

## 工作量估算
- **时间**：1-2 周
- **产出**：1 个简短文档（Markdown）

## 验收标准
✅ 立项文档清楚地回答了"为什么做"和"给谁做"  
✅ 初步范围和最终产品方向一致  
✅ 有明确的成功指标（不是"看起来不错"）

---

# 二、产品设计（★★★ 最重要的一步）

## 目的
**清晰地定义需求，让开发 A 不需要问任何问题就能独立开发。**

## 交付物
- **需求澄清文档**（Markdown，5-10 页）
- **API 初步列表**（粗略）
- **用户流程图**（可以是手绘或 Excalidraw）

## 核心：从模糊到清晰的 5 步框架

### Step 1: 为什么（Business Context）
```markdown
## 背景和为什么

### 问题陈述
- 具体是什么问题？
- 谁在遇到这个问题？
- 问题有多严重？

### 机会和目标
- 做这个功能，想达到什么业务目标？
- 预期能提升多少留存 / 转化 / NPS？

### 数据支撑
- 有多少用户提过这个需求？
- 有没有竞品在做？用户怎么看竞品的实现？
```

### Step 2: 谁 & 怎么用（User Scenarios）
```markdown
## 用户场景

### 场景 1：新用户快速上手
- **角色**：第一次使用 JourneyStamp 的背包客
- **触发点**：注册完成，看到欢迎页面
- **流程**：
  1. 点击"创建 Journey"
  2. 填入"巴黎旅行"和日期范围
  3. 点击"保存"
  4. 看到"Journey 创建成功"的提示
- **预期**：用户理解 Journey 是什么，想立即添加 Memory

### 场景 2：旅行中记录回忆
- **角色**：在外地旅行、实时想记录的用户
- **触发点**：在某个地点看到漂亮的景色
- **流程**：
  1. 打开应用，看到当前 Journey
  2. 点击"Add Memory"
  3. 快速填入标题、描述、拍照
  4. 点击"Save"，看到 Stamp 生成动画
- **预期**：整个过程 < 30 秒，用户觉得很满足

### 场景 3：回家后回顾
- **角色**：旅行回来，想总结和分享
- **触发点**：打开应用，看到整个旅行
- **流程**：
  1. 点击某个 Journey
  2. 看到所有 Memory 和 Stamp（按时间排序）
  3. 可以看到某个 Stamp 的详情（回忆内容 + 地点简介）
  4. 可以分享某个 Stamp 或整个 Journey
- **预期**：用户被回忆打动，想分享给朋友

（每个需求都要 2-3 个核心场景）
```

### Step 3: 做什么 & 不做什么（Scope）
```markdown
## 功能范围

### MVP（第一版，必做）
- [ ] 用户认证（邮箱注册 + 登录）
- [ ] 创建 Journey（输入名称、开始日期、结束日期）
- [ ] 创建 Memory（标题、描述、日期、地点、照片）
- [ ] 查看 Journey 详情（所有 Memory 列表 + Stamp 展示）
- [ ] 查看 Stamp 详情（回忆内容 + 地点 Wiki）
- [ ] 基础搜索（按 Journey 或地点搜索）

### Phase 2（后期迭代）
- ⭐ Stamp 收集系统（用户集满某个地点的所有 Stamp）
- ⭐ Achievement 解锁（访问 50 个国家、集满某个大洲）
- ⭐ 社交分享（分享 Stamp 给朋友、看朋友的）

### 暂不做（永远不做或很晚）
- ❌ 导出为 PDF（复杂度高，用户需求低）
- ❌ 离线模式（MVP 不需要）
- ❌ 多语言支持（先做英文，后期再加）
- ❌ 自定义 Stamp 设计（用户量小的时候不值得）

（清晰的范围界限，减少后期争议）
```

### Step 4: 约束条件（Constraints）
```markdown
## 约束条件和要求

### 技术约束
- **性能**：首页加载 < 3s，Memory 列表滚动流畅
- **数据量**：MVP 预期最多 10K 用户，100K Journeys
- **设备支持**：iOS 12+ 和 Android 8+（用 React Native + Expo）
- **网络**：支持 2G/3G（图片要压缩）

### 业务约束
- **市场**：英语国家（US/EU），不考虑中国
- **付费模式**：免费 tier（3 Stamps/月）+ VIP（20 Stamps/月）
- **数据保留**：用户删除数据，30 天后物理删除

### 用户体验约束
- **填表时间**：创建 Memory 不超过 30 秒
- **上传时间**：照片上传不超过 10 秒（限制图片大小）
- **错误处理**：任何错误都要有友好的提示

### 合规约束
- **隐私**：GDPR 合规（不收集位置，除非用户主动输入）
- **内容**：用户上传的内容必须符合 ToS（无法律违规内容）
```

### Step 5: 成功指标（How to Know It Works）
```markdown
## 成功指标

### 功能指标
- ✅ 用户能在 5 分钟内创建第一个 Journey
- ✅ 用户能在 30 秒内添加一个 Memory
- ✅ 查看 Journey 列表，不卡顿（60 fps）

### 用户指标
- ✅ 注册用户的第 1 天留存 > 80%
- ✅ 第 7 天留存 > 60%
- ✅ 平均用户 Stamp 数量 > 10
- ✅ NPS（Net Promoter Score）> 50

### 反馈指标
- ✅ Discord/邮件 feedback 中，"这个功能很棒"的占 > 80%
- ✅ 没有收到"功能不符合我的需求"的投诉

### 性能指标
- ✅ 99% 的 API 请求 < 200ms
- ✅ 99% 的页面加载 < 3s
- ✅ 错误率 < 0.1%
```

## 需求澄清文档的标准结构

```markdown
# 需求澄清文档：[功能名称]

## 1. 背景（Why）
- 为什么做这个功能？
- 市场机会 / 用户需求

## 2. 用户场景（Who & What）
- 2-3 个具体的使用场景
- 用户旅程描述

## 3. 功能范围（Scope）
### MVP
- [ ] 功能 1
- [ ] 功能 2

### 后期
- ⭐ 功能 3

### 暂不做
- ❌ 功能 4

## 4. 约束条件（Constraints）
- 技术约束
- 业务约束
- 用户体验约束

## 5. 成功指标（KPI）
- 功能指标
- 用户指标
- 反馈指标

## 6. 开放问题（待澄清）
- 问题 1：...？
- 问题 2：...？
```

## 工作量估算
- **时间**：1-2 周（和产品/用户充分讨论）
- **产出**：5-10 页 Markdown 文档

## 验收标准
✅ 开发 A 看着文档能 100% 理解需求  
✅ 有具体的用户场景，不是抽象的功能列表  
✅ 清楚的范围边界（做什么、不做什么）  
✅ 明确的成功指标（能验收，不是"差不多了"）

---

# 三、UI 设计

## 目的
**确定用户如何与功能交互，为后续开发提供清晰的参考。**

## 交付物
- **Wireframe 或 Mockup**（Figma / Excalidraw）
- **用户流程图**（Task flow）
- **交互说明**（按钮行为、边界情况的 UI）
- **设计规范**（字号、颜色、间距）

## 具体做什么

### 1. 低保真 Wireframe（优先级高）
```
不需要美的设计稿，只需要清晰的布局：

┌─────────────────────┐
│ Journey 列表页      │
├─────────────────────┤
│ 🔍 [搜索框]        │  <- 输入框
├─────────────────────┤
│ ▢ 巴黎 2024        │  <- Journey 卡片
│  Jan 10 - Jan 20    │
│                     │
│ ▢ 东京 2023        │
│  Feb 1 - Feb 10     │
│                     │
├─────────────────────┤
│ [+ 创建 Journey]    │  <- 按钮
└─────────────────────┘

每个关键页面都要这样的 wireframe：
- 页面标题
- 主要内容区域
- 按钮和交互点
```

**工具**：用 Excalidraw（免费、简单）或 Balsamiq（$10/月）

### 2. 用户流程（Task Flow）
```
用户旅程示例：创建 Memory

开始
  ↓
点击 "Add Memory"
  ↓
打开表单（标题、描述、日期、地点、照片）
  ├─ 用户填表
  ├─ 实时验证（标题不能空）
  └─ 如果有错误，显示红色提示
  ↓
点击 "Save"
  ↓
后台上传照片 + 创建数据
  ├─ 显示加载状态（进度条）
  ├─ 成功：显示 Stamp 生成动画，返回列表
  └─ 失败：显示错误提示，保留用户输入
  ↓
结束
```

### 3. 交互细节说明
```markdown
## Memory 表单

### 字段设计
| 字段 | 类型 | 验证 | 提示 |
|------|------|------|------|
| Title | 输入框 | 必填，1-200 字 | "给这个回忆起个名字" |
| Description | 文本框 | 可选，最长 1000 字 | "描述你的经历（可选）" |
| Date | 日期选择器 | 必填，不能是未来 | "选择日期" |
| Location | 自动补全 | 必填，从地点库选择 | "开始输入城市名" |
| Photo | 文件上传 | 可选，<5MB，JPG/PNG | "上传照片以获得更好的体验" |

### 按钮
- [Save] - 主要行动，蓝色，点击后禁用（防止重复提交）
- [Cancel] - 次要行动，灰色，返回列表

### 错误提示
- 位置：字段下方，红色文本
- 示例："标题不能为空"、"请选择一个日期"
- 消失：用户开始编辑时自动消失

### 加载状态
- 上传照片时：显示进度条（百分比）
- 创建 Memory 时：显示"创建中..."加载动画
- 超过 10 秒：显示"可能有点慢，请稍候..."

### 成功提示
- Stamp 生成动画（最重要的 UX moment）
- 提示："Memory 已保存"
- 自动返回列表或停留 2 秒后返回
```

### 4. 设计规范（最小化）
```markdown
## 设计规范

### 颜色
- 主色：#2563EB（蓝色）
- 次色：#10B981（绿色，用于成功）
- 警告：#EF4444（红色，用于错误）
- 背景：#FFFFFF（白）
- 文本：#1F2937（深灰）
- 辅助文本：#6B7280（浅灰）

### 字号和行高
- H1（页面标题）：24px / 1.4 行高
- H2（卡片标题）：18px / 1.4 行高
- Body（正文）：16px / 1.5 行高
- Small（辅助文本）：14px / 1.4 行高

### 间距
- 页面内边距：16px
- 卡片间距：12px
- 按钮内边距：12px 24px

### 圆角
- 按钮：8px
- 卡片：12px
- 输入框：6px

### 阴影
- 卡片：0px 1px 3px rgba(0,0,0,0.1)
```

## 工作量估算
- **时间**：3-5 天
- **产出**：5-10 个关键页面的 Wireframe + 1 份流程说明

## 验收标准
✅ 所有关键页面都有 Wireframe（创建、查看、列表、详情）  
✅ 用户流程清晰（包括成功和错误情况）  
✅ 交互细节明确（按钮行为、验证、加载状态）  
✅ 设计规范清楚（开发能对号入座）

---

# 四、技术设计（★★★ 最重要的一步）

## 目的
**清晰地定义技术实现方案，开发 A 能完全独立编码。**

## 交付物
- **技术设计文档**（10-20 页 Markdown）
  - 系统架构图
  - 数据模型（数据库 Schema）
  - API 接口定义（每个端点的入参、出参、错误）
  - 后端处理流程
  - 前端组件结构
  - 关键实现细节
  - 错误处理和边界情况

## 核心结构

```markdown
# 技术设计文档：[功能名称]

## 1. 系统架构

### 架构图
[用 Excalidraw 或文字描述]

前端（React Native）
    ↓ (API 调用)
后端 (Node.js + Express)
    ├─ 路由处理
    ├─ 业务逻辑
    └─ 数据库操作（Drizzle ORM）
    ↓
数据库 (MySQL)
存储 (R2)

### 涉及的服务
- 用户认证：JWT token
- 图片上传：R2（Cloudflare 存储）
- 数据库：MySQL + Drizzle
- 部署：Railway

---

## 2. 数据模型

### 表设计

#### memories 表
```sql
CREATE TABLE memories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  
  -- 关键外键
  journey_id UUID NOT NULL,
  user_id UUID NOT NULL,
  
  -- 基本信息
  title VARCHAR(200) NOT NULL,
  description TEXT,
  location VARCHAR(100),  -- 城市名
  country VARCHAR(100),   -- 国家名
  
  -- 时间
  memory_date DATE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW() ON UPDATE CURRENT_TIMESTAMP,
  
  -- 媒体
  image_url VARCHAR(500),
  
  -- 索引
  FOREIGN KEY (journey_id) REFERENCES journeys(id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE KEY (journey_id, memory_date)  -- 同一 Journey 同一天最多一条（可选）
);

CREATE INDEX idx_memories_journey_date ON memories(journey_id, memory_date DESC);
CREATE INDEX idx_memories_user_created ON memories(user_id, created_at DESC);
```

#### journeys 表
```sql
CREATE TABLE journeys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  
  title VARCHAR(200) NOT NULL,
  description TEXT,
  
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  
  country VARCHAR(100),
  
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW() ON UPDATE CURRENT_TIMESTAMP,
  
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_journeys_user_created ON journeys(user_id, created_at DESC);
```

### ORM 定义（Drizzle）
```typescript
export const memories = pgTable('memories', {
  id: uuid('id').primaryKey().defaultRandom(),
  journeyId: uuid('journey_id').notNull(),
  userId: uuid('user_id').notNull(),
  title: varchar('title', { length: 200 }).notNull(),
  description: text('description'),
  location: varchar('location', { length: 100 }),
  country: varchar('country', { length: 100 }),
  memoryDate: date('memory_date').notNull(),
  imageUrl: varchar('image_url', { length: 500 }),
  createdAt: timestamp('created_at').defaultNow(),
  updatedAt: timestamp('updated_at').defaultNow(),
},
(table) => ({
  journeyDateIdx: uniqueIndex('idx_journey_date').on(table.journeyId, table.memoryDate),
  userCreatedIdx: index('idx_user_created').on(table.userId, table.createdAt),
}),
);

export const journeys = pgTable('journeys', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull(),
  title: varchar('title', { length: 200 }).notNull(),
  description: text('description'),
  startDate: date('start_date').notNull(),
  endDate: date('end_date').notNull(),
  country: varchar('country', { length: 100 }),
  createdAt: timestamp('created_at').defaultNow(),
  updatedAt: timestamp('updated_at').defaultNow(),
});
```

---

## 3. API 接口定义

### 格式统一
```
HTTP METHOD /api/v1/[resource]/[action]

请求格式：
{
  "field1": "value1",
  "field2": "value2"
}

成功响应（200/201）：
{
  "data": { ... },
  "message": "操作成功"
}

错误响应（400/401/500）：
{
  "error": "错误代码",
  "message": "人类可读的错误信息",
  "details": { ... }  // 可选，用于调试
}
```

### API 列表

#### 1. 创建 Memory
```
POST /api/v1/journeys/{journeyId}/memories

请求：
{
  "title": "浅草寺",
  "description": "很漂亮的古老寺庙",
  "location": "Tokyo",
  "country": "Japan",
  "memory_date": "2024-01-15",
  "image": <file binary>  // 可选
}

响应（201 Created）：
{
  "data": {
    "id": "uuid-123",
    "journey_id": "uuid-456",
    "title": "浅草寺",
    "location": "Tokyo",
    "memory_date": "2024-01-15",
    "image_url": "https://r2.../memories/uuid-123.jpg",
    "created_at": "2024-01-15T10:00:00Z"
  },
  "message": "Memory 已创建"
}

错误情况：
- 400: title 为空 / 日期是未来日期 / 文件太大
- 401: 未登录
- 404: Journey 不存在
```

#### 2. 获取 Journey 详情（包含所有 Memory）
```
GET /api/v1/journeys/{journeyId}

查询参数：
?sort=date_desc  // 或 date_asc
&limit=20
&offset=0

响应（200）：
{
  "data": {
    "journey": {
      "id": "uuid-456",
      "title": "日本之旅",
      "start_date": "2024-01-10",
      "end_date": "2024-01-20",
      "country": "Japan",
      "memory_count": 5
    },
    "memories": [
      {
        "id": "uuid-123",
        "title": "浅草寺",
        "location": "Tokyo",
        "memory_date": "2024-01-15",
        "image_url": "https://...",
        "description": "..."
      },
      ...
    ],
    "total": 5,
    "page": 1
  }
}
```

（以此类推，定义所有 CRUD 操作）

---

## 4. 后端处理流程

### 创建 Memory 的完整流程
```
POST /api/v1/journeys/{journeyId}/memories
    ↓
[中间件] 验证认证（JWT）
    ↓
[中间件] 验证 journey_id 属于当前用户
    ↓
[验证] 检查必填字段（title, date）
    ├─ 如果失败 → 返回 400 + 错误信息
    └─ 如果成功 → 继续
    ↓
[验证] 检查日期不能是未来
    ├─ 如果失败 → 返回 400
    └─ 如果成功 → 继续
    ↓
[图片处理] 如果有图片上传
    ├─ 验证文件格式（JPG/PNG）
    ├─ 验证文件大小（< 5MB）
    ├─ 压缩图片（宽度 max 1200px）
    ├─ 上传到 R2（路径：memories/{journeyId}/{memoryId}.jpg）
    └─ 返回图片 URL
    ↓
[数据库] 创建 Memory 记录
    ├─ INSERT into memories (...)
    ├─ 获取 insert 的记录
    └─ 如果插入失败（重复 unique key）→ 返回 409 Conflict
    ↓
[返回] 201 + Memory 数据

错误处理：
- 任何步骤失败都要返回合适的 HTTP 状态码 + 错误信息
- 如果图片上传失败，回滚数据库记录
```

---

## 5. 前端组件结构

### 组件树
```
<App>
  <Navigation />
  
  <Routes>
    <Route path="/journeys" element={<JourneyList />} />
    <Route path="/journeys/:id" element={<JourneyDetail />} />
      └─ <MemoryList />
        └─ <MemoryCard />
          └─ <MemoryDetail />
    
    <Route path="/journeys/:id/memories/new" element={<MemoryForm />} />
  </Routes>
</App>
```

### 关键组件详细设计

#### MemoryForm 组件
```typescript
interface MemoryFormProps {
  journeyId: string;
  onSuccess?: (memory: Memory) => void;
}

功能：
- 表单字段（title, description, date, location, image）
- 实时验证（显示错误提示）
- 图片上传（显示预览 + 上传进度）
- 提交处理（调用 POST /api/.../memories）
- 加载状态（按钮禁用 + 加载动画）
- 成功/失败提示

状态管理（useState）：
- const [formData, setFormData] = useState(...)
- const [errors, setErrors] = useState(...)
- const [loading, setLoading] = useState(false)
- const [imagePreview, setImagePreview] = useState(null)
```

---

## 6. 关键实现细节

### 图片处理
```javascript
// 验证和压缩图片
function validateImage(file) {
  // 检查 MIME type
  if (!['image/jpeg', 'image/png'].includes(file.type)) {
    throw new Error('Only JPG/PNG allowed');
  }
  
  // 检查大小
  if (file.size > 5 * 1024 * 1024) {
    throw new Error('Image must be < 5MB');
  }
  
  return true;
}

async function compressImage(file) {
  // 使用 sharp（Node.js）或 ImageMagick 压缩
  // 宽度限制在 1200px，质量 80
  // 返回压缩后的 buffer
}

async function uploadToR2(buffer, path) {
  const s3Client = new S3Client({ ... });
  await s3Client.send(new PutObjectCommand({
    Bucket: 'journeystamp-dev',
    Key: path,
    Body: buffer,
  }));
}
```

### 错误处理标准
```javascript
// API 错误要明确分类
class ValidationError extends Error { }    // 400
class AuthenticationError extends Error { } // 401
class NotFoundError extends Error { }      // 404
class ConflictError extends Error { }      // 409
class InternalError extends Error { }      // 500

// 每个错误都要转换成合适的 HTTP 响应
app.use((err, req, res, next) => {
  if (err instanceof ValidationError) {
    return res.status(400).json({ error: 'validation_failed', message: err.message });
  }
  if (err instanceof AuthenticationError) {
    return res.status(401).json({ error: 'unauthorized' });
  }
  // ... 更多错误类型
  
  // 默认 500
  return res.status(500).json({ error: 'internal_error' });
});
```

---

## 7. 边界情况和特殊处理

| 场景 | 处理方式 |
|------|---------|
| 用户上传超大图片（> 10MB） | 前端验证提示"图片太大"，不发送到服务器 |
| 网络中断，图片上传中途失败 | 前端重试 3 次，然后提示"网络有问题" |
| 创建 Memory 时，重名（同日期同地点） | 接受，允许用户有多条同日期的记录（后期可改为提示） |
| 图片 URL 失效 | 前端显示占位符，用户可以重新上传 |
| 并发创建多个 Memory | 接受，数据库会逐个创建（如果有 unique key 冲突会失败） |

---

## 8. 性能指标和测试

### 性能目标
- API 响应时间：< 200ms（p99）
- 图片上传时间：< 10 秒（1MB 在 3G 网络）
- Memory 列表加载（100 条）：< 2 秒

### 测试方法
```javascript
// 性能测试
const testLoadMemoryList = async () => {
  const journeyId = 'test-journey-id';
  const startTime = Date.now();
  
  const response = await fetch(`/api/v1/journeys/${journeyId}?limit=100`);
  const duration = Date.now() - startTime;
  
  console.log(`Memory 列表加载耗时：${duration}ms`);
  assert(duration < 2000, 'Should load in < 2s');
};

// 压力测试
// 并发创建 100 个 Memory，检查是否都成功
```
```

这个技术设计文档包含：
✅ 清晰的架构（前端/后端/数据库怎么协作）  
✅ 完整的数据模型（表 Schema）  
✅ 所有 API 端点（怎么通信）  
✅ 处理流程（每一步做什么）  
✅ 组件结构（前端怎么组织）  
✅ 关键细节（图片处理、错误处理）  
✅ 边界情况（各种异常情况怎么处理）  
✅ 性能指标（怎么验收）
```

## 工作量估算
- **时间**：1-2 周（深入技术细节，可能需要和开发讨论）
- **产出**：15-20 页 Markdown 文档

## 验收标准
✅ 开发 A 能看着文档，不问任何问题就开始编码  
✅ 数据模型清晰（每个表、每个字段都有说明）  
✅ API 接口完整（所有端点都定义了，包括参数和错误）  
✅ 流程详细（从请求到响应，每一步都明确）  
✅ 关键细节清楚（图片处理、错误处理、并发问题）

---

# 五、产品研发

## 目的
**按照清晰的任务拆解，逐个实现功能。**

## 交付物
- 可运行的代码（本地 + Staging）
- 代码审查（PR）
- 单元测试和集成测试

## 具体做什么

### 1. 任务拆解（基于技术设计）

根据技术设计，拆成可执行的小任务（每个 1-3 天）：

```
## 任务列表（按依赖顺序）

Task 1: 数据库设计和迁移
  - 创建 memories 和 journeys 表
  - 创建必要的索引
  - 验证 SQL 脚本

Task 2: 后端 API - 创建 Memory
  - POST /api/v1/journeys/{journeyId}/memories
  - 包括图片上传到 R2
  - 包括验证和错误处理

Task 3: 后端 API - 获取 Journey 详情
  - GET /api/v1/journeys/{journeyId}
  - 包括分页和排序

Task 4: 前端组件 - MemoryForm
  - 表单字段和验证
  - 图片上传和预览
  - 错误提示

Task 5: 前端组件 - MemoryList
  - 显示 Memory 列表
  - 无限滚动或分页

Task 6: 整合测试
  - 本地端到端测试
  - Staging 环境验证
  - 用户测试
```

### 2. 每个任务的标准（Task 模板）

每个 GitHub Issue 都包含这个模板：

```markdown
# Task: [任务名称]

## 任务描述
简单描述要做什么

## 交付清单

### 代码清单
- [ ] 创建文件 xxx.ts
- [ ] 实现函数 yyy()
- [ ] 更新 test

### 功能清单
- [ ] 功能 A 工作
- [ ] 功能 B 工作
- [ ] 边界情况处理

### 测试清单
- [ ] 单元测试覆盖核心逻辑
- [ ] 手动测试 happy path
- [ ] 手动测试 error case

## 技术参考
[链接到技术设计文档的相关章节]

## 验收标准
- [ ] 代码无 TODO/console.log
- [ ] 错误有明确提示（不是 generic error）
- [ ] 本地测试通过
- [ ] Staging 环境验证通过
```

### 3. 开发工作流

```
Step 1: 检出分支
git checkout -b [task-number]-[feature-name]
例：git checkout -b 42-backend-api-create-memory

Step 2: 本地开发
- 写代码
- 遵循清单
- 写测试

Step 3: 本地验证
- 跑单元测试
- 手动测试 API / 组件
- 检查清单

Step 4: 提交 PR
git push origin [branch]
→ 在 GitHub 创建 PR
→ PR description 包含：
   - 做了什么
   - 怎么验证
   - 对应的 Issue
   - Checklist（功能、测试、代码质量）

Step 5: Code Review
- 审查代码逻辑
- 检查是否符合清单
- 提出改进意见

Step 6: Staging 验证
部署 PR 到 Staging 环境
- 前后端都是最新的
- 手动测试
- 检查没有错误日志（Sentry）

Step 7: Merge
所有 review 通过 + Staging 验证通过
→ Merge to main

Step 8: 部署到生产
（后续的"运维上线"阶段）
```

### 4. 代码质量标准

```markdown
## 代码审查 Checklist

### 功能
- [ ] 功能完整（所有清单都做了）
- [ ] 没有遗留的 TODO / FIXME
- [ ] 没有调试代码（console.log / debugger）

### 错误处理
- [ ] 有 try-catch 处理异常
- [ ] 错误信息清楚（用户能理解）
- [ ] 没有 generic error message（如"Something went wrong"）

### 测试
- [ ] 关键逻辑有单元测试
- [ ] 测试覆盖了 happy path + error case
- [ ] 测试能独立运行（不依赖外部状态）

### 代码风格
- [ ] 遵循项目的代码规范（ESlint）
- [ ] 变量名和函数名清楚（不是 a, b, c）
- [ ] 复杂逻辑有注释说明

### 文档
- [ ] 如果改了 API，更新了 API 文档
- [ ] 如果改了数据库，Migration 脚本清楚
- [ ] 如果有新的依赖库，说明为什么要用它

### 性能
- [ ] 没有明显的性能问题（如 N+1 查询）
- [ ] 图片等大文件处理合理（压缩、缓存）
```

## 工作量估算
- **时间**：持续的，取决于任务复杂度
- **每个任务**：1-3 天

## 验收标准
✅ 功能清单 100% 完成  
✅ 代码审查通过（无待改进的地方）  
✅ 本地测试通过  
✅ Staging 环境验证通过  
✅ 没有错误日志（Sentry）

---

# 六、软件测试

## 目的
**在 Staging 环境验证功能完整性，在生产前发现问题。**

## 交付物
- Staging 环境测试报告
- 用户测试反馈
- Bug 列表（优先级）

## 具体做什么

### 1. 三层验收系统

#### 第 1 层：代码级验收（开发者自测）

每个 PR 部署到 Staging 前，开发自己验证：

```markdown
## Pre-Staging Checklist

### 功能验证
- [ ] 功能工作（happy path）
- [ ] 错误处理工作（error case）
- [ ] 数据正确保存
- [ ] 刷新页面，数据还在

### 边界测试
- [ ] 空值输入
- [ ] 最大值 / 最小值
- [ ] 大文件上传
- [ ] 网络慢的情况（DevTools 限速）

### 页面验收
- [ ] 页面在手机上显示正确（不卡，不溢出）
- [ ] 页面在平板上显示正确
- [ ] 加载时间 < 3s
- [ ] 没有错误日志（浏览器控制台）
```

#### 第 2 层：Staging 集成验收

部署到 Staging 后，在真实环境验证：

```markdown
## Staging 验收表

### 快乐路径（正常使用）
- [ ] 用户能注册和登录
- [ ] 用户能创建 Journey
- [ ] 用户能添加 Memory
- [ ] 用户能查看 Memory 列表
- [ ] 数据正确显示

### 边界和错误
- [ ] 表单验证工作（空值、格式错误）
- [ ] 大文件上传被拒（提示清楚）
- [ ] 网络超时有重试
- [ ] 错误信息清楚（不是技术错误堆栈）

### 性能
- [ ] 首页加载 < 3s
- [ ] Memory 列表滚动流畅（60 fps）
- [ ] 图片加载快（压缩成功）

### 跨浏览器
- [ ] Chrome 最新版本
- [ ] Safari 最新版本
- [ ] Firefox 最新版本
- [ ] iOS Safari
- [ ] Android Chrome

### 监控
- [ ] Sentry 没有新的错误
- [ ] 所有 API 响应时间 < 200ms
```

记录方式：
- 用 Loom 录屏，证明功能工作
- 发到 GitHub Issue，供后期参考

#### 第 3 层：用户测试

找真实用户在 Staging 环境试用：

```markdown
## 用户测试 Session

### 准备
- 邀请 2-3 个真实用户
- 给他们 Staging 环境的账号
- 给他们一个具体任务（不是"随便玩"）

### 任务示例
"你现在在巴黎旅行，请记录今天在埃菲尔铁塔的回忆。
 包括描述、拍一张照片（或上传示例图片）。
 完成后，查看你的 Journey 列表。"

### 观察（不要打断）
- 用户卡在哪里了？
- 哪些 UI 不清楚？
- 功能是否解决了他的问题？
- 有什么建议？

### 后续问题
1. "这个功能解决了你的什么问题？"
2. "有什么让你困惑的吗？"
3. "你会每周用这个吗？"
4. "还缺什么功能？"

### 记录反馈
- Loom 录屏
- 笔记摘要（Notion 或 GitHub）
- 按优先级排序
```

### 2. Bug 管理

所有测试发现的问题，创建 GitHub Issue：

```markdown
# Bug: [问题描述]

## 重现步骤
1. ...
2. ...
3. ...

## 期望行为
应该...

## 实际行为
实际...

## 严重程度
- Critical（影响主流程，必须修复）
- High（功能不完整，应该修复）
- Medium（体验问题，可以后期改）
- Low（边界情况，后期优化）

## 截图或视频
[附加 Loom 视频或截图]

## 环境
- 设备：iPhone 13 / Android ...
- 浏览器：Chrome 版本 ...
- 网络：WiFi / 4G
```

### 3. Bug 修复流程

```
Bug 被发现
    ↓
创建 Issue，标记优先级
    ↓
修复
    ├─ 如果是 Critical / High，立即改
    ├─ 如果是 Medium，加入下一个迭代
    └─ 如果是 Low，列在 backlog
    ↓
重新验证（在 Staging）
    ↓
完成
```

## 工作量估算
- **时间**：每个新 Feature 发布前，1-2 周
- **用户测试**：每周 1-2 次，每次 1-2 小时

## 验收标准
✅ 所有 Critical/High bug 都修复了  
✅ Staging 无错误日志（Sentry）  
✅ 用户反馈都看过了  
✅ 性能指标达到（响应时间、加载时间）  
✅ 跨设备、跨浏览器都验证过了

---

# 七、运维上线

## 目的
**安全地将功能部署到生产环境，监控运行状态，快速响应问题。**

## 交付物
- 生产环境部署
- 监控告警设置
- Changelog 和用户公告

## 具体做什么

### 1. 上线前检查

在部署到生产前，跑这个清单：

```markdown
## Pre-Production Checklist

### 功能清单
- [ ] 所有功能在 Staging 验证通过
- [ ] 没有遗留的 debug 代码
- [ ] 所有 error message 清楚（用户可读）

### 数据库清单
- [ ] Migration 脚本在 Staging 成功运行
- [ ] 数据库备份已创建
- [ ] 如果有大表，索引已添加

### 性能和安全
- [ ] API 响应时间达标（< 200ms）
- [ ] 没有 SQL injection 风险
- [ ] 没有暴露敏感信息（API 中的 password 等）
- [ ] HTTPS 配置正确

### 监控
- [ ] Sentry 已配置（会接收错误）
- [ ] 日志规则已配置（关键操作有 log）
- [ ] 告警已设置（如 error rate > 1%）

### 支持准备
- [ ] 用户文档已写好
- [ ] Discord / 邮件支持通道已打开
- [ ] 关键联系人可以 reach

### 回滚方案
- [ ] 如果出问题，怎么快速回滚（脚本？）
- [ ] 数据库有备份，可以恢复吗？
- [ ] 上线的时间记录清楚了吗？
```

### 2. 部署流程

```
Step 1: 代码合并
merge PR to main
    ↓

Step 2: 部署到 Production
使用 Railway / Vercel 的一键部署
或者手动脚本：
  $ git pull origin main
  $ npm run build
  $ npm run migrate  (如果有数据库改动)
  $ npm run deploy
    ↓

Step 3: 部署验证
- 检查部署是否成功（检查 CI/CD 日志）
- 访问 https://journeystamp.com，看首页加载
- 在生产环境手动测试关键流程
    ↓

Step 4: 监控
部署后 1 小时，密切关注：
- Sentry 有没有新错误？
- Analytics 有没有异常（如用户数突降）？
- API 响应时间正常吗？
    ↓

Step 5: 如果有问题
- 严重问题（服务不可用）：立即回滚
- 中等问题（某个功能有 bug）：发布 hotfix
- 轻微问题（UI typo）：下一个版本修复
```

### 3. 监控和告警

```markdown
## 监控规则

### Sentry（错误监控）
- 新错误 → 邮件通知（立即）
- Error rate > 5% → Slack 通知（严重）
- 特定的错误模式 → 特殊处理
  例：用户上传照片失败 → 优先级最高

### 日志（Cloudflare / Railway）
- 关键操作记录：
  - 用户注册
  - Journey 创建
  - Memory 创建（特别是图片上传）
  - 订阅操作
  - 错误

### Analytics（Plausible）
- 日活用户数（DAU）
- 页面访问量
- 功能使用率（哪些功能被用得最多）
- 用户留存率

### 性能（内置在 API）
- API 响应时间（p50, p95, p99）
- 数据库查询时间
- 图片上传成功率

## 告警示例
```

```javascript
// Sentry 告警配置
{
  alert: {
    error_rate: {
      threshold: 0.05,  // 5%
      window: '5m',     // 5 分钟
      action: 'slack_notify'
    },
    new_error: {
      action: 'email_notify'
    }
  }
}
```

### 4. 回滚方案

```markdown
## 如何快速回滚

### 如果部署有问题
1. 立即停止新流量（在 CDN / 负载均衡器）
2. 检查最近的日志，找问题
3. 如果是代码问题：
   ```bash
   git revert [commit-hash]
   git push origin main
   # 部署会自动重新运行，使用之前的版本
   ```
4. 如果是数据库问题：
   ```bash
   # 使用备份恢复
   mysql -u root -p < backup-2024-01-20-10-00.sql
   ```

### 事后
- 分析为什么出现了问题
- 改进 Staging 测试，确保下次不会出现
- 创建 Post-mortem Issue（学习文档）
```

## 工作量估算
- **时间**：每周 1-2 小时（监控 + 响应）
- **部署前**：1-2 小时检查

## 验收标准
✅ 部署成功，服务可用  
✅ Sentry 无新错误（或错误率 < 1%）  
✅ 用户能正常使用  
✅ 性能指标正常（响应时间、加载时间）  
✅ 有用户反馈或支持邮件时，能快速响应

---

# 八、软件迭代

## 目的
**基于用户反馈和数据，循环改进产品。**

## 交付物
- 优先级列表（下一步要做什么）
- 用户反馈文档
- 数据分析报告

## 具体做什么

### 1. 反馈收集

```markdown
## 反馈来源

### 来自用户
- Discord 社区（#feedback 频道）
- 邮件（support@journeystamp.com）
- 应用内反馈按钮（直接提交到 GitHub Issue）

### 来自数据
- Analytics（Plausible）
  - 哪些功能被用得最多？
  - 用户在哪里卡住了？
  - 哪个页面的跳出率高？

### 来自监控
- Sentry（用户遇到什么错误？）
- 用户支持邮件（常见问题是什么？）

## 反馈记录模板
```

```markdown
# Feedback: [用户反馈内容]

## 来源
Discord / 邮件 / Analytics 等

## 用户说了什么
原始反馈（直接引用或总结）

## 问题分类
- Feature Request（想要新功能）
- Bug（功能不工作）
- UX（体验不好）
- Performance（太慢）

## 优先级
- Critical（多个用户投诉，影响主功能）
- High（有用户需求，符合产品方向）
- Medium（可能有用，后期再看）
- Low（没有人需要，搁置）

## 响应
发邮件感谢用户，说会考虑这个反馈
```

### 2. 优先级排序

每周审视所有反馈和数据，排优先级：

```markdown
## 优先级排序逻辑

### 优先做
- 🔴 Critical Bug（影响用户使用）
- ⭐ 多个用户要求的功能
- 📊 Analytics 显示的问题（如高跳出率）

### 然后做
- 🟡 High 优先级的功能请求
- 🐛 Medium Bug

### 后期做
- 🟢 Nice-to-have 功能
- 优化和性能改进

## 示例排序（下两周做什么）
1. [Critical Bug] Memory 上传图片失败
2. [High] 用户要求的"导出 Journey 为 PDF"
3. [High] Analytics 显示内存泄漏（30s 后内存增长）
4. [Medium] UI 改进（按钮颜色调整）
5. [Low] 暗黑模式支持
```

### 3. 迭代计划

每 2 周做一次"迭代规划"：

```markdown
## 迭代规划会议（2 周为一个迭代）

### 时间
每隔周一，1 小时

### 议程
1. 上个迭代的总结（做了什么？哪些做完了？哪些延期了？）
2. 用户反馈审视（哪些新反馈？）
3. 数据分析（哪个功能用得最多？哪个页面跳出率高？）
4. 优先级排序（下两周做什么？）
5. 工作量估计（每个任务大概多久？）
6. 迭代目标确认

### 交付
- 一个 Markdown 文件记录这个迭代的计划
- GitHub Milestone（把所有相关的 Issue 加进去）
- 发一条 Discord 公告，告诉用户"这两周我们会做..."
```

### 4. Loop 回到前面阶段

一旦迭代计划确认，回到"产品设计"阶段：

```
对于新功能（如"导出 PDF"）：
  → 写需求澄清文档（新的）
  → 写技术设计文档（新的）
  → 拆成任务
  → 开发
  → 测试
  → 上线

对于 Bug 修复：
  → 直接跳到"开发"（可能不需要完整的设计文档）

对于小的优化：
  → 可能也是直接开发
```

## 工作量估算
- **时间**：每周 2-3 小时（反馈收集 + 优先级排序）
- **迭代规划会议**：每隔周 1 小时

## 验收标准
✅ 用户反馈都被看到和分类了  
✅ 优先级清楚（下一步做什么明确）  
✅ 迭代计划和用户期望对齐  
✅ 上一个迭代的任务都完成或有明确的延期原因

---

# 九、文件组织和工具选择

## 项目结构

```
journeystamp/
├─ README.md                    # 项目概述
├─ docs/
│  ├─ 01_product/              # 产品文档
│  │  ├─ 01_features/
│  │  │  ├─ journey-feature.md          # 需求澄清文档
│  │  │  ├─ memory-feature.md
│  │  │  └─ stamp-feature.md
│  │  └─ 02_design/
│  │     ├─ journey-technical.md        # 技术设计文档
│  │     ├─ memory-technical.md
│  │     └─ api-reference.md            # API 定义
│  │
│  ├─ 02_ui/                   # UI 设计
│  │  ├─ wireframes.md
│  │  ├─ design-spec.md        # 设计规范
│  │  └─ user-flows.md
│  │
│  ├─ 03_decisions/            # 架构决策
│  │  ├─ 001-why-react-native.md
│  │  ├─ 002-why-mysql.md
│  │  └─ 003-why-railway.md
│  │
│  └─ templates/               # 模板
│     ├─ feature-spec.md       # 需求澄清模板
│     ├─ technical-design.md   # 技术设计模板
│     ├─ task-checklist.md     # 任务清单模板
│     └─ user-testing.md       # 用户测试模板
│
├─ .github/
│  └─ ISSUE_TEMPLATE/          # GitHub Issue 模板
│     ├─ bug.md
│     ├─ feature.md
│     └─ task.md
│
├─ apps/
│  ├─ mobile/                  # React Native 应用
│  ├─ admin/                   # 管理后台（React + Vite）
│  └─ backend/                 # Node.js API

└─ CHANGELOG.md                # 版本记录
```

## 工具选择

| 用途 | 工具 | 原因 |
|------|------|------|
| **文档** | Markdown + Git | 版本控制、易 diff、离线可读 |
| **Issue 和 PR** | GitHub | 和代码在同一个地方，集成完善 |
| **设计图** | Excalidraw / Figma（可选） | Excalidraw 免费，Figma 太重 |
| **用户测试录屏** | Loom | 免费、分享方便、可评论 |
| **反馈管理** | GitHub Issue + Notion（可选） | 简单，不想额外工具 |
| **Analytics** | Plausible | 隐私友好、简洁、$20/月 |
| **错误监控** | Sentry | 免费 tier 够用 |
| **部署** | Railway | 一键部署、自动 CI/CD |

**核心原则：工具越少越好。不想维护 10 个系统。**

---

## 工作流检查清单

```markdown
## 每个功能发布的完整检查清单

### 第一步：产品设计
- [ ] 写了需求澄清文档
- [ ] 有具体的用户场景
- [ ] 清楚的功能范围和约束
- [ ] 有成功指标

### 第二步：UI 设计
- [ ] 有 Wireframe（所有关键页面）
- [ ] 有用户流程图
- [ ] 有交互说明（边界情况、加载状态、错误提示）
- [ ] 设计规范清楚

### 第三步：技术设计
- [ ] 有系统架构图
- [ ] 有完整的数据模型（表 schema）
- [ ] 有完整的 API 定义（所有端点、参数、错误）
- [ ] 有关键实现细节说明
- [ ] 有性能指标

### 第四步：开发
- [ ] 任务拆解成 5-10 个小任务
- [ ] 每个任务都有清单
- [ ] 代码通过审查（Checklist ✅）
- [ ] 本地测试通过

### 第五步：测试
- [ ] Staging 环境完整验证
- [ ] 用户测试反馈收集
- [ ] 所有 bug 都修复或优先级清楚

### 第六步：上线
- [ ] Pre-Production Checklist 通过
- [ ] 部署成功
- [ ] Sentry / Analytics 无异常
- [ ] 发了 Changelog 和用户公告

### 第七步：迭代
- [ ] 收集用户反馈
- [ ] 分析 Analytics 数据
- [ ] 优先级排序，计划下一个迭代
```

---

# 十、总结

## Vibe Coding 的核心

```
想法 → 清晰的文档 → 快速执行 → 用户反馈 → 迭代
     ↑                                        ↓
     └────────────────────────────────────────┘
```

**关键原则：**
1. ✅ **前两步最重要** —— 好的需求和设计文档，后面的开发会高效得多
2. ✅ **清晰 > 完美** —— 文档要清楚，不需要华丽；代码要工作，不需要艺术
3. ✅ **用户反馈闭环** —— 定期听用户说什么，基于反馈调整优先级
4. ✅ **工具最小化** —— 不要被工具累死，Markdown + GitHub 足够了
5. ✅ **快速迭代** —— 两周一个迭代，不是"完美上线"，是"快速发布 + 快速改进"

## 时间表（一个人，一个新功能）

```
需求澄清：1 周
UI 设计：3-5 天
技术设计：1 周
开发：1-2 周（取决于复杂度）
测试：1 周（Staging + 用户测试）
上线和迭代：持续

总计：4-6 周从想法到用户手里
```

## 下一步

1. **复制这个模板**到你的项目（`/docs` 目录）
2. **从下一个功能开始**试用这个流程
3. **根据实际情况调整**（什么工作得好，什么需要改进）
4. **定期复盘**（每个月看一遍，有什么可以优化的吗？）

---
