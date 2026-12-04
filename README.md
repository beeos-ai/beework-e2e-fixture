# beework-e2e-fixture

BeeWork 端到端测试用的静态测试页，由 GitHub Pages 发布。源文件在团队的测试仓库里，由那边的发布脚本同步过来，不要在这里直接改。

页面不含任何密钥。运行编号通过网址参数传入；提交记录发到 webhook.site 上的临时地址。

`form.html` 是表单页；`products.html` 是真实工作案例 REAL-WEB-EXTRACT 用的商品表（15 行虚构商品，页面显示网址里的 `run` 参数，不向任何地方发请求）。两个页面放在同一个目录，改完都要运行发布脚本。

`data/` 是真实工作案例要下载的输入文件，全部虚构，不含真实个人信息（没有手机号，邮箱只用 example.com）：`orders-2026q3.csv`（REAL-CSV-DOWNLOAD）、`app.log`（REAL-LOG-TRIAGE）、`inventory.json`（REAL-JSON-TRANSFORM）、`policy.md`（REAL-DOC-SUMMARY）、`contract-v1.md` 和 `contract-v2.md`（REAL-COMPARE-VERSIONS）。场景卡里的期望值是按这些文件算的：改了文件就要重算并改卡片，`npm test`（test/real.test.mjs）会对照检查。场景提示里用 `{FIXTURE_DIR}data/<文件名>` 引用，`{FIXTURE_DIR}` 是表单页所在目录。
