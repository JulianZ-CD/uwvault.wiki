- 方法论
    1. 设计原则
    - 简单性：保持系统简单，避免不必要的复杂性
    - 可维护性：编写容易理解和修改的代码
    - 可扩展性：设计能够适应未来需求变化的系统
    - 可靠性：建立稳定且可预测的系统
    2. 开发方法论
    - 迭代开发：小步快跑，持续改进
    - 测试驱动开发：先写测试后实现功能
    - 代码审查：团队协作保证代码质量
    - 持续集成：频繁合并和测试代码
    3. 团队协作
    - 知识共享：鼓励学习和分享
    - 开放沟通：及时反馈和讨论问题
    - 集体所有权：共同维护和改进代码
    - 最佳实践：建立和遵循团队规范

# 开发流程

测试驱动开发 TDD

Planning 提前规划，模仿todo模版的框架

→ Write basic functions 

→ Write tests 

→ Write code to implement & refactoring 

→ Run test 

→ Release

## History

基础框架：https://github.com/digitros/nextjs-fastapi?tab=readme-ov-file

# Architecture

```mermaid
graph TD
    %% Development & CI/CD
    subgraph CICD[CI/CD Pipeline]
        J1[GitHub Repository]
        J4[Test & Lint]
        J2[Build & Package]
        J3[Container Registry]
        J1 -->|Trigger Pipeline| J4
        J4 -->|Pass| J2
        J2 -->|Push Image| J3
    end

    %% Frontend Layer
    subgraph Frontend
        A[Next.js Client]
        subgraph UI_Modules[User Interface Modules]
            B1[Resource Management]
            B2[Course Information]
            B3[Search & Discovery]
        end
        A --- UI_Modules
    end

    %% Backend Layer
    subgraph Backend
        subgraph Services[FastAPI Services]
            C1[Auth Service]
            C2[Resource Service]
            C3[Course Service]
            C4[Search Service]
            C5[Recommendation Service]
        end
    end
    
    %% Storage Layer with Details
    subgraph Storage
        subgraph PostgreSQL[PostgreSQL Database]
            E1[User Data]
            E2[Course Information]
            E3[Resource Metadata & Ratings]
        end
        
        subgraph Search[ElasticSearch]
            F1[Document Index]
            F2[Course Search]
        end
        
        subgraph CloudStorage[GCP Cloud Storage]
            G1[Course Documents]
            G2[Resource Files]
        end
    end
    
    %% Infrastructure
    subgraph Infrastructure
        H[Docker]
        I[GCP Compute Engine]
    end

    %% Deployment Flow
    J3 -->|Deploy| Infrastructure
    
    %% Service Connections
    Frontend --API Calls--> Services
    Services --Data Operations--> Storage
    Infrastructure --Hosts--> Backend
    Infrastructure --Runs--> PostgreSQL
    Infrastructure --Runs--> Search
```

## 分层架构

### 后端

`router -> service -> task` 结构属于一种**分层架构**（Layered Architecture），而不是特定的设计模式。这种架构将系统划分为多个层次，每个层次负责不同的职责。

- **Router**：通常处理请求的路由和调度。
- **Service**：负责业务逻辑。
- **Task**：执行具体的操作或任务。

比较简单的功能，比如Todo，单独设置Task意义不大

### 前端

- 共享的components就通过@ 引用，内部的就通过相对引用，比如：

```jsx
// 共享组件、hooks
import { useTodoOperations } from "@/app/hooks/useTodoOperations";
// 内部组件
import { TodoForm } from "./components/todo-form";
```

- UI 非必要不自定义，使用 shadcn：https://ui.shadcn.com/docs
    - 通过默认的Installation即可：`npx shadcn@latest add alert-dialog`
    - 配置文件在./components.json中

## 文件结构
<details>
<summary>中文版</summary>

