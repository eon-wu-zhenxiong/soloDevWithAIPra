# systemDesign.md｜比赛模拟考试系统架构设计方案

## Summary

阶段一 MVP 采用“本机 Web 应用 + SQLite 本地数据库 + 本地文件存储 + 同进程异步导入任务”的架构。该方案比“独立前端 + 后端 API + PostgreSQL/MySQL”更轻，适合培训机构、小班教学、线下模拟考试和本地演示环境，同时保留后续升级到服务端数据库、对象存储和独立 Worker 的成长路径。

推荐技术形态：

- 应用形态：单机或局域网 Web 应用。
- 页面层：Web 页面，可采用组件化前端或服务端模板渲染。
- 应用服务：与 Web 页面强耦合的本机应用服务，不单独设计复杂外部 API 层。
- 数据库：SQLite 本地数据库文件。
- 文件存储：本地 `storage/` 或 `uploads/` 目录。
- PDF 导入：阶段一作为应用内后台任务运行，结果进入“待校对题库”。

## Architecture

系统分为 5 个核心模块：

- 用户与权限模块：学生免密码确认登录、管理员密码登录、角色鉴权。
- 学生练习模块：首页统计、答题、提交、解析查看、练习记录。
- 题库管理模块：题目 CRUD、校对、发布、图片关联。
- PDF 导入模块：上传 PDF、解析文本、提取图片、生成待校对题目。
- 文件资源模块：保存 PDF 原件、题图、积木图、解析图。

整体结构：

```mermaid
flowchart TD
    Student["学生浏览器"] --> LocalWeb["本机 Web 应用"]
    Admin["管理员浏览器"] --> LocalWeb

    LocalWeb --> AppModules["应用服务模块"]

    AppModules --> Auth["用户与权限模块"]
    AppModules --> Practice["学生练习模块"]
    AppModules --> QuestionBank["题库管理模块"]
    AppModules --> Import["PDF 导入模块"]
    AppModules --> FileService["文件资源模块"]

    Auth --> SQLite["SQLite 本地数据库"]
    Practice --> SQLite
    QuestionBank --> SQLite
    Import --> SQLite

    Import --> Storage["本地文件目录 storage/uploads"]
    FileService --> Storage

    Import --> Worker["同进程后台导入任务"]
    Worker --> SQLite
    Worker --> Storage
```

推荐运行形态：

- 教师电脑或本地服务器启动 Web 应用。
- 学生通过同一台设备、平板浏览器或局域网地址访问。
- SQLite 文件保存用户、题目、练习记录、导入任务等结构化数据。
- `storage/` 或 `uploads/` 保存 PDF 原件、题图、积木图、解析图。
- 数据库文件与资源目录整体备份即可迁移。

## Key Design

### 1. 本机 Web 优先，模块化单体

阶段一不做微服务，也不把前端和后端拆成复杂的外部 API 系统。系统作为一个 Web 应用运行，但内部仍按业务模块组织：

- `auth`：学生选择账号确认登录、管理员密码登录、会话、角色校验。
- `students`：学生信息、下拉账号列表、练习统计。
- `questions`：题目、选项、答案、解析、状态。
- `practice`：答题、提交、练习记录。
- `imports`：PDF 上传、解析任务、导入结果。
- `files`：图片、PDF 文件访问。

这种设计的重点是“实现简单但边界清楚”。页面和服务可以强耦合，但业务模块不能混在一个大文件里。后续如果题量增长或要公网部署，可以把 SQLite 换成 PostgreSQL/MySQL，把文件目录换成对象存储，把导入任务拆成独立 Worker。

### 2. 登录与权限设计

学生登录：

- 学生端不输入密码。
- 登录页从 SQLite 查询可用学生列表。
- 学生选择自己的名字后点击“登录练习”。
- 系统弹出确认框：`请确认你是「学生姓名」，确认后进入练习。`
- 点击“确认，是我”后创建本地 session，并绑定 `student_id`。
- 学生 session 只能访问练习首页、答题、提交、查看自己练习记录。

管理员登录：

- 管理员必须输入账号和密码。
- 管理员密码使用哈希存储。
- 管理员 session 可访问题库导入、题目校对、图片管理、发布题目等后台功能。

权限边界：

- 学生不能访问题库校对、导入、发布和后台管理页面。
- 管理员可以管理题库和学生账号，但不冒充学生提交练习记录。
- 学生免密登录仅适用于本地/局域网场景，不建议直接暴露公网。

### 3. 核心数据模型

主要表：

