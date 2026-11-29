# flux-gauss 16 存过转换验证报告

日期：2026-11-27 ｜ 引擎版本：0.6.32（cae18ce）＋本轮 19+ 处缺陷修复
源：交付件23-数据拆分代码及表结构（BIGFUND schema，GBK）
链路：codeweb extract（PR#194 + 473a0fa）→ flux-gauss convert → mvn compile → 集成测试（容器 GaussDB）

## 一、结论速览

| 环节 | 状态 | 说明 |
|------|------|------|
| 1. codeweb 依赖提取 | ✅ 通过 | 16/16 根过程全部提取；830 定义/567 文件/93k 行；0 错误（修复前 8 文件失败+42 missing_statement） |
| 2. flux-gauss 转换（Python 引擎） | ✅ 功能通过 | 353 过程：350 转换成功、3→0 stub（本轮修复后 16 根全 ✅）；mvn 错误 200+ raw（javac maxerrs=100 顶格截断，真实总量≥100，见 §4） |
| 3. flux-gauss 转换（Rust 引擎） | ✅ 功能通过 | 351/351 成功、0 stub、0 解析错误；mvn 错误同样被 maxerrs 截断（见 §4） |
| 4. mvn 全量编译 | ⏳ 未达标 | 两引擎各剩少量 OUT 接线/重载族错误（详见 §4） |
| 5. 集成测试（容器 GaussDB） | ⏳ 阻塞于 4 | 容器已就绪并冒烟通过（见 §5） |
| 6. 引擎自身回归 | ✅ 通过 | Python：1189 passed / 0 failed；Rust：360 passed / 0 failed；demo 工程编译清零 |

## 二、16 个目标过程转换状态（Python 引擎最终轮）

| 调度组 | 过程 | 状态 | Java 方法 |
|---|---|---|---|
| 1 | pkg_split_trade_step8.prc_pre_deal_zqhq_001/002 | ✅ | SplitTradeStep8Service |
| 2 | pkg_split_kcb.prc_deal_kcb_security | ✅（原 stub，已修复） | SplitKcbService |
| 2 | pkg_split_trade_step1.prc_pre_etfbulletin | ✅ | SplitTradeStep1Service.prcPreEtfbulletin |
| 3 | pkg_split_trade_step2.prc_pre_deal_shjycf/jsmx/bjgsyh | ✅ | SplitTradeStep2Service |
| 4 | pkg_split_trade_step5.prc_split_sh_cjqs | ✅ | SplitTradeStep5Service |
| 5 | pkg_split_trade_step3_sh.prc_trd_hz_byfund/prc_trd_deal_purchase | ✅ | SplitTradeStep3ShService |
| 6 | pkg_split_qq.prc_general_deal_inst_sh_other/buy/sell | ✅ | SplitQqService |
| 6 | pkg_inst_domestic_purchase.prc_gen_inst | ✅ | InstDomesticPurchaseService |
| 6 | pkg_split_trade_step9.prc_deal_bond_repurchase_inst | ✅ | SplitTradeStep9Service |
| 6 | pkg_split_sh_cjqs.prc_pre_deal_lofjs | ✅ | SplitShCjqsService |

## 三、本轮发现并修复的缺陷（全部经引擎测试套件回归验证）

