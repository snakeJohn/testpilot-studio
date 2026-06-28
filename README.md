# TestPilot Studio

软件测试管理平台原型，覆盖用户需求提出、需求文档、需求评审、开发评审、测试设计、开发、单元测试、提交给测试、冒烟测试、回归测试、缺陷提交和发布验收等完整质量流程。

## 功能

- 质量总览：用例数、通过数、计划进度、自动化覆盖率。
- 用例库：模块、负责人、优先级、状态、步骤、自动化覆盖率和搜索。
- 测试计划：多环境执行批次，通过/失败/阻塞统计。
- 缺陷协同：缺陷严重级别、状态、负责人和关联用例。
- 自动化流水线：Pytest、Playwright、API、性能和报告同步。
- 全流程管理：从用户需求提出到发布验收的十二个质量环节。
- Python 可编程验收：浏览器内通过 Pyodide 运行 Python 质量门禁脚本。
- Docker 部署：多阶段构建，Nginx 托管静态前端。

## 开发

```bash
npm install
npm run dev
```

## 验收

```bash
npm run build
npm run preview
```

## Docker

```bash
docker build -t testpilot-studio:latest .
docker run -d --name testpilot-studio -p 18080:80 testpilot-studio:latest
```
