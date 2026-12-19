# codex-devflow

一个给 **Codex** 用的 Agent Skill：让 Codex 当总指挥，按「构思 → 派工 → 审查 → 验收」的流程，把开发任务分给 Claude Code 或 DeepSeek Harness（`dsh`）执行。

执行者只负责按简报动手，遇到规则未覆盖的例外、范围变化或阻塞，把证据和要决定的问题交回 Codex；最后由 Codex 亲自审查差异、运行验收检查并复盘。

## 适用场景

- 让 Codex 负责方案、拆任务、审查和最终验收
- 明确把实现交给 Claude Code 或 DeepSeek（`dsh`）
- 批量、规则明确的改动（例如按样例迁移、按用例补测试）
- 在 Codex 里输入 `$codex-devflow` 触发

## 流程一览

1. **立项与定案**：读项目约定、相关代码和测试，把需求整理成可验证的结果，为每项验收指定测试命令或人工检查。
2. **选人并派工**：按任务特点挑执行入口——规则明确的批量改动默认走 `dsh`；适合 Claude Code 的走 Claude Code；小而确定、派工不划算的改动 Codex 自己做。默认一次只派一个写入任务。
3. **审查、修正与验收**：Codex 对照需求和实际 diff 审查，亲自跑验收检查，问题按最多两轮修正处理。
4. **任务后复盘**：结合返工和实测结果判断分工是否划算，有证据且可复用的经验当轮写回本技能。

## 安装

把整个目录放到对应工具的 skills 目录：

**Codex**

```powershell
git clone https://github.com/George1-3/codex-devflow.git "$env:USERPROFILE\.codex\skills\codex-devflow"
```

**Claude Code / 其他支持 Agent Skills 的工具**

```powershell
git clone https://github.com/George1-3/codex-devflow.git "$env:USERPROFILE\.claude\skills\codex-devflow"
```

## 目录结构

```
codex-devflow/
├── SKILL.md                      # 技能主体：流程、选人规则、审查与复盘
└── references/
    └── windows-workers.md        # Windows 下调用 Claude Code / dsh 的具体命令
```

## 说明

- `references/windows-workers.md` 里的 CLI 参数以本机 Windows 环境为准，换环境或 CLI 版本后先用 `--help` 核对。
- 技能里的入口路径、路由和模型名都可按自己的环境调整。
