# GitHub Issue 附件上传演示

1同一张超时截图，在 [#1 的独立上传框](https://github.com/649956073/issue-attachment-demo/issues/1) 中显示为文件名，在 [#2 的正文](https://github.com/649956073/issue-attachment-demo/issues/2) 中直接显示图片。打开 [#1 的评论](https://github.com/649956073/issue-attachment-demo/issues/1#issuecomment-7975598679) 还能单独下载日志。

[选择表单](https://github.com/649956073/issue-attachment-demo/issues/new/choose) · [查看全部案例](https://github.com/649956073/issue-attachment-demo/issues) · [下载测试素材包](https://github.com/649956073/issue-attachment-demo/archive/refs/heads/main.zip) · [查看 YAML](.github/ISSUE_TEMPLATE)

## 先看结果

| 案例 | 观察点 |
| --- | --- |
| [#1 分类上传](https://github.com/649956073/issue-attachment-demo/issues/1) | 通过 GitHub 网页表单实际提交。截图和 ZIP 分别出现在两个三级标题下，点击文件名查看或下载。 |
| [#1 评论补充日志](https://github.com/649956073/issue-attachment-demo/issues/1#issuecomment-7975598679) | 在评论编辑器实际上传了 demo.log，原始描述保持不变。 |
| [#2 正文图文混排](https://github.com/649956073/issue-attachment-demo/issues/2) | 复用上述原生附件，用图片语法内嵌截图，用普通链接提供日志和诊断包。 |
| [#3 代码块对照](https://github.com/649956073/issue-attachment-demo/issues/3) | 同一个日志链接放在代码块内外，分别显示 Markdown 源码和可点击链接。 |

**独立上传框属于 Issue Forms。** 查看 #1 的正文源码，可以看到 GitHub 把文件写成了 Markdown 链接。右侧的 Issue Fields 仍然是单选、文本、数字和日期四种类型。文本字段可存放链接，无法直接选择本地文件。

## 动手测试

登录 GitHub，下载并解压上方素材包，打开 `samples` 目录。这里是公开仓库，请使用模拟文件，避免上传真实业务数据。文件选中后就可能开始上传。

| 入口 | 操作 | 预期结果 |
| --- | --- | --- |
| [01 独立上传框](https://github.com/649956073/issue-attachment-demo/issues/new?template=01-upload.yml) | 保留预填标题，直接点 Create。再点击错误日志区域选择 demo.log，留空补充截图。 | 首次提示必填。日志上传完成后可单独提交，截图可选。 |
| [02 多行文本](https://github.com/649956073/issue-attachment-demo/issues/new?template=02-textarea.yml) | 输入复现步骤，粘贴剪贴板中的截图，或把 timeout.png 拖进文本框。切换 Preview。 | 图片与文字可以交错排版。必填只要求有内容，仅输入文字也可通过。 |
| [03 分类上传](https://github.com/649956073/issue-attachment-demo/issues/new?template=03-mixed.yml) | 先留空提交，然后依次上传 timeout.png 和 report.zip。 | 两处分别提示必填，每完成一项，对应提示消失。提交效果见 #1。 |
| [04 代码块对照](https://github.com/649956073/issue-attachment-demo/issues/new?template=04-render.yml) | 比较普通输入框与配置了 `render: shell` 的输入框，再粘贴相同链接。 | 普通框支持附件和 Markdown 编辑，代码框按代码显示内容。 |
| [空白 Issue](https://github.com/649956073/issue-attachment-demo/issues/new?template=blank) | 在正文拖入 ZIP，点击编辑器底部附件按钮选择图片，或粘贴截图。 | 上传完成后出现附件地址，可在预览中核对位置。 |
| [评论区](https://github.com/649956073/issue-attachment-demo/issues/1#issuecomment-7975598679) | 在页面底部 Add a comment 中选择 demo.log，上传完成后点 Comment。 | 新评论中出现日志链接。 |
| [移除与重选](https://github.com/649956073/issue-attachment-demo/issues/new?template=01-upload.yml) | 在必填框上传文件，点文件旁的移除按钮，再尝试提交。 | 必填框重新变空。移除表单引用不代表已删除服务器文件。 |

**实测记录**　模板 03 留空时两处均显示 `This field is required`，分别上传后可提交。补充说明框首次上传日志时出现失败提示，评论区随后成功上传同一文件。遇到 `Failed to upload` 时，请移除失败占位符并重试，等文件名或链接出现后再提交。

## 如何配置

将[模板文件](.github/ISSUE_TEMPLATE)放到目标仓库默认分支的 `.github/ISSUE_TEMPLATE/` 目录。下面是模板 01 中必填项的核心配置。GitHub 文档将表单必填校验限定于公开仓库。

```yaml
- type: upload
  id: logfile
  attributes:
    label: 错误日志
    description: 拖入 demo.log 或点击选择文件。
  validations:
    required: true
```

字段名称和说明用于引导提交者选择文件。模板没有按字段限制扩展名。需要显示图片时，普通链接 `[文件名](地址)` 前加一个 `!` 即可改成图片语法。

## 模拟素材

[超时截图](samples/timeout.png) · [日志](samples/demo.log) · [环境信息](samples/context.json) · [诊断包](samples/report.zip)（含日志和环境信息）

![模拟导出超时截图](samples/timeout.png)

## GitHub 官方说明

[表单控件与文件限制](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema#upload) · [正文和评论附件](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files) · [Issue 自定义字段](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-fields)