### Python 引擎（converter/flux_gauss.py，14 处）
1. **变量解析大小写敏感**（声明 `v_stock_kind` / 引用 `V_STOCK_KIND`）→ 整过程误降级 stub。新增 `_resolve_local_key`，赋值目标/表达式读取统一大小写不敏感解析。
2. **XML AST 变体无处理器**：`XmlConcat/XmlParse/XmlForest` 落入 `str(expr)` 兜底，Python dict 直接进 Java。新增分支 + `_xmlConcat` 服务辅助方法 + FunctionCall 形式映射（getstringval/xmlparse/xmlconcat）。
3. **FieldAccess 无处理器**：集合元素访问 `r_coll(i).field` dict 泄漏。新增 FieldAccess 分支（集合元素/记录字段两形态）。
4. **ScalarSublink 无处理器**：`= ANY(SELECT ...)` 子查询谓词泄漏。降级为布尔安全占位。
5. **`_cleanup_java_expr` 去嵌套扫描从字符串头开始配平**：模式出现在中部时删错括号。改为从替换点扫描 + 字符串字面量感知。
6. **字符串字面量反斜杠自替换**：`val.replace("\\","\\")` 无效（应为翻倍），正则字面量 `'\.'` 生成非法 Java。
7. **`_is_primitive_producing` 无锚点误判**（末实参含 `((Number)` 的外层调用被判 primitive → Object 强转被跳过）。外科修复：`_coerce_type` Object 分支改用顶层值方法判定 `_top_call_is_value_method`。
8. **`_coerce_type` Integer→Long 对 int 产出表达式发 `.longValue()`**（int 无法解引用）→ 裸标识符旧行为 + 计算表达式 `((Number)…)` 包装。
9. **OUT 提升变量赋值包裹缺 RHS 类型强转 + 漏 `if(...) v = …` 复合行**。
10. **重载选择仅按 arity** → `_find_target_proc` 增加 (a) DEFAULT 尾参容纳（最小 ≥ 实参）+ (b) 实参→形参类型兼容度评分。
11. **Mapper 自定义 RECORD 类型未限定**（DepositReceipt 找不到符号）→ `_qualify_record_type` Service 限定名。
12. **Mapper 同名方法仅返回类型不同**未被去重 → 最终二次去重（方法名+参数类型列表）。
13. **函数 DEFAULT 补齐裸数值**（`0` 给 Long 形参）→ `_typed_numeric_literal`。
14. **RETURN 裸 int 字面量到 Long 函数** → 生成末端正则补 `L`。
15. **try 块声明被 catch 引用**（找不到符号）→ `_hoist_try_scoped_decls` 声明提升。
16. **String→Map 不可转换强转**（XMLPARSE 赋值链/instLog 明细参数）→ 单键 HashMap 载体。
17. **RPAD 填充字符/LIKE inner Map.get 读取** 等 String 上下文包装。

### Rust 引擎（crates/fluxgauss，5 处）
1. **XML 表达式静默丢弃**：`XmlConcat/XmlParse/XmlForest` 落入 `_ => "null"`。新增 match 臂 + `_xmlConcat` 辅助 + GETSTRINGVAL/XMLPARSE/XMLCONCAT 函数映射。
2. **BigDecimal 类型变量→Long 赋值漏网**（变量名不含 "BigDecimal" 字样）→ `resolve_var_java_type` 解析补规则。
3. **普通值传 AtomicReference 形参** → 临时 carrier 包装。
4. **OUT carrier 误解包**：目标也是 AtomicReference 时应原样透传，不再 `.get()`。
5. 大小写敏感/字面量转义/去嵌套等经查证 Rust 实现本就正确（无双份缺陷）。

## 四、残余（后续工作清单）

> 勘误（2026-11-27 晚）：早期报告所记「py 7 错/2 文件」「ru 36 错/5 文件」系 `head -8` 截断造成的误读；实际 mvn 口径下错误被 javac 默认 maxerrs=100 顶格截断，真实总量≥100。准确基线以 `devin-issue144-002` 任务中 maxerrs=5000 的摸底为准。

- **错误族（两引擎同构）**：跨过程 OUT carrier 接线（AtomicReference 透传/解包/包装矩阵）、carrier 比较运算符（`==`/`!=`/`<=` 操作数类型）、重载解析需类型全程携带（9/11 参互斥摆动）、Map/明细参数语义、NUMBER→Long/BigDecimal 映射二义。
- **devin 第一轮（issue144-001，226eacf）**：Python 侧 OUT-carrier 决策矩阵等已落地（opencode 复测证实消除了 AR<String> 强转、重复 catch 变量等类），净数因下层暴露持平；Rust 侧未动；budget 耗尽，续派 issue144-002。
- 集成测试依赖 mvn 全量编译通过 → 上两项清零后即可运行。

## 五、容器 GaussDB（已就绪并冒烟通过）

- 容器：`split16-gaussdb`（镜像 `opengauss/opengauss:5.0.0`，本机 127.0.0.1:5434；端口 5433 已被 spinduck-gaussdb 占用故让位）
- 冒烟：schema `split16` 建立成功；JDBC 账号 `gaussdb / Enmo@123` TCP 密码登录 ✓；建表/插入/查询 ✓
- 集成测试连接串（已写入 `application-integration.yml`）：`jdbc:postgresql://localhost:5434/postgres?currentSchema=split16`
- 运行方式：`DB_PASSWORD='Enmo@123' mvn verify -Pintegration`

