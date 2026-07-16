# sonic-theme-mtjo

mtjo.net 博客主题，用于 [Sonic](https://github.com/go-sonic/sonic) 博客平台（自 Thymeleaf 移植）。

## 预览

![主题预览](./screenshot.png)

## 安装

在 Sonic 后台「主题管理」中通过以下方式安装：

- **在线拉取**：填入本仓库地址 `https://github.com/mtjo/sonic-theme-mtjo`
- **上传 zip**：下载本仓库打包的 zip 上传

## 特性

- 响应式布局，支持文章、页面、日志、相册、友链、归档等
- 深色 / 浅色 / 跟随系统三种配色，支持访客切换
- 深色模式图片反色（可在主题设置中选择范围：关闭 / 仅正文 / 全站）
- 集成 halo-comment 评论组件

## 主题设置

在 Sonic 后台「主题设置」中可配置：

- **备案设置**：ICP / 公安备案号及跳转链接
- **打赏设置**：微信 / 支付宝赞赏二维码
- **导航设置**：留言板页面 slug
- **外观设置**：默认配色、允许访客切换配色、深色模式图片反色范围

## 开发

主题目录结构遵循 Sonic 主题规范，`theme.yaml` 为主题元信息，`settings.yaml` 定义后台可配置项。

## License

MIT
