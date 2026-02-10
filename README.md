# blive-rcok
哔哩哔哩直播 RC 点歌插件。

## 云端版
进入[云端版配置界面](https://rcok.loli.cn.com/config-lite)，之后按照引导配置之后复制相应链接到 OBS 等浏览器源即可。

## 本地版
在 [Release](https://github.com/Rotten-LKZ/blive-rcok/releases) 页面中下载最新版的对应系统版本的可执行文件。打开此文件，默认会在可执行程序同目录下的 `data` 文件夹存放数据以及配置文件，若更换电脑可以将此文件夹迁移即可保存历史记录以及配置文件。打开之后等命令行有提示 `Server starting on ...` 后打开 `http://localhost:9527/config`，进行最基本的设置，之后浏览器源添加 `http://localhost:9527/view` 即可直播展示。在直播过程中，可以打开 `http://localhost:9527/control` 界面实时打开/关闭点歌、调整点歌上限、查看点歌列表、查看大航海点歌配额等功能。

以上端口号可能由于占用不为 `:9527`，根据控制台实际输出的链接进行访问即可。

上传完歌单之后，观众可以打开 `https://rcok.loli.cn.com/list-songs/房间号` 进行歌单查看。**注意是纯数字的房间号不是您的身份码！**

> [!IMPORTANT]
> 直播过程中最好不要泄露身份码。

## Changelog

### v1.0.0
- 发布时间：2026-2-11
- 发布内容：初始版本，支持最基本的点歌白名单、点歌规则、多主题等功能。