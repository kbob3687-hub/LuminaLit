# 提交清单（2026-11-30）

面向评委/队长的交付向速查。过程记录、PR 盘点、内部选题稿不随包提交。

## 1. 提交包怎么生成

**不要复制工作目录**：`runs/`（运行产物）、`.venv/`、`frontend/node_modules/`、`frontend/dist/` 都不该进包。

```bash
# 只导出 git 跟踪的文件，基线为远端 main（PR #41 整合版）
git archive --format=zip --prefix=LuminaLit/ origin/main -o LuminaLit-submission.zip

# 若本次修复 PR 已合入，把 origin/main 换成对应 ref
```

校验包内文件数（`git ls-files | wc -l`），并确认不含 `runs/`、`.venv/`、`node_modules/`、`*.pyc`、`.env`。

## 2. 验证基线（本次实跑）

| 项目 | 结果 |
|---|---|
| `pytest -q`（`PYTHONPATH=src`） | 641 passed / 38 skipped |
| `ruff check src tests` | All checks passed |
| `npm run build`（frontend） | 通过（chunk 体积警告非错误） |
| `npm test`（frontend） | 全部通过 |

**skip 说明（如实）**：本机 Docker Desktop 未启动时，16 个真 Docker 集成用例从通过转为 skip；另有 Windows Home 无符号链接权限、POSIX FIFO 不可用等环境性 skip。真 Docker 链路需 `PAPERHARNESS_TEST_DOCKER=1` 且引擎可用。`#41` 自述历史上真实 Docker 曾出现波动，**不宣称「全绿证明隔离」**。

## 3. 演示动线（3 分钟）

1. 离线回放：`http://127.0.0.1:5173/?demo=1&scene=result&still=1` —— 不发真实后端请求，Network 面板无红条目。
2. 真链路证据：先按 README「快速开始」完成安装与基础镜像构建，启动 Docker Desktop，再跑 `.venv/Scripts/python scripts/accept_lorenz.py`，查看 `runs/` 下的 `acceptance.json` 与报告。
3. 前端 7 项结果页、分级验证证据、复跑与材料包面板，均以服务端结构化字段为准；字段缺失时显示「未下发 / 未提供」，不拿 200 冒充就绪。

演示前统一用 `127.0.0.1`（Vite 默认只听 `[::1]`），代理按本机环境成对设置 `HTTP_PROXY` / `HTTPS_PROXY`。

## 4. 随包内容

- `README.md`：安装、架构、分级验证、11 个案例 manifest、环境前置与 FAQ 要点
- `DESIGN.md`、`docs/interface-contract.md`、`docs/teammate-onboarding.md`：设计与两人契约
- `docs/lorenz-case.md`、`docs/evidence/`：实验说明与证据
- `docs/superpowers/`：设计/计划过程稿
- `src/paperharness/`、`frontend/`、`docker/`、`scripts/`、`targets/`、`tests/`：可运行源码
- `.env.example` 仅为模板，不含密钥；`LICENSE` / `CHANGELOG` 尚未提供

## 5. 已知边界（答辩别说满）

- `lorenz-replay` 复跑包 `outcome=succeeded`、独立验收 passed，但 `matches_sender_artifact=false`（产物哈希与发送者不一致），引用前先与队长核对。
- 未完成：`#17` 自定义仓库前置可达性校验、`#40` 的 `finalized` / 详细健康检查 / 端到端硬预算 / 通用幂等与父子关联。
- 未做真 LLM 全流程与真实论文复现验证；Lorenz 是固定版本源码上的低噪声子实验，不代表论文全部实验。
- Playwright e2e 需浏览器服务，本次未在全部改动后重跑 14 场景；前端单测与构建已覆盖新增逻辑。
- 未做公网部署；材料包下载在离线回放中刻意不提供假下载。