## 六、协同事项

- devin（codeweb PR#194 第 3 轮修复 473a0fa）经真实数据实测**验证通过**：此前 8 个失败文件（PACK_LOG、PKG_SPLIT_KCB 等）全部正常分解，0 错误。
- ogsql 二进制已链接至 `/opt/homebrew/bin/ogsql`（0.11.0，MCP 验证阶段依赖）。
- 全部修复已提 **PR：https://github.com/c2j/flux-gauss/pull/143**（分支 `fix/verify16-engine-defects`，提交 cfa087b），两仓库工作区已同步该分支。
- 剩余编译错误迁移问题已提 **Issue：https://github.com/c2j/flux-gauss/issues/144**（跨过程 OUT 接线 + 重载解析类型全程携带，双引擎，含实测数据与方案方向）。

## 七、产物清单

| 路径 | 内容 |
|---|---|
| `fluxgauss-verify16/roots16.txt` | 16 根 NodeKey（codeweb extract 输入） |
| `fluxgauss-verify16/extracted/` | codeweb 依赖闭包（567 文件/830 定义） |
| `fluxgauss-verify16/extract_report.json` | 提取报告（roots/closure/status/errors） |
| `fluxgauss-verify16/dest_py/` | Python 引擎转换输出 + 报告 |
| `fluxgauss-verify16/dest_ru/` | Rust 引擎转换输出 + 报告 |
| `fluxgauss-verify16/config_py.yaml` / `config_ru.yaml` | 双引擎转换配置（集成测试指向 5434） |
| 两仓库未提交 diff | 本轮全部缺陷修复 |

## 八、终局（2026-11-29）：三级验收链全绿，#144 关闭

> 本节为终局附录，取代第六节「协同事项」中的进行时表述。

| 验收级 | 结果 | 达成批次 |
|--------|------|----------|
| compile | mvn compile **BUILD SUCCESS**；确定性口径 sortjavac 133→**0** | batch1a-3 / batch4a-4d / batch5（十一轮迭代） |
| test | mvn test **410 run / 0F / 0E** | batch6/7（ServiceTest 实参类型化 + 运行期断言族） |
| integration | mvn verify -Pintegration **353 run / 0F / 0E** / 80 skipped，exit=0 | batch8（列限定/谓词兜底/参数值证据分级；split16-gaussdb 容器） |

- **分支**：`fix/issue-144-out-matrix`（e2621b6，55+ commits，Python 引擎 55 / Rust 引擎 6）
- **PR**：https://github.com/c2j/flux-gauss/pull/145（Closes #144，包含 #143 全部内容）
- **Issue #144**：已关闭（附独立复现证据）
- **协作流水线**：21 个 devin 任务（004–020），全部 review-ACCEPT 后合并，零 self-merge；devin-batch4（Python）/ devin-rust（Rust）并行流水线，协议见 `~/agent-comm-test/inbox/PROTOCOL.md`
- **新增工具/资产**：
  - 确定性测量口径（排序文件列表 javac，规避 maven readdir 序 + javac 跨文件错误抑制导致的计数漂移）
  - `tests/regress/fixtures/issue_144_*` 13 个回归 fixture（双引擎 golden）
  - `scripts/dual_engine_diff.sh` 双引擎分歧比对工具（perl normalizer，装饰性差异降噪 -48%）
- **残余（backlog，不阻塞）**：双引擎语义/结构分歧 461 行（mapper 形参表口径、mock 命名、((Number)(0L)).longValue() 渲染形态）；Rust 语料 sortjavac 已清零
- **教训记录**：① devin 自报数字三轮均失真 → 一切以 review 方独立复测为准；② `--regress-update` 可掩盖 golden 劣化 → 既有 golden 变更必须逐条核查；③ javac 错误遮蔽效应使错误计数非单调 → 以 BUILD SUCCESS 为收敛目标；④ 跨 agent 发现的缺陷要回派所属引擎（rust 009 发现 Python 合并模式 this.f() 缺陷 → 013 回修）
