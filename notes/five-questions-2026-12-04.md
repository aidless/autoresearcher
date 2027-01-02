# autoresearcher 五问审计（2026-12-04）

- 审计对象：`/home/liuzewen/F:\deepseek/autoresearcher`（HEAD `3274f56`，审计后 `18d6ff8`）
- 机器：load 20+，全部命令加 `nice -n 10`，无网络、无 GPU、无装依赖
- 方法：读 README/PREREG/段实现 → 跑实测（CLI 端到端、pytest、验收 20 题、篡改实验、性能采样）
- **环境警告（先看这条）**：本机 `pip` 里 editable 装的是**另一份** checkout `/home/liuzewen/autoresearcher`（2026-11-03，含 `workbench/`、`paper_*` 测试），本仓 `pyproject.toml:37-39` 只有 `testpaths`/`addopts`、`Makefile:7-8` 只写 `python3 -m pytest -q`，**没有 pythonpath 配置**。所以在本仓直接 `pytest` 会 import 影子包，测的不是本仓代码。下面所有测试/CLI 结论都在 `PYTHONPATH=src` 下重跑过（`python3 -c "import autoresearcher; print(autoresearcher.__file__)"` → `.../F:\deepseek/autoresearcher/src/autoresearcher/__init__.py`）。

## Q1 性能 ×100：不采纳（100× 原理不可达）

实测（`PYTHONPATH=src`，dry-run 离线）：

```
$ python3 -m autoresearcher.cli run --dry-run --topic "does the gate hold" --hypotheses 1 ... --out /tmp/ar2
status OK; claims 3; wall 3.20s
$ ... --hypotheses 3 --out /tmp/ar3
status OK; claims 3; wall 3.91s        # 边际成本 0.35s / hypothesis
$ python3 -c "import autoresearcher.pipeline"      → 1.40–1.89s（arx 0.80s、numpy 0.60s，-X importtime 实测）
$ timed: full pytest suite (107 tests)             → wall 96.59s
```

- 固定成本 ≈2.8s（import + numpy/arx + dry-run 模板），占 `--hypotheses 1` 那轮 3.20s 的 **87.5%**。
- 100× 意味着整轮 0.032s，低于单次 `import arx` 的 0.80s（`arx-kvnet` 未参与，此处只到 `arx.experiments`）。
- 唯一的真实成本是「每个 hypothesis 一个 python 子进程」：`/tmp/ar1/evidence/experiment-000.json` 里 `duration_s: 0.21553996700095013`，3 个假设 ≈0.65s。
- **采纳但不值得做的两个小项**：(a) `src/autoresearcher/segments/gate.py` 只为 `np.array(raw).astype(int)` 引入 numpy，可改纯 Python（但 import 时 arx 已把 numpy 拉进来，实测收益 0）；(b) 让 3 个 experiment 复用一个进程可省 ~0.65s（-18%），但这会破坏「实验在隔离子进程里跑、故障不带走主进程」的设计——**不采纳**。
- 结论：本仓不是性能问题；`benchmarks/bench_verify_chain.py`（39 行）才是该做性能的地方，它测的是 1e3 规模校验，本轮未跑（会被 Q1 的 100× 目标带偏）。

## Q2 删掉一半代码保留功能：不采纳

```
$ find src -name '*.py' | xargs cat | wc -l      → 2387
$ find tests -name '*.py' | xargs cat | wc -l    → 1826   (40.1%)
$ cat tools/*.py | wc -l                         → 146
$ cat eval/*.py | wc -l                          → 160
$ cat benchmarks/*.py | wc -l                    → 39
合计 4558 行；减半 = 2279 行。
```

- 逐模块引用计数（`grep -rn "<module>" src tools eval tests | wc -l`）**全部 >0**，最少的是 `cli`（2：`__main__` 与 tests）；零死代码。
- 删一半必然删掉 4–5 个段（S1–S8 各 ~100–200 行）或测试（1521 行），前者删功能、后者删证据 → 两类都作废。
- 唯一"可压"的是 `dryrun.py`（124 行）里 8 个段的模板函数与 `segments/` 的 dry-run 分支有形态重复，但那 124 行是**协议层**（每段必须有一个不带网络的确定性实现，测试才敢离线跑），删了就只能在有网机器上验证。**不采纳**。

## Q3 边界与漏洞：6 条实测（其中 1 条已修）