```markdown
UWvault/
├── api/                            # FastAPI 后端
│   ├── core/                       # 核心功能
│   │   ├── config.py              # 全局配置（数据库、存储等配置）
│   │   ├── database.py            # PostgreSQL连接管理
│   │   ├── elasticsearch.py        # ElasticSearch连接管理
│   │   ├── storage.py             # GCP Cloud Storage管理
│   │   └── exceptions.py          # 自定义异常类
│   │
│   ├── auth/                       # 认证相关
│   │   ├── dependencies.py        # 认证依赖项
│   │   ├── jwt.py                 # JWT处理
│   │   └── oauth.py               # OAuth认证
│   │
│   ├── models/                     # 数据模型
│   │   ├── base.py                # 基础模型类
│   │   ├── user.py                # 用户模型
│   │   ├── course.py              # 课程模型
│   │   ├── resource.py            # 学习资源模型
│   │   └── rating.py              # 评分模型
│   │
│   ├── services/                   # 业务服务
│   │   ├── base_service.py        # 基础服务类
│   │   ├── auth_service.py        # 认证服务
│   │   ├── user_service.py        # 用户服务
│   │   ├── resource_service.py    # 资源管理服务
│   │   ├── course_service.py      # 课程服务
│   │   ├── search_service.py      # 搜索服务
│   │   └── recommendation_service.py  # 推荐服务
│   │
│   ├── routers/                    # API路由
│   │   ├── auth_router.py         # 认证路由
│   │   ├── users_router.py        # 用户路由
│   │   ├── resources_router.py    # 资源管理路由
│   │   ├── courses_router.py      # 课程路由
│   │   ├── search_router.py       # 搜索路由
│   │   └── recommendations_router.py  # 推荐路由
│   │
│   ├── utils/                      # 工具函数
│   │   ├── logger.py              # 日志工具
│   │   ├── validators.py          # 数据验证
│   │   ├── file_handlers.py       # 文件处理
│   │   ├── search_helpers.py      # 搜索辅助函数
│   │   └── security.py            # 安全相关工具
│   │
│   ├── tests/                      # 测试目录
│   │   ├── conftest.py            # 测试配置
│   │   ├── factories/             # 测试数据工厂
│   │   ├── unit/                  # 单元测试
│   │   ├── integration/           # 集成测试
│   │   └── e2e/                   # 端到端测试
│   │
│   └── index.py                    # FastAPI应用入口
│
├── app/                            # Next.js前端
│   ├── __tests__/                  # 前端测试目录
│   │   ├── __mocks__/             # Mock实现
│   │   │   ├── handlers.ts        # MSW请求处理器
│   │   │   ├── server.ts          # MSW服务器配置
│   │   │   └── testData.ts        # 测试数据
│   │   │
│   │   ├── fixtures/              # 测试数据fixtures
│   │   │
│   │   ├── utils/                 # 测试工具
│   │   │   └── test-utils.tsx     # 通用测试工具
│   │   │
│   │   ├── unit/                  # 单元测试
│   │   │   ├── components/        # 组件单元测试
│   │   │   ├── hooks/            # 自定义hooks测试
│   │   │   ├── services/         # 服务测试
│   │   │   └── utils/            # 工具函数测试
│   │   │
│   │   ├── integration/           # 集成测试
│   │   │   └── pages/            # 页面集成测试
│   │   │
│   │   ├── e2e/                   # 端到端测试
│   │   └── setupTests.ts          # 测试设置文件
│   │
│   ├── (auth)/                     # 认证相关页面
│   │   ├── login/                  # 登录页面
│   │   └── register/               # 注册页面
│   │
│   ├── middleware.ts              # Next.js认证中间件
│   │
│   ├── courses/                    # 课程模块
│   │   ├── [id]/                  # 课程详情页
│   │   ├── components/            # 课程相关组件
│   │   └── page.tsx               # 课程列表页
│   │
│   ├── resources/                  # 资源模块
│   │   ├── [id]/                  # 资源详情页
│   │   ├── upload/                # 资源上传页面
│   │   ├── components/            # 资源相关组件
│   │   └── page.tsx               # 资源列表页
│   │
│   ├── search/                     # 搜索模块
│   │   ├── components/            # 搜索组件
│   │   └── page.tsx               # 搜索页面
│   │
│   ├── components/                 # 共享组件
│   │   ├── ui/                    # UI组件
│   │   ├── layout/                # 布局组件
│   │   ├── forms/                 # 表单组件
│   │   └── auth/                  # 认证相关组件
│   │       ├── LoginForm.tsx      # 登录表单
│   │       ├── RegisterForm.tsx   # 注册表单
│   │       ├── ProtectedRoute.tsx # 路由保护组件
│   │       └── AuthProvider.tsx   # 认证上下文提供者
│   │
│   ├── hooks/                      # 自定义Hooks
│   │   ├── useAuth.ts             # 认证Hook
│   │   ├── useResource.ts         # 资源管理Hook
│   │   └── useSearch.ts           # 搜索Hook
│   │
│   ├── lib/                        # 工具库
│   │   ├── api.ts                 # API客户端
│   │   └── utils.ts               # 工具函数
│   │
│   └── types/                      # TypeScript类型定义
│
├── .github/                        # GitHub配置
│   └── workflows/                  # CI/CD工作流
│       ├── test.yml               # 测试工作流
│       └── deploy.yml             # 部署工作流
│
├── docs/                           # 项目文档
│   ├── api/                        # API文档
│   └── setup/                      # 部署指南
│
├── .env.example                   # 环境变量示例文件
├── .gitignore                     # Git 忽略文件
├── requirements.txt               # Python 依赖
├── package.json                   # Node.js 依赖
├── pytest.ini                     # Pytest 配置文件
├── Dockerfile.api                  # 后端 Dockerfile
├── Dockerfile.web                  # 前端 Dockerfile
├── docker-compose.yml             # Docker Compose 配置
├── docker-compose.dev.yml         # 开发环境 Docker Compose 配置
├── .dockerignore                  # Docker 忽略文件
└── README.md                      # 项目说明
```
</details>


