# OpenList 芋头半透明主题

适用于 OpenList v4.2.10，通过后台自定义配置使用。

## GPT 编写说明

本仓库的定制前端代码、适配修改、文件整理及 README 全部由 GPT 编写完成。基础透明美化片段引用了下文注明的原教程，保留原作者署名及许可。

## 功能

- 随机 ACG 背景，电脑横图、手机竖图，刷新重新请求。
- 跟随系统深浅色；深色模式叠加 55% 黑色背景遮罩。
- 霞鹜文楷手写字体。
- 半透明登录框、输入框、文件列表和路径栏。
- 顶部头像旁显示后台设置的网站标题。
- 原生工具菜单移至路径栏最右侧，点击后向下横向展开。
- 手机端工具自动换行，路径可横向滑动，长文件名省略显示。

## 安装

1. 先备份 OpenList 后台「设置 → 全局」现有的自定义头部和自定义内容。
2. 将 customize-head.html 的全部内容复制到「自定义头部」。
3. 将 customize-body.html 的全部内容复制到「自定义内容」。
4. 保存，按 Ctrl + F5 强制刷新网页。

恢复时，把备份的两段内容重新填回即可。

## 文件

| 文件 | 用途 |
| --- | --- |
| customize-head.html | 字体引入与基础背景样式 |
| customize-body.html | 透明面板、深色模式、动态标题、原工具栏重排与手机适配 |

这里只包含前端主题代码和使用说明。

## 自定义

在 customize-body.html 中搜索对应样式段：

| 标记 | 用途 |
| --- | --- |
| yutou-system-theme | 背景遮罩 |
| yutou-readable-panels | 文字、面板和输入框配色 |
| yutou-pathbar-panel | 路径栏底框 |
| yutou-header-title | 顶部网站标题 |
| yutou-toolbar-dropdown | 工具菜单位置、展开方式和手机布局 |

标题自动读取 OpenList 的网站标题设置。上传等工具仍遵循 OpenList 当前账号权限和目录写入权限。

## 兼容性

已在 OpenList v4.2.10 上验证桌面和 390px 手机宽度下的工具栏展开、收起及上传窗口。主题依赖当前前端 DOM 类名，升级 OpenList 后请重新检查。

背景来自 api.yppp.net 的 pc / pe 接口；字体从 zstatic 加载。图片与字体加载速度取决于相应外部服务。公开版本将标题加载前的默认文字设为 OpenList，并整理了代码排版。

## 来源与许可

基础透明美化代码来自 [adogecheems 的 OpenList 美化指南](https://blog.mmoe.work/oplist-beautification/)，按原文标注的 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 保留署名、非商业及相同方式共享要求。GPT 在此基础上实现了背景接口切换、深色遮罩、可读性、标题与响应式工具菜单。

图片接口文档：[夜轻随机二次元图片 API](https://www.yeqing.net/blog/acg-api/)。图片、字体的权利归各自权利人所有。
