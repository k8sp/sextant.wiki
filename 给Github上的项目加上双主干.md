这篇文章记录我如何在只有一个主干分支的 Sextant 项目里增加一个用于发布（releasing）的分支的过程。


## 发布需要两个主干分支

很多 Github repositories 都只有 master 一个主干分支 —— 所有的开发都以 pull requests（PR）的形式合并到 master 分支。这样很简单，但是缺少了发布（releasing）机制，导致项目不能被“严肃地”使用。如果要实现发布（releasing），则需要两个主干分支：

1. develop：包括日常工作，
1. master：只包含经过测试确定发布的 commits。

试举几例如下：

1. 每当我们的项目发型了一个新的release的时候，都有可能事后发现新版本有严重的问题，此时需要回滚（rollback）到上一个版本。有人可能会说只有一个 master 分支也是可以的，只需要把其中的“稳定版本”对应的 commits 打上 tag，比如 v0.1、v0.2 等即可。但是仔细想想，这恐怕并不足够解决问题，因为假设 v0.2 被发现有问题，我们并不能方便地得知“上一个稳定版本”是 v0.1，还是 v0.11，还是 v0.111。而如果有一个 branch 其中是一串 release commits，那么找到上一个稳定版本就容易多了。

1. 很多现代高级语言（比如Go）都在Github上维护“第三方库”。当一个Github项目 A 依赖了另一个项目 B 的时候，Go 的 build system 会去 B 的 master 分支下载最新的源码用于编译 A。这也要求每个 Github repo 的 master 分支里只包含经过测试的 release commits。


## 两个主干分支如何工作

