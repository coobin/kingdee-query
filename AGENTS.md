# AGENTS.md — Kingdee Query Hub

面向内部员工的金蝶云星空**只读**查询门户：经可信反代头完成 SSO，以**最终用户身份**登录金蝶 WebAPI（沿用其金蝶数据权限），向网页、Dify（Bearer API + OpenAPI Schema）和 MCP 提供受控查询（库存、销售订单、项目购销、发票/应收账龄、超期风险、采购与供应商分析、人员成本、本人报销与流程）。

## 结构

- `server.js`：Express 入口；`src/kingdee.js`：WebAPI 客户端；`src/catalog.js` + `src/query-engine.js`：**查询白名单**与执行
- 业务模块：`src/sales-business.js`、`src/supplier-purchase.js`、`src/inventory-cycle.js`、`src/personnel-directory.js` 等
- `src/access-control.js`（模块访问与查询账号）、`src/auth.js`（SSO、超级管理员、Passkey）、`src/audit.js`（审计日志）
- `src/planner.js`、`src/ai/`：Dify 自然语言规划与可选 DeepSeek 分析；`src/mcp/`：MCP 模块；`src/openapi.js`
- `public/`、`views/`：前端；`test/`：`node:test`；`docs/design/`、`docs/modules/`：设计文档
- `deploy/docker-compose.mcp.yml`、`deploy/npm-advanced.conf.template`
- 根目录 `build_*.py`、`export_*.js`、`database_exports/`、`outputs/`：权限导出类一次性工具与产物（产物不入库）

## 常用命令

```bash
npm install
cp .env.example .env
npm run dev
npm run check
npm test
docker compose up -d --build
```

## 安全红线

- **绝不接收 SQL**，也不把任意 `FormId`、`FieldKeys`、`FilterString` 交给调用方；新增查询必须在服务端白名单中登记对象、字段与筛选条件。
- 始终使用最终用户身份的金蝶会话，不得用共享高权限账号替用户查询（开发查询模式除外，且需显式配置）。
- 全员模块需要个人查询账号；模块访问模式（开放/关闭）由管理员配置，服务端强制校验，不只隐藏前端入口。
- 只信任带 `AUTH_TRUSTED_PROXY_TOKEN` 的反代请求头；至少保留一名超级管理员。
- 登录、退出、查询、管理操作都要写审计日志。
- 网页使用结构化表单，不依赖 AI；AI 分析只做辅助并给出证据引用。
- `.env`、金蝶 AppSecret、权限导出文件与 `outputs/` 不得提交。

## 业务口径要点

- 发票账龄以销售子项目为维度、按开票日期计算，红蓝字先净额化再分摊已收款。
- 人员成本按员工编号归集已审核工资实发与已审核报销核定金额，日期范围最长 366 天且必须完整分页。
- 改动口径时同步更新 `docs/modules/` 并补 `test/` 用例。