### Q3-1【高】链尾截断不可检测——删最后一条记录，所有校验都通过

```
$ python3 -c "rows=open('/tmp/ar_tr/claim_ledger.jsonl').read().splitlines(); open('/tmp/ar_tr/claim_ledger.jsonl','w').write('\n'.join(rows[:-1])+'\n')"   # 8 条 → 7 条，删 run_end
$ PYTHONPATH=src python3 -m autoresearcher.cli verify-ledger /tmp/ar_tr/claim_ledger.jsonl
OK  records=7                                              # rc=0
$ PYTHONPATH=src python3 tools/verify_claim_chain.py /tmp/ar_tr
PASS 1 … PASS 5    5/5                                    # rc=0
$ PYTHONPATH=src python3 -m autoresearcher.cli recompute /tmp/ar_tr
chain OK | reproduced 3/3 | mismatches 0 | unresolvable 0  # rc=0
$ grep -c "run_end\|records\|head" /tmp/ar_tr/gate_decisions.jsonl
0                                                          # 没有任何独立 head anchor
```

对比：删**前缀**（前 2 条）→ `BROKEN records=6` rc=1；删**中间**行 → `BROKEN records=7` rc=1。两者都是 arx 的 `verify_chain()` 逐行比 `hash` 与 `prev_hash`，链式校验只保证「留下的行前后自洽」，不保证「行没被拿走」。
README §4 只承认「能重写整个目录的人不可分辨」；**截断比重写便宜得多，且现有三个入口都判 OK**。采纳（未修，见待办 A1：`run_end.payload` 里写 `ledger_head` + `n_records`，第三方工具比对）。

### Q3-2【中，已修】`package` 不校验链——篡改过/截断过的 run 照样打包

修前实测：

```
$ PYTHONPATH=src python3 -m autoresearcher.cli package /tmp/ar_t      # 篡改过一条 claim 的 ledger
archive  /tmp/ar_t/submission.zip
sha256   e812a04cfa026d9285bc922b6168a0be3f52008d1c424503c7b9a14394fe9aee
rc=0
$ ... /tmp/ar_tr                                                     # 截断过（7 条）
archive … sha256 3c546b106d5c61c45d3a323846019a7d25cc8124e69e4285cb6ec0cf07cb3467  rc=0
```

原因：`src/autoresearcher/package.py:50-52` 只检查四个文件存在。修法（commit `18d6ff8`，见 Q5）后：

```
$ PYTHONPATH=src python3 -m autoresearcher.cli package /tmp/ar_t; echo rc=$?
cannot package: the claim ledger's hash chain does not verify (records=8, tail=a54a59f37f09)
rc=1
$ ... /tmp/ar1 → archive  /tmp/ar1/submission.zip
                sha256   ab05e0ccfbbf0c980ae5035faac95c0238ade6e6677ce87a7a0affc4fb0cb1fa   rc=0
```

注意：这条护栏只覆盖**ledger 链**，不覆盖 evidence 文件内容（`verify_ledger_file` 只调 `verify_chain()`，不重算 `evidence_sha256`）。evidence 被改仍能打包——那是第三方工具 check 3 的职责。

### Q3-3【中】空 ledger 的两个入口判定相反

```
$ PYTHONPATH=src python3 -m autoresearcher.cli verify-ledger /tmp/ar_emp/claim_ledger.jsonl
OK  records=0                                     # rc=0
$ PYTHONPATH=src python3 tools/verify_claim_chain.py /tmp/ar_emp
FAIL  1. the ledger's hash chain verifies  (records=0 (an empty ledger verifies vacuously; a run that recorded nothing is not a run))
3/5                                               # rc=1
```

第三方工具是对的，README「An empty ledger is not a pass」对工具成立；但 CLI 的 `verify-ledger` 是两个字的 `OK`，人读会被误导。采纳：CLI 在 `records==0` 时输出 `OK records=0 (empty: not a run)` 或直接 exit 1。

### Q3-4【中】百分比写法被 ⑦ 误判为「编数字」

`src/autoresearcher/audit.py:21` 的 `NUM_RE = re.compile(r"[-+]?\d+\.\d+")` 只认小数；`audit.py:66-78` 的容差是「末位半个单位」。实测把 ledger 里的 0.9475 在 `draft.md` 里改一种写法：

