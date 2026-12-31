# FX EVO 接手卡 · librime

只要说「读取 AGENTS.md，按规范同步 FX EVO」即可。提交 SHA 由 Git 查询，标题编号是功能标识而非固定哈希。

- 上游 `SandyYuR/librime:zhongzhou` → 个人镜像 `sevengod007/librime:zhongzhou`，仅允许普通快进；若上游重写历史则停下比较实际补丁和文件树，另行确认。不要操作 docs、site、投稿分支或其他仓库。
- 个人开发分支 `fx-evo` = 主线 + 以下线性补丁。冻结 `fx-base` 不改名、不提交、不推送。用户特意要求其他操作时另行核对授权。
- 新机器先 `git clone -b fx-evo https://github.com/sevengod007/librime.git`，进入仓库。推荐完整历史、Python 3.9+、Git 2.45+。新窗口不要假设 origin 指向个人仓库。

## A · 个人独有，按编号维护

- FX-01：按 translator 缓存 `xlit_reverse_` 逆向映射，不跨方案复用。
- FX-02：字母和数字音节栏、字面标签、尾部数字处理及测试，保留九键原生行为。
- FX-03：`_single_first` 在菜单过滤后对最终候选重排，仅同次合成生效；保留 engine、menu 和测试。
- FX-04：API 30、arm64-v8a + x86_64、host_tests、个人 SDK 打包工作流和来源清单。上游会重放补丁；需查真实 rime/librime 基线，不能只照抄 manifest 或始终沿用旧值。
- FX-05：本维护规范与脚本。普通定制 librime 不是 amzxyz/librime-evo。

### 必须逐项保留的细节

- FX-01/02：按方案隔离缓存；字母与数字输入不串用，覆盖合并键、混输、已确认数字前缀后的字母、字面标签和尾调，不凭空构造缩写。
- FX-03：候选过滤后再识别单字，按需加载，保留词组和原候选学习信息，不额外去重；合成结束复位，关闭时保持原排序。两个 SingleFirst 集成用例位于 FX-02 的 script_translator_tab_test.cc，依赖 FX-03，不单独验收中间提交。
- FX-04：保留两 ABI 链接验证、来源锁、文件摘要和独立打包。已发标签保留其构建时 SHA，不因重组而移动。

## B · 主线已包含，核查行为而非重复移植

- zhongzhou 下游的条件消歧、重复音节查询缓存、九键音节排序/模糊与字面死路处理、候选删除刷新、学习事务、映射一致性、部署指纹和恢复清理随主线继承。区分通用查询缓存与个人逆向代数缓存。主线重放时看实际源码，不以提交号消失判断丢失。

## C · 主动变化及已知限制，不能擅自恢复

- API 23 四 ABI → API 30 双 64 位，不恢复 32 位产物或上游按标签自动发版。构建完成不等于公开发布。fx-base 冻结，不以 fx-evo 名称推断已切到另一引擎家族。

## 同步流程

1. 先看 `git status -sb`、`git worktree list`、分支、远端归属和 Actions/待发 SDK。不要覆盖脏树、隐式 stash 或打断在途发布；记录正在构建的原始提交。新功能用 `FX-编号 中文说明` 独立提交，同步维护本清单及检查；避免 merge 提交。原有功能的后续调整可以沿用对应编号。
2. `python3 tools/fx/sync.py check` 离线检查关键标记；`python3 tools/fx/sync.py plan` 只抓取两端到隔离引用，输出旧 EVO、旧主线、上游、共同基线和交集，不修改工作区或服务器。浅克隆缺祖先时先补历史。若发现旧结构、非快进或本地私有改动，先停下解释，不得自动重置。
3. 获准本地整理后运行 `python3 tools/fx/sync.py prepare`，自动重查并在旁边新建 review 工作区，仅重放个人补丁。若已同步则不新建。冲突、空提交或检查失败时停在副本；只在副本中查看 `git status`、`git rebase --show-current-patch`，按功能融合后指定文件 `git add`，再 `git rebase --continue`；必要时只在副本 `git rebase --abort`。不要全选 ours/theirs 或盲目 skip。
4. 核验上游是候选祖先，比较 `git range-diff 旧基线..旧EVO 新主线..候选`、`git diff 新主线 候选`、候选提交次序及 `python3 tools/fx/sync.py check`。脚本只查关键标记，不证明行为正确。按变更和用户要求选择测试，默认不重复长回归，不声称真机通过。报告变更、遗漏风险、待处理冲突与实际验证。
5. 脚本永不推送。获明确授权后复核三条 SHA 与审阅时一致，主线只快进，EVO 若改写须用户明确批准，限定 `--force-with-lease=refs/heads/<EVO>:<审阅时远端旧值>`，显式候选 SHA 和完整目标引用，不用裸 force，不自动更新 lease。若两条都需更新，优先同仓原子推送，禁止推到上游。远端有变化即停。回读远端；确认本地原分支仍干净且指向原旧值后才用 `git reset --keep` 对齐已核验的新值，检查 tracking；不碰其他人的 worktree。

## 跨仓 SDK 交接

只有获准构建和发布才操作。先检查 `sevengod007/librime` 的 `fx-evo` 同 SHA 的 Android SDK 工作流及既有 Release，防止重复派发。重写历史前确认排队任务和已发布标签的归属；不得把旧产物冒充新提交。双 ABI、宿主测试和打包成功后核对 `sdk-manifest.json`、源码、官方基线、工具链、依赖、文件清单、链接测试、SHA256SUMS。用对应原始源码提交打唯一 `android-sdk-日期-fx-evo-序号` 标签，上传 ZIP、清单和摘要，默认预发行、不设 latest。公开回下载确认后才单独更新中州鹅个人 EVO `native/rime-sdk.lock.json` 的 tag、sha256、librime_commit、upstream_commit；保留个人仓库、文件名和双 ABI。只推授权范围，观察前端 CI，不发布 APK。若只是历史整理，源码未变不必重发 SDK，不改旧标签。