[这篇文章](http://nvie.com/posts/a-successful-git-branching-model/)介绍了一种双主干的做法：

1. 平时开发工作都是合并到 develop branch 里的。

1. 当我们准备发布 develop 里的一个 commit（release candidate）作为一个新版本的时候，我们分一个 release branch，在其上测试验证后，通过 PR 合并到 master。换句话说，master 上每个 commit 都是一个 release commit。

1. 当用户发现 master 上某个 release 里有问题的时候，我们要及时修复。做法是从这个 release commit 开启一个 hotfix branch，经过修复和验证后（通过 PR）合并回 master branch 成为下一个 release commit；同时也要合并到 develop branch，以确保这个问题在 develop branch 里也被修复。

整套做法如下图所示

<img width=500 src="http://nvie.com/img/git-model@2x.png" />


## 从一个主干变成两个主干

接下来是最麻烦的部分：对于很多只有一个主干分支，并且已经运行了很长时间，甚至已经用“打tag”做过发布的项目，如何创建一个新的主干，将其中各个release commits 串起来呢？

这事儿有几个挑战：

1. 原来的 master 分支要改名成 develop；
1. 项目的默认分支从 master 改为 develop，这样新创建的 PR 的目标会被自动设置成 develop 而不再是 master 了；
1. 现存的 PR 的目标分支（destination）要从master 改成 develop；
1. 创建只包含 release commits 的 master 分支；
1. 创建Github releases。

头三件事是很容易在很短的时间里做到的（比如20分钟）。我们可以选择一个周末，把这事儿做了，这样不影响大家工作。随后，可以慢慢地做 4. 和 5.。

### 把 master 改名为 develop

```
   git checkout master
   git pull origin master     # 确保本地 master branch 和 remote master branch 同步
   git checkout -b develop    # 创建本地 develop 分支，使其和本地 master 分支指向同一个 commit
   git push -u origin develop # 创建 remote develop 分支
   git branch -D master       # 删除本地 master 分支
   git push origin :master    # 删除 remote master 分支
```
   
### 把Github repo的默认分支改成 develop

这一步需要在Github的repo页面里做：选择 Settings，选择 Branches，然后设置默认 branch。细节如下图：
   
   <img width=500 src="给Github上的项目加上双主干/change-default-branch.png" />
   
注意，Github还允许我们把 develop 和 master 都设置成“被保护”模式 —— 不能直接写 git push 到这两个 branches，所有修改都需要经过PR。不过此时，我们还不需要保护这两个branches，因为接下来我们要手工强制修改 master branch。
   

### 把现存 PR 的目标分支改成 develop

这一步也需要在Github页面里操作：选择每一个PR，在标题右边点击“Edit”按钮，然后就可以修改目标分支。
   
   <img width=500 src="给Github上的项目加上双主干/change-target-branch.png" />

### 创建只包含 release commits 的 master 分支

这一步是最难的。首先，我们要收集目前各个 release tag 的相信信息。

1. 列出目前已有的tags。

   ```
   $ git tag
   release-0.1
   release-0.2
   ```
   
   这个例子里有两个tag，指向两个（已经改名为）develop的分支里的两个 commits。假设我们需要把他们都衍生称为 release commits，并且加入到新的 master 分支里。
   
1. 记录这两个tag对应的commit的SHA ID以及创建时间。

   为此，需要切换到每一个 tag，并且打印详细信息：

   ```
   git checkout release-0.1
   git log -n 1
   ```

   在这个例子里，我得到了以下信息：
   
   ```
   Release-0.1 
   a5a7019935368a6c6ec8161a6cf534c108db7e64
   Sat Aug 27 07:37:56 2016 +0800


   Release-0.2 
   5f69136b93f26d7f6b1fe46f9c9cfec78fccf0a1
   Thu Oct 27 16:00:59 2016 +0800
   ```

1. 创建全新的 master branch。

   为此，我们需要知道Github repo里最早的那个commit的SHA ID。我们可以访问每个repo的“Network”。比如 Sextant 的 Network 在：https://github.com/k8sp/sextant/network 。我们可以在浏览器里按 Shift 加左箭头键，把图拉倒项目一开始的时间。比如下图：
   
   <img width=500 src="给Github上的项目加上双主干/initial-commit.png" />
   
   在图中点击这个最老的 commit，我们可以在转跳页面里找到其SHA ID。在我的例子里，是 `8d0f4ca5fe7cf73354574e95f3253fd9800bf141`。这样我们就可以创建 master branch，指向这个 commit 了：
   
   ```
   git checkout 8d0f4ca5fe7cf73354574e95f3253fd9800bf141 # 切换到最早的commit
   git checkout -b master                                # 创建新的 master 分支
   git push -u origin master                             # 创建 repo master 分支
   ```
   
1. 从现有release tags衍生出新的release commits。

   这事儿必须严格按照release tags的时间顺序来。下面先从最早的 release tag 开始：

   ```
   git checkout a5a7019935368a6c6ec8161a6cf534c108db7e64 # 切换到最早的 release tag
   git checkout -b r0.1                                  # 创建一个 release branch
   touch RELEASE.md                                      # 注意：一定得是空的文件，别往里加内容
   git add RELEASE.md
   git commit -m 'Add RELEASE.md'                        # 此时会得到一个新的 commit。
   git log -n 1                                          # 记下这个新的 commit 的 SHA ID
   ```
   
   这个新的commit的时间比当年我们打 release-0.1 这个tag的时间晚了很多。我们要想新生成的 master branch 在 Github Network 图中看上去跟真的一样，那就得“伪造”时间。假设这个新的commit的 SHA ID 是 `0551a29822b2234965766210303b5e733cea4f4a`，那么下面命令把它的时间设置成和 release-0.1 tag 对应的 commit 的时间（`"Thu Oct 27 16:00:59 2016 +0800"`）一样：
   
   ```
   git filter-branch -f --env-filter \
    'if [ $GIT_COMMIT = 0551a29822b2234965766210303b5e733cea4f4a ]
     then
         export GIT_AUTHOR_DATE="Sat Aug 27 07:37:56 2016 +0800"
         export GIT_COMMITTER_DATE="Sat Aug 27 07:37:56 2016 +0800"
     fi'
   ```
   
   这招儿是从 [Stackoverflow](http://stackoverflow.com/questions/454734/how-can-one-change-the-timestamp-of-an-old-commit-in-git) 上学的。其中的 `GIT_AUTHOR_DATE` 和 `GIT_COMMITER_DATE` 被设置成同一个时间就好了。它们的具体释义在[这里](https://alexpeattie.com/blog/working-with-dates-in-git)，但是对于这个工作并不重要。
   

1. 把新的 release commit 加入到新的 master 分支。

   这事儿得像模像样地通过Github PR来完成。先把最新的 `r0.1` 推到Github上去：
   
   ```
   git push -u origin r0.1
   ```
   
   然后建立PR，注意目标是 master 分支，而不是 develop 分支，因为我们现在在“模拟”一次release呢。这个PR不应该有 conflict，应该可以直接点击绿色的“Merge”按钮。
   
   注意，Merge会导致 remote master 分支向前移动到一个新的 merge commit，这个merge commit 的创建时间是“现在”。像上例一样，我们要把它改成 release-0.1 的时间。为此，需要先得到这个 merge commit 的SHA ID：
   
   ```
   git checkout master
   git pull origin master
   git log -n 1
   ```
   
   假设这个 merge commit 的 SHA ID 是 `1111111111111111111111111111111111111111`，那么重复使用上面方法：
   
   ```
   git filter-branch -f --env-filter \
    'if [ $GIT_COMMIT = 1111111111111111111111111111111111111111 ]
     then
         export GIT_AUTHOR_DATE="Sat Aug 27 07:37:56 2016 +0800"
         export GIT_COMMITTER_DATE="Sat Aug 27 07:37:56 2016 +0800"
     fi'
   ```

   因为这个 commit 是我们在Github页面里点击 Merge 按钮时，被Github 创建的，所以我们修改了本地的 commit 的副本的时间之后，要修改对应的 remote commit 的时间：
   
   ```
   git push --force origin master
   ```
   
   这一行命令能达到我们期待的效果，是因为点击 Merge 之后，remote master 分支已经和 r0.1 合并，remote master 进一步指向最新的 merge commit了。而本地的 master 也因为上述 `git checkout master` 和 `git pull orign master` 命令而指向同一个 commit 了。

   接下来，我们要重复上述过程，从每一个 release-0.x tag 创建一个 release commit，修改其时间，通过 PR 合并到 remote master，修改 merge commit 时间。

### 创建 Github commit

此时，我们应该已经可以在 Network 图中看到 remote master 中的每一个 merge commit了。请记录下他们的 SHA IDs，然后依次为其打上标签。请注意，这次我们要使用Github 标准的 release tag naming convention —— 所有 release tag要以字母 `v` 开头，随后是主次版本号，比如 `v0.1`。

```
git tag v0.1 1111111111111111111111111111111111111111
git push origin v0.1
```

这一步完成之后，我们应该看到 Github 已经为我们创建了若干 Releases 了：

<img width=500 src="给Github上的项目加上双主干/releases.png" />


## 写在最后

需要提醒的是：上述过程每一步都很容易出错，最好由很熟悉Git和Github的用户来操作。如果我们要做一个严肃的项目，最好一开始就创建好 master 和 develop 两个分支，并且随后严格遵循 Github workflow 工作流程，避免需要按照本文来“伪造”双主干。
