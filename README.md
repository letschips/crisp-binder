# Crisp Binder

一天写的笔记、拍的照片、排的日程，在 Obsidian 里散在不同的文件夹。Crisp Binder 把它们收进一本活页手帐：左页是当天的日程和待办，右页贴照片、文章和速记，翻一页就是一天。

[![Obsidian](https://img.shields.io/badge/Obsidian-v1.6.0%2B-blue.svg)](https://obsidian.md)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)
[![Crisp Suite](https://img.shields.io/badge/Crisp-Suite-orange.svg)](https://github.com/letschips)

## 左页：这一天

- **日程和待办**：装了 Crisp Tempo 时读取当天的任务，只读，完成要在 Tempo 里点。没装时可以自己在「添加」里记日程。
- **今日一句**：点日期下面那一行直接写。右边可以选心情和天气。
- **往年今日**：页脚写着往年同一天留下的东西，点开能翻到那天。
- **倒数日**：记一次，之后每天写在日期下面。

## 右页：收下的东西

- 当天新建的图片和笔记自动放进右下角的内袋，拖上来就贴在页上，也可以「一键排好」。
- 「添加」里可以从库里或电脑选照片、摘文章里的一句、写小纸条、收一个网页。
- 装了 Crisp Pulse 时，当天的速记每条一张纸片。
- 同一页的两篇文章之间有双链时，自动画一道手绘箭头。
- 拖过书脊就贴在左页的空白处；压到日程会自动挪开，左页写满时先放在右页，不会丢。「一键排好」只排右页。
- 双击空白处推近看，再双击或按 Esc 退回；双击照片或文章打开原文件。

## 翻页

按住右页空白处往左拖，翻到后一天；按住左页空白处往右拖，翻回前一天。纸跟着手走，拖一点就松手会落回原处，快速甩一下也能翻过去。月历和年历一样能拖。

## 封面

在设置里给手帐起名字，写在封面的标签上。图案可以是梅枝、贴一张照片、照片铺满，也可以不放图；再写一段自己喜欢的话。照片从库里或电脑里选。封面用纽扣和扣绳扣着，点开先解扣再翻开；纽扣有深蓝、胡桃木、贝母、朱红、黄铜梅花、格布包扣六种。

## 月历和年历

点日期旁边的月份翻出照片月历，每格放当天的一张照片和写的一句；再看整年，按心情涂颜色。当天的页、月历、年历和月册都能存成图。

## 垫板颜色

设置里可以换手帐底下的垫板：豆绿、雾蓝、豆沙粉、燕麦。深色模式各有一套，存成图时也用同一块。

## 键盘

| 按键 | 作用 |
| --- | --- |
| ← → | 前一天 / 后一天；选中东西时是挪动 |
| ⌘Z / ⇧⌘Z | 撤销 / 重做 |
| Delete | 取下选中的东西 |
| Esc | 退回或取消 |

Windows 上 ⌘ 对应 Ctrl。命令面板里的「打开 Binder」可以自己绑快捷键。

## 数据

- 每天一个 JSON 文件，存在库里的 `Crisp Binder/`。照片和文章只记路径。
- 从手帐里取下东西，不会删除或改动原来的笔记、图片和任务。
- 「从电脑加照片」和收网页时的封面，按 Obsidian 的附件设置存进库里。

## 激活

Crisp Binder 需要激活后才能翻开。未激活时只显示封面，不读取也不写入手帐数据；授权到期或清除后，已有的手帐文件都还在。

- 支持 Crisp Suite 全家桶授权码或单款授权码，点封面或在设置页里输入。
- 库里已经激活过其他 Crisp 插件时，会自动继承授权。
- 授权码先在本地验签。激活时和每次启动后，会在后台向 `https://license.letschips.xyz/api/verify-device` 核对一次吊销状态与设备数；网络不可用、超时或服务暂不可用时，降级为本地验签，不影响使用。
- 除授权核对外，只有你主动「收一个网页」时才会连到那个网址取标题、简介和封面。不收集使用数据。

## 安装

### 通过 BRAT 安装

1. 安装并启用 Obsidian42 - BRAT 插件。
2. 命令面板执行 `BRAT: Add a beta plugin for testing`。
3. 输入 `letschips/crisp-binder`，添加后在「第三方插件」里启用 Crisp Binder。

### 手动安装

1. 从 [Releases](https://github.com/letschips/crisp-binder/releases) 下载 `main.js`、`manifest.json`、`styles.css`。
2. 放进库目录下的 `.obsidian/plugins/crisp-binder/`。
3. 重启 Obsidian，然后启用 Crisp Binder。

仅支持桌面端，目前只在 macOS 上测试过。界面跟随 Obsidian 的语言：简体中文、繁体中文，其他语言显示英文。手写字体用系统自带的，Windows 上没有同款时会换成楷体。

## 授权与许可

Crisp Binder 是专有商业软件，版权归作者 letschips 所有。详细条款见 [LICENSE](LICENSE)。

- 作者主页：小红书 [@letschips](https://xhslink.cn/m/3MwtKu4822b)
- 公众号：来吃薯条儿
