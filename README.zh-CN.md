# Data Asset Trust and Value

[English](README.md) · **简体中文**

数据资产可信度与任务条件价值评估工程。

项目分别回答两个问题：数据是否具有可靠、完整、可追溯的证据，以及它在指定任务、模型和预算下能够带来什么收益。可信度、任务适配和实际效用分别输出，不合成一个无法解释的总分。

## 工程结构

| 目录 | 功能 |
|---|---|
| `src/data_asset_poc/assessment/` | 资产与成员绑定、七维数据集审计、证据准入、数据筛选与价值计算 |
| `src/data_asset_poc/task_verification/` | 独立任务解释、合同一致性、回答核验、任务授权与共享证据策略 |
| `src/data_asset_poc/` 下的服务模块 | 数据交付、可信审计、任务测量、视觉证据与同版本联合评估 API |
| `frontend/` | Vue / TypeScript 工作台、资产目录、可信与价值评估界面 |
| `scripts/` | 统一服务入口、工程检查及受资源监督的训练入口 |
| `tests/` | 算法、API、边界条件和无训练虚拟进程测试 |

## 安装与检查

使用 Python 3.10（本次验证版本）。建议在独立虚拟环境中安装所需依赖。

在另一台 Windows 电脑接手现有工作，请从[换机接续说明](docs/WINDOWS_HANDOFF.md)开始。里面列出了主分支的无训练自检、外部实验工具所在的 PR，以及四项实验各自可接续的步骤。

```sh
python -m venv .venv
# 激活虚拟环境后运行：
python -m pip install -r requirements.txt
python scripts/check_engineering.py --suite core
```

Web 服务使用独立依赖清单；其中 Pydantic 1 是当前 API 模型的运行要求。

```sh
python -m pip install -r requirements-web.txt
python scripts/check_engineering.py --suite web
python scripts/serve.py --help
```

创建位于源码目录之外的新空工作区，再启动本机服务：

```sh
python scripts/serve.py init --workspace ../data-asset-runtime --port 8040
python scripts/serve.py run --config ../data-asset-runtime/consumer.json --port 8040
```

初始化不会导入研究数据或连接外部服务。工作区保存本机运行身份和配置，不应提交到版本库；注册、交付节点及任务输入由使用者另行配置。先构建下述前端后，服务才能提供页面资源。

资源监督器当前支持 Windows Job Object。下述检查使用不会训练模型的虚拟工作进程，验证握手、超时、进程清理及预算限制；其他操作系统尚未完成该监督器的运行验证。

```sh
python -m pip install -r requirements-training.txt
python scripts/check_engineering.py --suite resources
```

## 前端

使用 Node.js 18 或更高版本及支持锁文件格式的 pnpm。

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm test
pnpm typecheck
pnpm build
```

开发服务器将 `/api` 请求转发到 `127.0.0.1:8040`。服务和前端仅绑定本机；具体配置方式见 `scripts/serve.py --help`。

## 数据与运行条件

仓库包含工程代码和软件测试夹具。运行数据、模型、私钥、个人资料及研究结果均不随源码发布。测试夹具用于验证软件行为，不能作为真实训练或现实认证结果。

未配置的服务、证据或任务测量保持不可用或未评估状态。用户应提供自己有权使用的数据和明确的任务配置；不能把缺少证据视为通过。训练入口要求输入清单、代码冻结、成员隔离及资源预检，默认不会启动训练，也不会下载模型或数据。

逐记录参考覆盖接口当前未启用，其兼容响应不代表完成内容审计。新证据登记、通用可信审计和同版本联合评估可分别使用。

哈希绑定证明字节和版本一致性，不证明内容真实；参考符合性与独立事实核验分开表达。数据价值取决于任务、模型和预算，测试通过不证明真实训练收益或预测目标已经达标。

协议标识、字段名、签名与摘要绑定精确版本。外部已有收据需要按当前接口重新建立，不能仅替换文本后当作已验证材料。

第三方依赖由包管理器获取，并遵守各自许可；不随仓库复制依赖目录。

## 贡献计算资源

社区实验工具已合入主分支。外部分类与回归工具另见 PR #18，具体实验使用对应 Issue 指定的提交。仓库目前暂未添加代码许可证，数据来源及材料公开范围见[发布说明](docs/PUBLICATION_BOUNDARY.md)。

首批任务包括Spambase、Concrete、Wine、Auto MPG、Ionosphere和Airfoil Self-Noise，每项固定三个种子。分类使用Logistic Regression、回归使用Ridge，保留同信息RF等选择对照；回归还包含条件Monte Carlo Data Shapley。任务使用公开评价数据，不宣称隐藏盲测。见[任务矩阵](docs/EXPERIMENT_TASK_MATRIX.md)和[贡献说明](CONTRIBUTING.md)。

安装独立的CPU实验依赖后，可先准备数据并检查，再执行一个种子：

```powershell
py -3.10 -m venv .venv
$Python = (Resolve-Path .venv\Scripts\python.exe).Path
& $Python -m pip install -r requirements-experiments.txt
& $Python scripts/experiments/check_env.py
& $Python scripts/experiments/prepare_data.py --task-id EXP-03 --seed 1103 --output ../community-data
& $Python scripts/experiments/run_task.py --task-id EXP-03 --seed 1103 --data-dir ../community-data --output ../community-results --max-workers 1 --timeout 300 --device cpu --dry-run
# 仅在上一步返回 DRY_RUN_READY、退出码为0后执行：
& $Python scripts/experiments/run_task.py --task-id EXP-03 --seed 1103 --data-dir ../community-data --output ../community-results --max-workers 1 --timeout 300 --device cpu
```

运行目录具有唯一run_id。提交前使用可信版本的检查器复算：

```powershell
& $Python scripts/experiments/verify_result.py --result path/to/run-directory --data-root ../community-data --output ../verification-report.json
```

当前贡献者实验与CI只面向Windows 10/11 64位。使用PowerShell、Python 3.10和Git，按[Windows逐步运行手册](docs/EXPERIMENT_RUNBOOK.md)操作；每个实验Issue也包含完整步骤。CPU工作进程默认串行，正式任务要求启动可用内存至少1.5 GiB，建议预留4 GiB；GPU不需要。Linux和macOS暂不列入本轮执行与验收范围，历史实现保留。

结果采用JSON/CSV和可复算的线性模型参数，不使用pickle。数值复算通过为REPRODUCED，科学验收仍需维护者独立复核。失败、超时和负结果都应保留。贡献者无需获得本地完整项目、个人资料或任何内部凭据。大结果不直接进入main，保存与提交方式见[RESULT_SUBMISSION](docs/RESULT_SUBMISSION.md)。
