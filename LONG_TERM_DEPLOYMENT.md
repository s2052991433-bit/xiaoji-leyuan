# 小鸡乐园官网长期上线操作说明

这份说明适合不会代码的人照着操作。目标是获得一个长期有效的网址，而不是临时预览链接。

## 你要上传哪个文件夹

只上传这个文件夹里的内容：

```text
github-pages-site/
```

不要上传外层的“小鸡乐园”整个文件夹。外层里面有临时上传工具、日志、压缩包和本地服务脚本，长期官网不需要它们。

## 方案一：GitHub Pages，推荐

GitHub Pages 适合当前这种纯 HTML + CSS + JavaScript 静态官网。免费账号也能用，但建议仓库设为 Public。

### 第一步：注册或登录 GitHub

1. 打开浏览器，进入：

```text
https://github.com
```

2. 如果你没有账号，点击右上角 `Sign up` 注册。
3. 如果你已经有账号，点击右上角 `Sign in` 登录。

### 第二步：创建仓库

1. 登录后，点击右上角的 `+`。
2. 选择 `New repository`。
3. `Repository name` 填：

```text
xiaoji-leyuan
```

4. 选择 `Public`。
5. 不要勾选 `Add a README file`。
6. 点击 `Create repository`。

### 第三步：上传官网文件

创建仓库后，GitHub 会进入一个空仓库页面。

1. 找到页面里的 `uploading an existing file` 链接并点击。
2. 打开电脑文件夹：

```text
github-pages-site/
```

3. 进入 `github-pages-site` 文件夹里面。
4. 选中里面的所有文件和文件夹。
5. 拖到 GitHub 上传页面。

你需要上传的内容包括：

```text
index.html
404.html
robots.txt
sitemap-template.xml
.nojekyll
.gitignore
vercel.json
README.md
LONG_TERM_DEPLOYMENT.md
css/
js/
pages/
assets/
```

6. 等文件上传完成。
7. 页面下方 `Commit changes` 区域保持默认即可。
8. 点击绿色按钮 `Commit changes`。

### 第四步：开启 GitHub Pages

1. 进入仓库页面。
2. 点击顶部菜单的 `Settings`。
3. 左侧找到 `Pages`。
4. 在 `Build and deployment` 里找到 `Source`。
5. 选择：

```text
Deploy from a branch
```

6. 在 `Branch` 里选择：

```text
main
```

7. 文件夹选择：

```text
/ (root)
```

8. 点击 `Save`。

### 第五步：等待生成网址

GitHub Pages 通常需要几十秒到几分钟。

你回到 `Settings` -> `Pages` 页面，看到类似这句话就成功了：

```text
Your site is live at https://你的用户名.github.io/xiaoji-leyuan/
```

这个地址就是长期有效的网址。

## 方案二：Vercel，适合更省心的自动部署

Vercel 也可以免费部署静态官网，但建议先完成 GitHub 上传，因为 Vercel 最方便的方式就是导入 GitHub 仓库。

### 第一步：登录 Vercel

1. 打开：

```text
https://vercel.com
```

2. 点击 `Sign Up` 或 `Log In`。
3. 推荐选择 `Continue with GitHub`。

### 第二步：导入 GitHub 仓库

1. 登录后点击 `Add New...`。
2. 选择 `Project`。
3. 找到你的 GitHub 仓库：

```text
xiaoji-leyuan
```

4. 点击 `Import`。

### 第三步：部署设置

如果 Vercel 询问框架，选择：

```text
Other
```

如果它要求填写构建命令：

```text
Build Command 留空
Output Directory 填 .
```

然后点击 `Deploy`。

部署完成后，你会得到类似：

```text
https://xiaoji-leyuan.vercel.app
```

这个也是长期有效的网址。

## 上线后如何让搜索引擎更容易收录

上线后，先拿到你的长期网址，例如：

```text
https://你的用户名.github.io/xiaoji-leyuan/
```

然后再做两件事。

### 更新 sitemap

1. 打开 `sitemap-template.xml`。
2. 把里面的：

```text
https://你的长期网址
```

替换成你的真实网址。

3. 把文件名从：

```text
sitemap-template.xml
```

改成：

```text
sitemap.xml
```

4. 上传更新到 GitHub。

### 更新 robots.txt

打开 `robots.txt`，在最后加一行：

```text
Sitemap: https://你的长期网址/sitemap.xml
```

如果是 GitHub Pages，例子可能是：

```text
Sitemap: https://你的用户名.github.io/xiaoji-leyuan/sitemap.xml
```

搜索引擎收录不是马上发生，通常需要几天到几周。没有独立域名也可以收录，但品牌感和搜索效果会弱一些。

## 后续绑定自己的域名

等你以后买了域名，可以在 GitHub Pages 或 Vercel 里绑定自己的域名，例如：

```text
www.xiaojileyuan.com
```

这一步需要购买域名并修改 DNS。现在先不需要。
