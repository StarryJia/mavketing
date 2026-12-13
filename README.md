# Mavketing · 你的私人营销鬼才

> 生产力很强，需求呢？
>
> Mavketing 发现需求？哦不，是**勾引需求**。

项目里最难写的那行字，有时是发布帖的标题。

Mavketing 是给智能助手用的营销技能。它先看你做了什么，再去读人们遇到同样的麻烦时怎么说，替你写一篇公开的推广帖。让刷到它的人认出自己的处境，看懂你的作品能帮上什么忙，主动来试试。

## 在 Codex 里安装

### 首选方式 · 用 npx 安装

装好 [Node.js](https://nodejs.org/zh-cn/download) 和 [Git](https://git-scm.com/downloads) 后，在终端运行下面的命令。安装一次，所有项目都能在 Codex 里使用 Mavketing。

```bash
npx -y skills@latest add StarryJia/mavketing --skill mavketing -a codex -g -y
```

只想在当前项目里用，就在项目根目录运行去掉 `-g` 的命令。

```bash
npx -y skills@latest add StarryJia/mavketing --skill mavketing -a codex -y
```

**能直连 npm 软件源和 GitHub 就不需要代理。** 首次安装时，`npx` 从 npm 软件源下载 [skills 安装工具](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)，再由它从 GitHub 拉取 Mavketing。若卡在 `Cloning repository`，换 npm 镜像也解决不了 GitHub 的连接问题，可以用下方的手动安装方式。

### 也可以让 Codex 安装

能访问 GitHub 但没装 Node.js 时，把下面这句发给 Codex。

```text
$skill-installer install https://github.com/StarryJia/mavketing/tree/main/skills/mavketing
```

### 手动安装或离线转移

[下载仓库压缩包](https://github.com/StarryJia/mavketing/archive/refs/heads/main.zip)，解压后复制整个 [skills/mavketing](skills/mavketing/) 文件夹。如果目标电脑连不上 GitHub，可在能访问的设备上下载，再把文件夹拷过去。按使用范围选一个位置。

| 使用范围 | 放好后的入口文件 |
| --- | --- |
| 所有项目 | 用户主目录下的 `.agents/skills/mavketing/SKILL.md` |
| 仅当前项目 | 项目根目录下的 `.agents/skills/mavketing/SKILL.md` |

如果技能列表里没看到它，重启 Codex。[查看 Codex 的技能目录说明](https://developers.openai.com/codex/skills/)

## 更新和卸载 Mavketing

通过 `npx skills` 安装后，按原来的安装范围选择命令。安装时带了 `-g` 就用全局命令，否则在项目根目录运行项目命令。

| 操作 | 全局安装 | 仅当前项目 |
| --- | --- | --- |
| 更新 | `npx skills@latest update mavketing -g` | `npx skills@latest update mavketing -p` |
| 卸载 | `npx skills@latest remove mavketing -g -a codex` | `npx skills@latest remove mavketing -a codex` |

更新时无需重新安装。只想检查有没有新版本，可以运行 `npx skills@latest check`。

## 在自己的项目里试一次

打开项目，直接发这句。暂时不知道该写给谁、发在哪儿，也可以开始。

```text
$mavketing 帮我给这个项目写一篇公开介绍。看看大家现在怎么解决这类问题，挑个合适的国内平台，按发布页写好，配图按需。
```

有想保留的口吻、真实演示或试用地址，直接附上。想对比两个平台，也可以指定任务。

```text
$mavketing 同一个项目，分别写一条普通微博和一篇小红书图文笔记。我想让有这个烦恼的人愿意试用。保留我平时说话的口气。
```

没有代码仓库也行。做活动可以给招募说明、时间地点和往期实拍，做实物可以给照片、用途和使用反馈。

## 你会拿到什么

- **可以直接编辑的稿件。** 按平台分别创作。有标题栏就给标题，正文里的话题直接写好，单独选择的分类或标签另列。[查看发布字段速查](skills/mavketing/references/fields.md)
- **按需配图。** 优先用真实截图、实拍展示效果。缺少素材或绘图工具时，说明该截哪一步、怎么拍。
- **留给你审稿的备注。** 哪些发现影响了选题、出处在哪儿、还有什么没核实，都放在正文外。

联网调研和制图取决于当前助手的工具。搜索只用可公开的线索，访问受限时可补充脱敏材料。中文稿可配合 `humanizer-zh` 润色，没装也能用。

公开讨论用来了解需求。Mavketing 不收集客户名单，不私信、不跟帖、不自动发布。稿子由你审改，按平台要求披露推广关系及生成内容，再亲自发布。