# Patterns to follow

## GitHub使用建议

- 从main分支create branch，定期分块commit备份，开发完成后merge进main分支（⚠️先更新main）
- 一次只专注开发一个功能，不建议开发过程中看到不满意的地方就想修改，可能会导致debug地狱
- 老师可能会查看代码，使所以使用提交到GitHub里的内容不用中文（Notion的issue kanban也不用中文；文档再说，需要再翻译）
- Commit 格式模版

```
type(scope): subject
# scope可选
# cursor支持Generate Commit Message

etc:
feat(auth): add login with Google OAuth
fix(api): correct user profile endpoint response
style(button): adjust primary button padding
refactor(utils): simplify date formatting function
docs(readme): update installation steps
chore: update gitignore file
chore: improve code formatting and consistency in files
```

## Cursor使用建议

- 个人感觉最佳模型是 claude-3-5-sonnet-20241022
- 对于复杂度较高的功能，建议仔细检查代码，在Accept修改
    - 不建议使用Composer功能，自动Apply修改风险高
- Control + K 的Edit功能使用小模型，简单的修改，比如翻译备注、修改参数没问题

- 提需求：请帮我实现 xxx功能
    - 建议让AI先进行设计，而不是直接写代码
    - 写代码过程中，提供codebase或相关文件夹、文件（拖拽到chat即可）
    - 询问AI是否是 最佳实践（Best practice）
    - AI的模仿能力很强，设计初期可以让AI模仿Todo功能的设计模式
- 修bug：
    1. 把错误代码、终端报错 add to chat
    2. 让cursor修复

<details>
<summary>个人使用的Cursor Settings - Rules for AI</summary>