```
0.948   → PASS 5. (ok)                   # 显示精度内，设计如此
0.95    → PASS 5. (ok)                   # 同上
94.75%  → FAIL 5. (uncovered: 94.75)     # 合法百分比写法被拒
3       → PASS 5. (ok)                   # 整数容差 0.5
```

人写稿子写「94.75%」完全正常，⑦ 会因此拒绝一份可发表的 run。采纳（待办 A2：`numbers_in_text` 额外把 `NN.N%` 归一成 `NN.N/100` 再比）。

### Q3-5【高，环境】仓库旁边有一份同名影子 checkout，`pytest` 安静地测它

```
$ readlink -f /home/liuzewen/autoresearcher   → /home/liuzewen/autoresearcher   # 真目录，非符号链接，2026-11-03
$ python3 -c "import autoresearcher; print(autoresearcher.__file__)"
/home/liuzewen/autoresearcher/src/autoresearcher/__init__.py                     # 不是本仓！
$ diff -r --brief src /home/liuzewen/autoresearcher/src | grep -v pycache
Only in /home/liuzewen/autoresearcher/src/autoresearcher: workbench              # 影子包还多一个模块
```

后果：`cd 本仓 && python3 -m pytest tests -q` 会 import 影子包并「全过」；`python3 -m autoresearcher.cli …` 跑的也是影子包。修正后实测：`PYTHONPATH=src pytest tests -q` → **107 tests, rc=0, wall 96.59s**（`-o addopts="" --co -q` 显示 `107 tests collected`）。
采纳（待办 A3：`pyproject.toml` 加 `pythonpath = ["src"]`，`Makefile` 每个目标前加 `PYTHONPATH=src`；顺带删或另名化 `/home/liuzewen/autoresearcher` 的 editable 安装）。

### Q3-6【低】「可复现」的边界：两次 dry-run 的 ledger 哈希全不同

```
$ diff /tmp/ar1/claim_ledger.jsonl /tmp/ar12/claim_ledger.jsonl | grep '^<' | wc -l
8            # 8 条记录全部不同（duration_s / entrypoint 绝对值进了 payload）
$ PYTHONPATH=src python3 -m autoresearcher.cli package /tmp/ar1   # 同一 run 连打两次
ab05e0cc… / ab05e0cc…   # 相同 → 档案级 byte-identical 成立（README 这条是真的）
```

`/tmp/ar1/evidence/experiment-000.json` 里 `duration_s`、`entrypoint: "/tmp/ar1/experiment-000.py"` 都是执行具体性。所以 ledger 是**执行记录**而不是**可重算产物**：陌生人能验「这份记录自洽、门决策可从记录重推」，不能验「同样的实验会得到同样的数」。README 的措辞（§2 说「re-derives every gate decision from the evidence files」）是准确的，但「reproducible」这个词在 §0 摘要里容易读宽。采纳：待办 A4（ledger 里把 `ts/duration/entrypoint` 挪出被 hash 的 payload，或提供 `semantic_digest`）。

其余边界（已测/未测，如实标注）：
- 篡改 draft 数字 → 工具 `FAIL 5. (uncovered: 0.9999)` 4/5 rc=1 ✅
- 篡改 ledger 行 → `BROKEN records=8` rc=1、`recompute` rc=1 ✅
- 篡改 evidence 文件 → tests 里有 `test_altering_an_evidence_file_fails_the_hash_check`；**我来独立复现**（tools/verify_claim_chain.py 是脚本不是模块，复现要另写 20 行）→ 记为未独立验证。
- `arx-researcher` 是 git 依赖（`pyproject.toml` 的 `git+https://github.com/aidless/arx.git@24845f2`）：离线装机不可行，本机已装 0.3.0 才能跑。README 没写这条前提。

## Q4 假设无限时间，重新审视方案：5 条

