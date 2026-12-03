# 开发外部插件
- 在拟声 `v0.90.0` 开始支持 外部插件框架，用户可以自定义开发、安装插件

## AI全自动许愿
- 推荐直接跟 AI Agent 说明你的需求，由 AI 自动开发插件，简单省事不烧心
- 比如:
```txt
参考 [musicxx_extern_plugin](https://github.com/coolight7/musicxx_extern_plugin) ，请帮我写一个拟声插件，实现 在拟声启动时弹出一条提示`哈基米！`，仔细思考分析后实现，并打包给我插件压缩安装包
```

## 插件能做什么
- 完整列表见[插件页面的「外部插件」一节](/help/plugins/)，简单说：
  - 自定义音源（示例插件已接入 FTP）、自定义搜索类型与歌曲列表
  - 播放页背景 / 歌曲图 / 前景色 / 控制按钮栏 / 音频动效 / 普通页面背景 / 歌单封面背景
  - 自定义音效、自定义字体、自定义封面取色与频谱、副歌分析
  - 播放控制、歌单与播放列表操作、主题与动画等级、提示消息、mpv 属性与命令
  - 插件自己的页面与设置页、网络服务、只读访问本机文件
  - 更多接口将随着拟声更新增加

## 文档
- 见 Github 外部插件框架 [musicxx_extern_plugin](https://github.com/coolight7/musicxx_extern_plugin)；里面包含了 插件框架源码、示例插件、已实现的插件 API文档、拟声的 MCP接口、AppLink、main启动参数、Http Server 等文档说明
- 如果有需要增加的插件接口请联系我们

## 示例插件
- 示例插件并不适合长期安装日常使用，它仅作为演示功能实现，包含了很多调试和开发说明，可以安装尝鲜看看效果，具体需求应当自行开发修改或使用AI
- [example_ftp_source](https://lumenxx.lanzoub.com/i0OZi4i5sf5g) 演示自定义新增接入FTP音源支持
- [example_js_font](https://lumenxx.lanzoub.com/irTBT4i5sf1c) 演示自定义更换字体
![alt text](image-1.png)
- [example_js_shader](https://lumenxx.lanzoub.com/i5J7f4i5sfab) 演示通过着色器自定义渲染播放页面背景，实现沉浸、模糊、仿黑胶唱片等效果，以及接收`内置插件/音乐动效`产生的音频频谱，实现音频可视化
![alt text](image.png)
![alt text](image-2.png)
![alt text](image-4.png)
![alt text](image-3.png)

- 插件框架仓库的 `plugins/` 目录里还有更多示例，可以直接看源码：
  - `example_native` / `example_js`：能力、广播、日志与声明式界面的最小示例
  - `example_js_playing_bg`：播放页背景合集（封面模糊 / 沉浸 / 黑胶、晶格 / 光圈 / 插件纹理铺底），同时演示接管歌曲图与封面取色
  - `example_js_playing_slots`：插入块、控制按钮栏、音频动效显示位置
  - `example_js_net`：HTTP / TCP / WebSocket 的客户端与服务端自检
  - `example_js_broadcast`：发布自己的广播、订阅官方频道
  - `example_js_font`：全局字体切换

## 调试与日志
- 拟声「设置-插件-外部插件」有 `调试` 分页：能力与插件统计、最近事件、广播文本，排查插件不生效时先看这里
- 插件日志：插件详情页里能看到（`插件日志`）；命令行是 `musicxx-cli plugin logs [插件id] [--level 级别]`
- 需要更细的日志（框架与插件的 `debug` 级）时，启动拟声带 `--plugin-debug`，或用命令 `musicxx.plugins.setDebug` 打开
- 插件崩了或加载失败：管理页会给出原因；连续两次启动未完成会自动进入安全模式，本次不加载任何外部插件
- 报问题时请附上拟声版本、插件框架版本（`musicxx-cli version` 会一起打印）与相关日志

## 平台限制
- 桌面端最完整：动态库插件与 JS 插件都能用
- 安卓 7 起安装的动态库插件可能加载失败；iOS 只允许加载应用包内、与主程序同签名身份的库。失败时界面会写明原因，其它插件不受影响；**JS 插件不受这个限制**
- 插件着色器只在 Impeller 渲染后端可用：安卓 10（API 29）以下固定走 Skia，着色器画不出来，会回退内置样式并在设置里说明原因

## 发布与安装
- 插件目录里是 `plugin.yaml`（清单）与程序文件；打包成 `.zip` 即为安装包，文件名建议 `<插件id>-<清单版本号>.zip`
- 安装后默认启用；可以在插件详情页禁用、重载或卸载
- 发布前建议在干净的拟声环境里装一次，确认：能加载、声明的权限合理、卸载后不残留、没有把调试用的大文件打进包里