- `students`
  - 存学生账号列表，用于登录页下拉选择。
  - 字段：`id`、`account`、`name`、`class_name`、`avatar_path`、`display_order`、`last_login_at`。
- `admin_users`
  - 存管理员账号。
  - 字段：`id`、`account`、`password_hash`、`name`、`last_login_at`。
- `questions`
  - 存题目主信息。
  - 字段：`id`、`type`、`stem`、`answer`、`analysis`、`difficulty`、`status`、`source_file_id`、`source_page`。
- `question_options`
  - 存 A-D 选项。
  - 字段：`id`、`question_id`、`option_key`、`content`、`sort_order`。
- `question_assets`
  - 存题目图片、选项图片、解析图片。
  - 字段：`id`、`question_id`、`option_id`、`asset_type`、`file_path`、`sort_order`。
- `practice_records`
  - 存学生每次提交。
  - 字段：`id`、`student_id`、`question_id`、`selected_answer`、`is_correct`、`duration_seconds`、`submitted_at`。
- `import_tasks`
  - 存 PDF 导入任务。
  - 字段：`id`、`file_id`、`status`、`page_count`、`extracted_count`、`pending_review_count`、`error_message`。
- `files`
  - 存 PDF 与图片文件索引。
  - 字段：`id`、`origin_name`、`storage_path`、`mime_type`、`size`、`created_at`。

题目状态建议：

- `draft`：草稿。
- `pending_review`：待校对。
- `reviewed`：已校对。
- `published`：已发布。
- `invalid`：有问题，不进入学生端。

### 4. 关键业务流程

#### 学生练习流程

```mermaid
sequenceDiagram
    participant S as 学生
    participant UI as Web页面
    participant APP as 本机应用服务
    participant DB as SQLite

    S->>UI: 打开登录页
    UI->>APP: 获取学生列表
    APP->>DB: 查询 students
    DB-->>APP: 返回学生列表
    APP-->>UI: 展示姓名下拉框

    S->>UI: 选择姓名并点击登录练习
    UI->>S: 弹出确认身份
    S->>UI: 确认，是我
    UI->>APP: 创建学生 session
    APP->>DB: 更新 last_login_at
    APP-->>UI: 进入练习首页

    UI->>APP: 获取练习首页数据
    APP->>DB: 查询练习统计和最近记录
    APP-->>UI: 返回统计数据

    S->>UI: 开始练习
    UI->>APP: 获取已发布题目
    APP->>DB: 查询题目、选项、图片
    APP-->>UI: 返回题目列表

    S->>UI: 提交答案
    UI->>APP: 提交作答结果
    APP->>DB: 保存练习记录
    APP-->>UI: 返回正误、答案、解析
```

#### PDF 导入流程

```mermaid
sequenceDiagram
    participant A as 管理员
    participant UI as Web页面
    participant APP as 本机应用服务
    participant W as 同进程导入任务
    participant DB as SQLite
    participant FS as 本地文件目录

    A->>UI: 上传 PDF
    UI->>APP: 提交 PDF 文件
    APP->>FS: 保存 PDF 原件
    APP->>DB: 创建 import_task
    APP-->>UI: 返回任务状态

    APP->>W: 触发后台解析
    W->>FS: 读取 PDF
    W->>W: 抽取文字和图片
    W->>DB: 创建待校对题目
    W->>FS: 保存图片资源
    W->>DB: 更新任务状态为待校对

    A->>UI: 进入校对页
    UI->>APP: 获取待校对题目
    APP->>DB: 查询导入结果
    APP-->>UI: 返回题目草稿
```

### 5. 页面动作与服务边界

阶段一不强调对外 API 契约，但仍建议在代码中保持清晰的服务动作：

认证与会话：

- `listStudentsForLogin`
- `confirmStudentLogin`
- `loginAdmin`
- `logout`
- `getCurrentSession`

学生端：

- `getStudentDashboard`
- `listPracticeQuestions`
- `getPracticeQuestion`
- `submitPracticeAnswer`
- `listPracticeRecords`

题库后台：

- `listAdminQuestions`
- `getAdminQuestion`
- `updateQuestion`
- `markQuestionReviewed`
- `publishQuestion`
- `markQuestionInvalid`

PDF 导入：

- `createImportTask`
- `listImportTasks`
- `getImportTask`
- `retryImportTask`

文件资源：

- `saveUploadedFile`
- `getFileById`
- `linkAssetToQuestion`

这些动作可以由路由、控制器、服务函数或页面处理函数调用，不要求在阶段一暴露成完整 REST API。

## 本机 Web + SQLite 强耦合架构分析

### 优点

