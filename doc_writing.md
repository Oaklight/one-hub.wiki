# Wiki 文档写作指南

## 前置要求

GitHub wiki git 仅支持 https 连接，目前 github https 连接不再接受账户密码输入，所以你需要自行设置一个 personal access token 以代行的密码功能。

- 相关文档：https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
- 你的账户设置：https://github.com/settings/tokens

## 初始设置

假设项目为 `MartialBE/one-hub`，而你的 GitHub 用户名为 `FOO`。

首次操作，请按照以下步骤进行设置：

1. 在你的命名空间下 Fork `MartialBE/one-hub` 仓库。
2. 访问：https://github.com/FOO/one-hub/wiki \
   此时该页面应为空置。点击 “Create the first page”。不做内容修改（因为将被后续步骤覆盖），保存。

3. 再次访问：https://github.com/FOO/one-hub/wiki \
   此时你会看到 Wiki 页面已经初始化。

4. 克隆 Wiki 仓库：

   ```bash
   git clone https://github.com/FOO/one-hub.wiki.git
   ```

5. 添加上游（`upstream`）仓库，注意这里上游地址替换为：https://github.com/MartialBE/one-hub.wiki.git

   ```bash
   git remote add upstream https://github.com/MartialBE/one-hub.wiki.git
   ```

   该步骤完成后，你应能见到两个 remote：origin, upstream

   ```bash
   git remote -v
   origin  https://github.com/FOO/one-hub.wiki.git (fetch)
   origin  https://github.com/FOO/one-hub.wiki.git (push)
   upstream        https://github.com/MartialBE/one-hub.wiki.git (fetch)
   upstream        https://github.com/MartialBE/one-hub.wiki.git (push)
   ```

6. 拉取最新的 master 分支：

   ```bash
   git fetch upstream master
   ```

7. **强制**合并上游的 master 分支：

   ```bash
   git reset --hard upstream/master
   ```

## 同步 Wiki Fork 与上游 Wiki

为保持你的 Fork 与上游 Wiki 同步，请依次执行以下命令：

```bash
git checkout master
git fetch upstream master
git merge upstream/master
git push origin master
```

## 向你的 Fork 提交修改

提交修改前，请确保你处在 master 分支，然后按如下步骤操作：

```bash
git checkout master
git add <你的修改路径或文件>
git commit -m "简短说明，50字符以内"
git push origin master
```

## 向主仓库提交修改

当你准备好将修改合并到主仓库时，请在以下链接提交 Issue：https://github.com/MartialBE/one-hub/issues
在 Issue 中提供以下信息：

- 你的仓库链接：如 https://github.com/FOO/one-hub
- 修改内容的简要描述

## 核心贡献者指南

如果你是核心贡献者，可以按照以下步骤审核其他人的修改：

### 审核修改

首先，在本地创建新的分支，并拉取其他人提交的修改：

```bash
git checkout -b FOO-master
git pull https://github.com/FOO/one-hub.wiki.git master
```

### 合并修改

审核无误后，将分支中的内容合入 master 分支，并推送到上游远程仓库：

```bash
git checkout master
git merge --no-ff FOO-master
git push origin master
```
