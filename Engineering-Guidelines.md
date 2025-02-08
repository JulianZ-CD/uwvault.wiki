## 文件结构

```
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
│   │   ├── base.py                # 基础服务类
│   │   ├── auth.py                # 认证服务
│   │   ├── user.py                # 用户服务
│   │   ├── resource.py            # 资源管理服务
│   │   ├── course.py              # 课程服务
│   │   ├── search.py              # 搜索服务
│   │   └── recommendation.py      # 推荐服务
│   │
│   ├── routers/                    # API路由
│   │   ├── api_router.py          # API路由聚合
│   │   ├── auth.py                # 认证路由
│   │   ├── users.py               # 用户路由
│   │   ├── resources.py           # 资源管理路由
│   │   ├── courses.py             # 课程路由
│   │   ├── search.py              # 搜索路由
│   │   └── recommendations.py     # 推荐路由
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