- 部署简单：不需要单独安装 PostgreSQL/MySQL。
- 成本低：适合培训机构、小班教学、线下模拟考试。
- 开发快：页面、业务逻辑、数据库访问在一个应用内完成。
- 备份直观：复制 SQLite 文件和本地资源目录即可。
- 离线可用：没有公网也能运行。
- 性能足够：阶段一题量、学生量不大时 SQLite 完全够用。
- 更适合 PDF 导入：本地文件读写和图片保存流程更直接。

### 缺点

- 多人高并发能力有限，不适合大规模公网访问。
- 数据集中在本机，设备损坏或误删会造成数据风险，需要明确备份机制。
- 如果多个教师同时管理题库，协作能力弱。
- 浏览器端和服务端强耦合后，未来开放移动端或外部系统对接时需要再抽 API。
- SQLite 写并发弱于专用数据库，正式考试高峰场景要谨慎。
- 权限安全适合局域网/本地环境，不适合直接暴露公网。

### 结论

- 阶段一建议采用“本机 Web + SQLite + 本地文件存储”。
- 不建议用纯前端 IndexedDB 作为主方案，因为 PDF 导入、图片管理、管理员校对、多学生共享会变麻烦。
- 不建议用 JSON 文件作为主存储，因为练习统计、题目状态、导入任务查询会逐渐吃力。
- 文档中保留成长路径：SQLite -> PostgreSQL/MySQL，本地文件 -> 对象存储，同进程任务 -> 独立 Worker。

## Growth Path

### 阶段一：MVP

- 本机 Web 应用。
- SQLite 本地数据库。
- 本地文件存储。
- 应用内后台任务处理 PDF 导入。
- 学生免密码确认登录。
- 管理员密码登录后台。
- 题库人工校对后发布。

### 阶段二：题量增长

- PDF 导入 Worker 从主应用中拆出独立进程。
- 为 SQLite 增加定期备份机制。
- 增加题目标签、错题本、练习策略。
- 练习首页增加趋势统计。
- 如果题库和访问量明显增长，评估迁移到 PostgreSQL/MySQL。

### 阶段三：正式考试

- 增加 `papers`、`exam_sessions`、`exam_answers`。
- 支持限时考试、交卷、成绩报告。
- 题目抽取逻辑继续复用 `questions`。
- 学生练习记录和考试记录分表，避免语义混乱。
- 如果多人同时考试规模较大，优先升级数据库和部署形态。

### 阶段四：多班级/多学校

- 增加组织结构：学校、班级、教师。
- 用户表引入组织 ID。
- 后台权限细分为系统管理员、教师、阅卷/题库管理员。
- 本地文件迁移到对象存储或集中式文件服务。
- 对统计查询增加缓存或预计算表。

## Test Plan

基础架构验证：

- SQLite 能保存学生、管理员、题目、练习记录、导入任务。
- 本地文件目录能保存 PDF 原件和题图。
- 数据库文件和资源目录可以一起备份并在另一台机器恢复。
- 阶段一无需独立数据库服务即可运行。
- 导入任务失败时记录错误，不影响系统其他功能。

登录与权限验证：

- 学生能从下拉列表选择自己账号。
- 学生点击登录后必须二次确认身份。
- 学生确认后创建 session，并进入练习首页。
- 管理员仍需账号密码进入后台。
- 学生访问后台页面时被拒绝。
- 管理员登录失败时不能进入后台。

学生练习验证：

- 首页统计与 `practice_records` 数据一致。
- 已发布题目才能出现在学生端。
- 提交答案后生成一条练习记录。
- 提交后返回正确答案和解析。
- 含图片题目能返回图片路径并正常展示。

题库校对验证：

- 待校对题目不能直接进入学生端。
- 题干、选项、答案缺失时不能发布。
- 发布后的题目能被学生练习。
- 标记为 `invalid` 的题目不会出现在练习列表。

导入验证：

- PDF 原件会保存到本地文件目录。
- 抽取题目保留来源文件和页码。
- 图片会作为资源保存，并可在后台关联到题目。
- 重试导入不会破坏已发布题目。

## Assumptions

- 系统首版部署为本机或局域网 Web 服务。
- 学生端免密码只用于本地或局域网练习场景。
- 管理员后台保留密码登录。
- 阶段一推荐本机 Web + SQLite，不采用纯前端 IndexedDB。
- 题目类型首版只支持单选题。
- PDF 解析允许存在错误，必须经过后台人工校对后发布。
- 阶段一不做微服务、不做复杂考试防作弊、不做多租户隔离。
- 后续如果要公网部署，需要升级认证、数据库、文件存储和部署安全方案。