1. **补 head anchor**（Q3-1）：`run_end.payload` 写 `{"ledger_head": "<第 1 条 hash>", "n_records": 8}`，`verify_claim_chain.py` 的 check 1 增加「记录条数 == n_records 且 head 一致」。这是唯一的结构性缺口，其余篡改都已可检测。
2. **打包即验收**（Q3-2 已做一半）：`package_run` 再调一次 evidence 重哈希（把工具 check 3 抽成 `claim.verify_evidences(run_dir)`），让档案本身不可能带着坏证据出门。
3. **把「可复现」定义清楚**（Q3-6）：目标若是「陌生人重跑得同数」，ledger 只能存语义值 + seed + 脚本 sha；目标若是「陌生人验证这份记录」，现在的设计就够，只需把 README 里 reproducible 改成 verifiable。
4. **⑦ 的数字规则写进文档**（Q3-4）：覆盖规则、容差、百分比归一三条写进 README 的「How a number is checked」小节——现在只在 `audit.py:66-78` 的 docstring 里，作者写稿时根本看不到。
5. **单入口 + 可复现的测试入口**（Q3-5）：`pyproject` 加 `pythonpath`；README 的测试段落写 `PYTHONPATH=src python3 -m pytest`，并给 `python3 -c "import autoresearcher; print(autoresearcher.__file__)"` 作为自检——一行命令就能发现测错了对象。
6. **不做**：不引入 LangGraph/编排框架。8 段 + 3 门 + 1 账本是一个 651 行的显式流水线，换成图框架只会把「门是唯一通道」变成框架行为，测试成本上升、可读性下降。

## Q5 顶级工程师打磨一遍：本轮实际做了什么

改了 2 个文件，commit `18d6ff8`（只本地提交，未 push）：

```
$ git show --stat --oneline HEAD
18d6ff8 fix(package): refuse a run whose claim ledger chain does not verify
 src/autoresearcher/package.py | 13 ++++++++++++-
 tests/test_package.py         | 13 +++++++++++++
```

- `src/autoresearcher/package.py`：`missing` 检查后插入 6 行——`verify_ledger_file(run_dir / "claim_ledger.jsonl")` 失败即 `raise ValueError("the claim ledger's hash chain does not verify (records=…, tail=…)")`；同时去掉 `package_run` 与 `cli.py:120` 叠出来的 `cannot package: cannot package:` 双层前缀（原来缺文件时也是双前缀）。
- `tests/test_package.py`：新增 `test_packaging_a_run_whose_chain_does_not_verify_is_refused`——跑一次 good run，改一条 `claim` 行的 `metrics`（保留旧 `hash`），断言 `pytest.raises(ValueError, match="does not verify")`。
- 验证：`PYTHONPATH=src python3 -m pytest tests/test_package.py -q` → 8 passed；`PYTHONPATH=src python3 -m pytest tests -q` → 107 passed, 96.59s；`PYTHONPATH=src python3 eval/run_cases.py` → **20/20 cases passed**（验收标准未动）。
- 没动的（有意）：`segments/gate.py` 的 numpy（收益 0）、test 里加 pythonpath（属环境修复，见待办 A3）、head anchor（改的是协议，需要先改 PREREG 的验收题）。

## 本轮新增待办

| # | 待办 | 依据 | 验收方式 |
|---|---|---|---|
| A1 | `run_end` 写 `ledger_head`+`n_records`，工具 check 1 比对 | Q3-1：截断 5/5 PASS | 删末条后 `verify_claim_chain.py` 必须 rc=1 |
| A2 | `audit.numbers_in_text` 归一 `NN.N%` → `/100` | Q3-4：`94.75%` 被判 uncovered | 新增 1 条测试：draft 写百分比、ledger 存小数 → check 5 PASS |
| A3 | `pyproject` 加 `pythonpath=["src"]`；`Makefile` 加 `PYTHONPATH=src`；处理影子包 `/home/liuzewen/autoresearcher` 的 editable 安装 | Q3-5：默认 `pytest` 测的是影子包 | 在无 PYTHONPATH 时 `pytest` 内 `autoresearcher.__file__` 指向本仓 |
| A4 | 把 `ts/duration/entrypoint` 移出 ledger hash 或加 `semantic_digest` | Q3-6：两次 dry-run 8 行全不同 | 同 seed 两次 dry-run 的 semantic_digest 相同 |
| A5 | `verify-ledger` 对 `records==0` 明确报「not a run」 | Q3-3：CLI 输出 `OK records=0` | 空文件 rc=1 |
| A6 | `package_run` 同时验 evidence 哈希（抽 `claim.verify_evidences`） | Q3-2 只堵了 ledger | 改 evidence 后 `package` rc=1 |
| A7 | README 写清楚「verifiable ≠ 可重算」+ arx git 依赖需要网络 | Q3-6、Q3-5 | 文档 diff |
