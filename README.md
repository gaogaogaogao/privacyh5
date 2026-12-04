# 桔子打卡隐私政策

静态中文网页。仓库根目录的 `index.html` 打开就是全文，不需要构建，不需要登录。

推送时只推本目录里的文件，不要推整个手表工程。`index.html` 必须在仓库根目录，旁边保留 `.nojekyll`。

1. 新建一个 **Public** 仓库。
2. 把 `index.html` 和 `.nojekyll` 放到仓库根目录并推送到 `main`。
3. **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`，文件夹选 **`/ (root)`**。
4. 打开 `https://<用户名>.github.io/<仓库名>/`，确认不用登录就能看到正文。

隐私权利说明在同一页的「你可以做什么」。若后台还有「隐私权利网址」，填 `https://<用户名>.github.io/<仓库名>/#rights`。
