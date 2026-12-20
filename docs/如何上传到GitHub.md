# 怎么把项目传到 GitHub（照着点就行）

> 给成员 A。整个过程 15 分钟，不需要看懂代码。

## 准备：下载并解压

下载 `iEye-radar.zip`，解压，得到一个 `iEye-radar` 文件夹。
**里面已经包含 Git 记录，你不需要执行 `git init`。**

---

## 第 1 步：登录 GitHub

打开 `github.com`。没有账号就点 `Sign up` 注册（用户名用拼音，别用中文）。

---

## 第 2 步：建一个空仓库

1. 右上角 **`+`** → **`New repository`**
2. `Repository name` 填：`iEye-radar`
3. 选 **`Public`**（私有仓库老师打不开，等于没交）
4. 下面三个勾选**全部不要勾**（README / .gitignore / license 都不选）
5. 点 **`Create repository`**
6. **停在跳出来的页面上别关**，第 4 步要用到上面的地址

---

## 第 3 步：生成"上传密码"（Token）

GitHub 现在不能用登录密码上传，必须用 Token。

1. 右上角头像 → **`Settings`**
2. 左侧拉到最下面 → **`Developer settings`**
3. **`Personal access tokens`** → **`Tokens (classic)`**
4. 右上角 **`Generate new token`** → **`Generate new token (classic)`**
5. `Note` 填 `iEye-radar`
6. `Expiration` 选 **90 days**
7. 勾选第一个大项 **`repo`**（勾了它，下面几个子项会自动勾上）
8. 拉到底 → **`Generate token`**
9. 页面上出现一串 `ghp_` 开头的字符，**点复制**，粘到记事本存好
   ⚠️ 这串只显示这一次，刷新就没了，得重新生成

---

## 第 4 步：上传（4 条命令）

打开终端（Windows 用 Git Bash，Mac/Linux 用"终端"），进入刚才解压的文件夹：

```bash
cd 路径/iEye-radar
```

然后依次执行（把两处中文换成你自己的信息）：

```bash
git config user.name "你的名字"
git config user.email "你的GitHub邮箱"
git commit --amend --reset-author --no-edit
git remote add origin https://github.com/你的GitHub用户名/iEye-radar.git
git push -u origin main
```

`git push` 时会弹窗要账号：

- **用户名**：填你的 GitHub 用户名
- **密码**：**粘贴第 3 步的 Token**（不是登录密码）

> 为什么第 2、3 条要改名字？因为提交记录必须是你自己，否则 GitHub 上不显示你的贡献，
> 老师会认为这活不是你干的。

---

## 第 5 步：确认成功

回到仓库页面，看两个地方：

1. **文件列表**：应该能看到 `common`、`docs`、`tests`、`tools` 四个文件夹 + `README.md`
2. **顶部 `Actions` 标签**：点进去，应该有一个黄色圆点在转，等 1–2 分钟变成**绿色对勾**

看到绿勾 = 代码传对了、编译过了、测试也跑过了。**截图保存，这是你能证明"交的东西是对的"的唯一证据。**

---

## 常见报错怎么修

| 你看到的 | 原因 | 怎么办 |
|---|---|---|
| `Authentication failed` / `403` | Token 没勾 `repo`，或已过期 | 回第 3 步重新生成，一定勾 `repo` |
| `Repository not found` | 地址里用户名写错了 | 直接从仓库页面复制 https 地址 |
| `src refspec main does not match any` | 分支名不是 main | 执行 `git branch -M main` 再 push |
| `Actions` 里没有任务 | `.github` 文件夹没传上去 | 别用网页拖拽！用第 4 步的命令行 |
| 提示 `nothing to commit` | 压缩包解压时丢了隐藏文件 | 重新下载压缩包，解压时选"显示隐藏文件" |

---

## 传完之后必须做的一件事

`Settings` → `Collaborators` → `Add people` → 把 B、C、D、E 的 GitHub 用户名加进去，
权限选 `Write`。

**让每个人自己传自己那部分代码。** 如果最后只有你一个人有提交记录，
老师会认为这是你一个人做的、其他人没参与——反而扣分。

---

## 一句话总结

建仓库 → 拿 Token → 4 条命令 → 看到绿勾 → 加队友。
