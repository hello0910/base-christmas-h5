# 圣诞树 H5（60 款）GitHub 部署包

版本：v1.7.0（60 款，单文件版，二维码库已内嵌，无外部字体/资源依赖）

## 目录结构

```
christmas-h5/
  index.html    ← 全部页面（卖家目录 + 60 款 + 买家单款页 + 交付链接/二维码生成）
  .nojekyll     ← 让 GitHub Pages 原样发布，不要删
```

## 部署到 GitHub Pages（网页上传，最简单）

1. 登录 GitHub，新建一个仓库（Repository），名字随意，例如 `christmas-h5`，选 Public。
2. 进入仓库，点 `Add file` → `Upload files`，把本包里的 **christmas-h5 文件夹**拖进去上传，提交（Commit changes）。
   - 注意：是把文件夹拖进去，仓库里最终要有 `christmas-h5/index.html` 这个路径。
3. 仓库页面点 `Settings` → 左侧 `Pages`：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，文件夹选 `/ (root)`，保存。
4. 等 1–2 分钟，Pages 页面会显示你的站点地址，格式为：
   `https://<你的GitHub用户名>.github.io/<仓库名>/christmas-h5/`
   打开这个地址能看到卖家目录页，就是部署成功。

## 部署成功后（交付买家）

- 把上面的站点地址粘贴到页面「交付给买家」区的发布链接输入框，
  选款 + 填买家的 To/祝福/落款 → 生成买家专属链接和二维码，发给买家即可。
- 买家链接形如：`https://<用户名>.github.io/<仓库名>/christmas-h5/?tree=编号&v=1.7.0`
- 更新版本时：用新的 index.html 覆盖仓库里 christmas-h5/index.html 再提交即可，
  地址不变；买家链接带版本号参数，不会读到旧缓存。

## 注意

- GitHub Pages 在国内访问有时较慢或不稳定，买家主要在微信里打开时先自测一遍加载速度；
  若太慢，建议换国内静态托管（如腾讯云/阿里云对象存储、EdgeOne Pages 等），文件不用改，传同一个 index.html 即可。
- 仓库选 Public 时，源码对所有人可见可下载；介意源码被拿走的话，用私有仓库 + 其他静态托管部署。
