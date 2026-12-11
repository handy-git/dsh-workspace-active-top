<div align="center">

<a id="workspace-active-top"></a>

# <img src="assets/icon-180.png" width="30" alt=""> dsh-workspace-active-top

[![GitHub Stars](https://img.shields.io/github/stars/handy-git/dsh-workspace-active-top?style=for-the-badge&logo=github&logoColor=white&label=GitHub%20Stars&color=f5c542&labelColor=0b1b4f)](https://github.com/handy-git/dsh-workspace-active-top/stargazers)
[![npm Downloads](https://img.shields.io/npm/dt/dsh-workspace-active-top?style=for-the-badge&logo=npm&logoColor=white&label=npm%20Downloads&color=4ade80&labelColor=052e16)](https://www.npmjs.com/package/dsh-workspace-active-top)
[![npm Version](https://img.shields.io/npm/v/dsh-workspace-active-top?style=for-the-badge&logo=npm&logoColor=white&label=Version&color=3657f5&labelColor=0b1b4f)](https://www.npmjs.com/package/dsh-workspace-active-top)

[![License: MIT](https://img.shields.io/badge/license-MIT-4d6bfe?style=flat&labelColor=0b1b4f)](https://github.com/handy-git/dsh-workspace-active-top/blob/main/LICENSE)
[![Source version](https://img.shields.io/github/package-json/v/handy-git/dsh-workspace-active-top?label=source&color=3657f5&style=flat&labelColor=0b1b4f)](https://github.com/handy-git/dsh-workspace-active-top/blob/main/package.json)
[![Node.js](https://img.shields.io/badge/Node.js-22%20%2F%2024%2B-238636?style=flat&labelColor=0b1b4f&logo=nodedotjs&logoColor=white)](https://github.com/handy-git/dsh-workspace-active-top/blob/main/package.json)
[![DSH Plugin](https://img.shields.io/badge/DSH-plugin-4d6bfe?style=flat&labelColor=0b1b4f)](https://github.com/deepseek-ai/deepseek-harness)

**发消息时，当前工作区自动排到侧边栏分区的最前面。**

你在哪个工作区发消息，它就会跳到所属分区（置顶 / 项目）的第一位。只调整组内顺序，不动 [dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui) 的分组结构；顺序会保存，重启不丢。

<p align="center"><a href="#安装">安装</a> · <a href="#功能">功能</a> · <a href="#适用场景">适用场景</a> · <a href="#说明">说明</a></p>

</div>

## 功能

- **发消息即置顶**：你在哪个工作区发消息，它就会移到所属分区（置顶 / 项目）的第一位
- **只在分区内排序**：置顶区的工作区留在置顶区，项目区的工作区留在项目区，不会跑到别的分区
- **不打扰分组**：不动 [dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui) 侧边栏的分组结构，只调整组内顺序
- **重启不丢**：顺序会保存，下次打开还是这个样子

## 适用场景

工作区一多，最近在用的那个总是要往下翻。装上之后，你正在用的工作区永远在自己那组的最上面。

## 安装

```bash
dsh plugin --profile web add dsh-workspace-active-top
```

装完重启 `dsh web`，刷新页面。卸载：

```bash
dsh plugin --profile web remove dsh-workspace-active-top
```

## 说明

分组排序依赖 [dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui) 的分区数据。没装它时，工作区会排到全部工作区的最前面。

## 许可

MIT
