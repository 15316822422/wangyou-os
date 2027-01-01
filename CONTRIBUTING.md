# 参与忘忧 OS

谢谢你有兴趣。这是个**单文件、零依赖、不构建**的项目，参与门槛很低。

## 三种参与方式

| 方式 | 怎么做 | 需要懂什么 |
|---|---|---|
| 反馈问题 | 开 Issue，写清浏览器版本、复现步骤、截图 | 会用就行 |
| 分享作品 | 提交插件 / 皮肤到 `plugins/`、`skins/`，或直接在 Issue 里贴文件 | 会写一点 HTML |
| 改主程序 | Fork → 改 `index.html` → 提 PR | 原生 JS / CSS |

## 本地跑起来

```bash
git clone https://github.com/15316822422/wangyou-os.git
cd wangyou-os
python3 -m http.server 8000
# 打开 http://localhost:8000
```

`file://` 直接双击也能跑，只是插件不会自动发现（浏览器禁止读本地目录），手动导入即可。

## 提交插件 / 皮肤

1. 按 [普通插件规范](docs/PLUGIN-SPEC.md) 或 [皮肤规范](docs/UI-SKIN-SPEC.md) 写一个 HTML 文件。
2. 放到 `plugins/` 或 `skins/`，插件还需在 `plugins.json` 里加一条 `{"src": "...", "enabled": true}`。
3. PR 描述里写清它做什么、是否需要高级权限、有没有外部网络请求。

**默认要求**：不依赖 CDN、不请求外部接口、不上传任何数据。高级插件必须能在关闭「高级模式」后保持系统稳定。

## 改主程序的约定

- `index.html` 保持单文件、零外部依赖，改完仍要能离线双击运行。
- 不引入构建工具、包管理器与框架。
- 内部标识 `Mirage.*` API、`mirage-plugin` 清单、`mirage.*` 存储键名是兼容契约，不要随手改名。
- 有行为变更时在 `CHANGELOG.md` 的「未发布」下记一条；纯文档改动记到维护记录。
- 截图若发生变化，更新 `docs/screenshots/` 下的对应图片。

## Issue 模板建议

```
浏览器 / 系统：
在线版还是本地文件：
复现步骤：
期望结果：
实际结果（含截图 / 控制台报错）：
```

## 许可

贡献内容默认按 [MIT](LICENSE) 授权。
