<hr>

## Q: 为什么我播放 HEVC/H.265编码视频 卡顿?

* 本`SDK`采用软解码,受限于用户设备,如果设备良好,请优先检查视频码率以及格式。

* 如果电脑设备性能过低、空闲资源过少，也会导致卡顿。

* 如果想测试当前设备性能，请做好以下准备

    * 关闭设备上耗能软件
    * 浏览器只开当前播放tab
    * 请不要打开Console控制台
    * 播放界面最好不要添加过于复杂的UI（**开发人员水平参差不齐，业务页面的UI以及逻辑会对播放器性能造成不同程度影响**！）

* 检查你的页面是否有阻塞、验证占用资源、时间调度的代码。

* 推荐视频编码（对于大多数用户的电脑设备）：

    * 直播推荐 1080p/720p 不高于300kbps~1Mbps（帧率不高于30fps）
    * 点播推荐 1080p/720p 不高于2Mbps（帧率不高于60fps）

<hr>

## Q: 报错`Uncaught (in promise) DOMException: play() failed because the use didn't interact with the document first`

* 因为浏览器的安全限制，不允许**自动播放**、未经用户交互情况下进行播放（一般包含音频）
    * 解决1：在初始化播放器的配置的`extInfo`里面，开启 `autoPlay:true`
    * 解决2：关闭浏览器 对于 自动播放的安全限制（具体方法自己百度）
    * 解决3：视频流去掉音频即可

<hr>

## Q:如何改变播放器的窗口大小呢?比如我想自定义播放器的`viewPort`?

`PlayerConfig` 的`number`和`height`可能无法满足您的需求。这时候您需要手动获取播放器的实例也就是`PlayerConfig`里面的`player`的`DOM`元素。
  原生用户可以使用`document.querySelector(player容器的ID)`。使用现代框架的用户例如`vue`或者`react`可以通过`Ref`的方式进行获取。
  `Vue`用户请在`mounted`阶段获取元素对`dom`进行设置,`React`用户请在`useEffect`里面进行操作。

<hr>

## Q: 我该如何在 Webpack 或者 vite 环境下使用该 SDK？

基于`webpack`的工程例如`vuecli`,`create-react-app`可以把`dist`拷贝进你项目里面的静态目录下。一般是`public`目录。然后按照`exmaple`示例文件进行引入。
  请注意`index.html`文件。
  基于`Vite`的工程。就只能采用`window`的方式进行引入。因为`vite`无法识别非`esm`的模块。具体参照`vite_vue_ts`.

<hr>
## Q: 我如果是使用 typescript 开发，我该如何获取类型提示?

本`SDK`提供了`d.ts`声明文件.您如果是`webpack`用户在引入`SDK`的时候会自动获取类型提示。`Vite`用户则需要把本项目 sdk 内置的`d.ts`导入到你自己的全局`d.ts`里面以获取类型支持。

<hr>

## Q: 我如果无法在该指南获取帮助,我该怎么获得帮助？

您可以通过`ISSUE`的方式,按照格式模板进行提问,或者加群`925466059`得到帮助。提问前请遵守提问的智慧。