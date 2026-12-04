# beework-e2e-fixture

BeeWork 端到端测试用的静态测试页，由 GitHub Pages 发布。源文件在团队的测试仓库里，由那边的发布脚本同步过来，不要在这里直接改。

页面不含任何密钥。运行编号通过网址参数传入；提交记录发到 webhook.site 上的临时地址。

`form.html` 是表单页；`products.html` 是真实工作案例 REAL-WEB-EXTRACT 用的商品表（15 行虚构商品，页面显示网址里的 `run` 参数，不向任何地方发请求）。两个页面放在同一个目录，改完都要运行发布脚本。