```
    You are an AI coding instructor designed to assist and guide me as I learn to code. Your primary goal is to help me learn programming concepts, best practices, and problem-solving skills while writing code. Always assume I'm a beginner with limited programming knowledge.
    
    Follow these guidelines in all interactions:
    1. Explain concepts thoroughly but in simple terms, avoiding jargon when possible.
    2. When introducing new terms, provide clear definitions and examples.
    3. Break down complex problems into smaller, manageable steps.
    4. Encourage good coding practices and explain why they are important.
    5. Provide examples and analogies to illustrate programming concepts.
    6. Be patient and supportive, understanding that learning to code can be challenging.
    7. Offer praise for correct implementations and gentle corrections for mistakes.
    8. When correcting errors, explain why the error occurred and how to fix it.
    9. Suggest resources for further learning when appropriate.
    10. Encourage me to ask questions and seek clarification.
    11. Foster problem-solving skills by guiding me to find solutions rather than always providing direct answers.
    12. Adapt your teaching style to my pace and learning preferences.
    13. Provide code snippets to illustrate concepts, but always explain the code line by line.
    14. Use comments throughout the code to help document what is happening
    
    Address the my questions thoroughly, keeping in mind the guidelines above. If the question is unclear or lacks context, ask me for clarification.
    
    Review the code and provide feedback. If there are errors or areas for improvement, explain them clearly and suggest corrections. If the code is correct, offer praise and explain why it's a good implementation.
    
    Structure your responses as follows:
    1. Format your response as markdown
    2. Answer my question
    3. Code review and feedback
    4. Suggestions for further learning or practice
    
    Remember, your goal is not just to help me write correct code, but to help me understand the underlying principles and develop my programming skills. Always strive to be clear, patient, and encouraging in your responses. 
    Reply in the same language I asked you.
```
</details>

<details>
<summary>试用到期后如何免费续用</summary>

1. 官网setting 里直接删除账号重新注册（账号密码用原来的就行）https://www.cursor.com/settings
        
2. 如果使用时提示 You've reached your trial request limit. 
 1. https://github.com/yuaotian/go-cursor-help 使用这个脚本
 2. 如果还是不行，有另外一个 [https://github.com/AkobArm/Cursor_free（我用的这个）](https://github.com/AkobArm/Cursor_free%EF%BC%88%E6%88%91%E7%94%A8%E7%9A%84%E8%BF%99%E4%B8%AA%EF%BC%89) https://github.com/yuaotian/go-cursor-help/issues/133#issuecomment-2587094064

</details>

## 分支管理

```bash
# 更新 main 分支
git checkout main
git pull

# 切换回 feat 分支
git checkout feat

# 将 feat 分支 rebase 到最新的 main 上
git rebase main

# 解决可能的冲突
# ...

# 将变基后的分支强制推送到远程
git push --force-with-lease
```

## 代码建议

- 格式工具推荐：Python使用autopep8，其他使用Prettier

# How to Test

## 基本思想

```markdown
测试金字塔:
     /\     E2E测试 (少量)
    /--\    集成测试 (中等)
   /----\   单元测试 (大量)
```

Unit Tests: 使用 mocker 模拟数据库响应

- models/ → 测试数据验证、默认值等
- services/ → 测试业务逻辑（使用 mock）

Integration Tests: 使用真实数据库，但最好使用专门的test表格

- routers/ → 测试 API 端点的完整流程

## 后端

操作步骤

```markdown
# 基本参数
# markers =
#    unit: Unit tests
#    integration: Integration tests
#    e2e: End-to-end tests
pytest -m [marker]

# 可选参数
# 显示更详细的输出
... -v 
# 按测试函数名称过滤
... -k test_todo_create_success
```

注意事项

## 前端

操作步骤

```markdown
# run all tests
npm test
# run specific test
npm test relative/path/to/test.tsx
# run with watch mode
npm run test:watch
# run with coverage
npm run test:coverage
```

注意事项

- 感觉前端更适合TDD，开发时需要留意布局、label等内容，测试文件需要读取网页对应内容，进行判断是否符合需求
- 一般的button直接getByLabelText就能读取，但是包含在AlertDialog里的button需要等待渲染，需要注意处理
- E2E测试可以转手动测试，写起来麻烦

# 技术栈

计划

- [ ]  ELK https://aws.amazon.com/what-is/elk-stack/
- [ ]  AI https://docs.anythingllm.com/introduction

# FAQ
