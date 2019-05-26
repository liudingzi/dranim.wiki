## 任务

截两张图片，分辨率见照片或如下网站https://help.apple.com/app-store-connect/#/devd274dd925

更新一下windows中ios的版本  现在是2.5.1

/clang:-1: linker command failed with exit code 1 (use -v to see invocation)
需要倒入一个框架 assetsLibrary.framework  因为调用了一个库 用来更新相册gif

```
#if UNITY_IPHONE || UNITY_IOS || UNITY_TVOS

using System.IO;

using UnityEditor;
using UnityEditor.Callbacks;
using UnityEditor.iOS.Xcode;

public static class PListProcessor
{
    [PostProcessBuild]
    public static void OnPostProcessBuild(BuildTarget buildTarget, string path)
    {
        // Replace with your iOS AdMob app ID. Your AdMob App ID will look
        // similar to this sample ID: ca-app-pub-3940256099942544~1458002511
        string appId = "ca-app-pub-7961413132802182~4188172589";

        string plistPath = Path.Combine(path, "Info.plist");
        PlistDocument plist = new PlistDocument();

		plist.ReadFromFile(plistPath);
		plist.root.SetString("GADApplicationIdentifier", appId);
		plist.root.SetString("NSPhotoLibraryAddUsageDescription", "使用相册");
		plist.root.SetString("NSLocationWhenInUseUsageDescription", "使用位置");
        File.WriteAllText(plistPath, plist.WriteToString());
    }
}

#endif

```

* [daochugiffangfa](gifexport)

* https://www.cnblogs.com/langtianya/p/3985306.html
* https://blog.csdn.net/jeffasd/article/details/50458337
* https://www.jianshu.com/p/b71b6ea87652
* http://www.cocoachina.com/bbs/read.php?tid-132382.html
* https://blog.csdn.net/zww1984774346/article/details/78613063
* https://blog.csdn.net/xytmhxy/article/details/81297234


* gif导出功能  输入图片的路径变了


* [camera渲染顺序](camera渲染顺序)

* [纹理处理](纹理处理)


只加载前五页与后五页的内容，其余的页数保存到硬盘文件，当翻页的时候自动将老的页数存到硬盘，将新的页数加载到内存

大佬，这次更新改一下这一点吧：笔画的颜色和大小，退出之后自动保存一下，不然每次重新调又麻烦而且还调不准，导致笔画粗细不均

图层功能

自动保存功能

调色盘功能

隔页复制局部图片功能

双指缩放图片后抬起双指，再双指拖动图片会变回原位置，同时取消选中物体，无法继续操作




弄个笔刷的位置圈，然后弄个手指拖动圈，这样画线的时候手指不会挡住笔刷的位置


【bug】老版本保存的线会有一条垂直屏幕的位于屏幕中央的线，将他检测出来删除。


1.能给文件命名就好了。我弄了很多一样的文件，就怕一个手滑把东西弄没了。但是这样一来每次打开文件的时候眼前一排一模一样的图让我分不清哪个是画到第二张的哪个是只画了一张的。

2.颜色太少。建议给几个基础色，再设个调色盘。玩家在选定颜色之后可以通过调色盘决定颜色的深浅，至深为黑色，至浅为白色。再给几个空位用来放记忆色。（颜色是自己调的就表示有时候可能调不出来原来的颜色。）

3.画笔的样式先不说，粗细还是有点问题，最细的笔我觉得还是不够太细，导致画得时候一些细节要画出来很麻烦，所以大多数作品只能做到粗糙。

4.把第一张复制至第二张或第n张的选项能不能做的明确点，右下角的选项至今没弄懂是个什么东西，只知道有几率能把前一张复制到后一张。

5.放大缩小灵敏度稍微调高点不好吗，光是放大缩小我的指尖就麻麻的有点疼。

实现快速翻页功能

解决点击UI的问题

https://blog.csdn.net/weixin_37020931/article/details/79053678

关于Unity3D中RenderTexture毛边的解决。

https://blog.csdn.net/qq_28768929/article/details/51567847

https://blog.csdn.net/macjeson/article/details/50035073

超级想要隔帧复制

https://blog.csdn.net/sunluyao_/article/details/50238423

https://blog.csdn.net/zhu_free/article/details/79170847

制作水印

【注意】Android Support v4 支持库为强制依赖，请务必将其引入你的项目并且使用 23 版本以上的支持库（支持库向下兼容请勿担心），否则可能会导致程序崩溃！ Googleplay版本sdk强制要求v4版本为26及以上
https://support.yomob.com/docs/sdk/introduction/unity/

AAAAXXXX🎹<sdorica-sunset@qq.com>  17:57:22
@Love oath ヾ 把那个复制的按钮收起来吧。。一不小心按到   把复制按钮加到撤销命令里

*超级想要隔帧复制

* IOS端gif生成

* 设置运行时屏幕常亮

* gif 库函数加上时间作为参数

地位－1(1173146135)  21:44:19
@Love oath ヾ 大佬 可以血书一个自动保存功能吗

加灰色

*[BUG]苹果不显示广告，安卓不显示

* [BUG]苹果加载打开文件缩略图太慢，应该加个提示进图

* 申请软著

* 看下pingpang收款

* 加入灰色

* gif导出

* 移动图片缩放图片

* 加入笔刷大小的显示

*加入自动保存提醒

* 画线状态中加入新手指不应该响应

* 加入插入音乐功能

* 加入撤销/重做按钮

* 加入放大缩小功能

* 加入生成gif功能

* 翻译成英语

* 建立网页，添加教程，下载app链接

* 开启谷歌广告的真实id

* 再次点击按钮关闭弹出的窗口

* 加入保存成表情功能

* 加入自制电子音乐概念

* 研究看广告抽红包功能的实现

* 试一下加入窗口边框

* BUG 打开的时候有错误，不能显示上一页的半透明物体，需要点下一页才正常

* 将按钮的检测范围弄大一点，防止按按钮的时候在按钮旁边出现画线

* BUG 从按钮上拖动到绘图区域会自动连线

* 菜单栏按钮/保存/打开/退出

* 并重新绘制对话框

* 食指点击目标尺寸是44 x 44像素，拇指是72 x72像素。所以在画界面的时候，要注意这2个尺寸。

* 最好做成统一的对话框模板

* BUG 打开老版本的时候会出现加载异常导致程序异常，解决方案：在存储文件中加入版本信息，纪录该文件是由哪个版本的软阿健生成的，当加载该文件时获取当前软件的版本信息进行对比，自动进行格式转换。

* 增加对iphonex系列的判断语句

* [unity-iphone-deviceModel](https://github.com/liudingzi/dranim/wiki/unity-iphone-deviceModel)

* 更换新图标

* 修改画线的粗细范围

* BUG 播放暂停后，拓印会出现复制空白页，且无法画线

* BUG 删除第一页导致画笔颜色改变

* 加入黑色画笔颜色

* 加上控制播放速度功能

* 保存缩略图

* 点帮助后先新建两页空白页，播放完再删除两页

* 心挑时间有点长

* 是否开始教程

* 优化一下画线同一位置点数不增加

* 加入启动画面

* 按钮点击特效  水波圈圈特效

* 移动旧版保存的文件未成功bug

* 打开保存文件后，默认加载一下当前页和上一页

* 显示保存文件缩略图

* 删除保存文件的时候要把对应的文件夹删除

```
   switch (SystemInfo.deviceModel)
        {
            //case "iPad5,3":
            //case "iPad5,2":
		case "iPhone10,3":
		case "iPhone10,6":
		case "iPhone11,2":
		case "iPhone11,4":
		case "iPhone11,6":
		case "iPhone11,8":
                {
                    margin = 0.03f;
                    break;
                }
        }
```

### 重新做图标，用AI做矢量图 

1024*1024

### 录制视频

### 编写视频脚本

* 介绍新建页面功能

* 介绍画画功能

* 介绍选择画笔颜色功能

* 介绍橡皮擦功能

* 介绍拓印功能

* 介绍播放/暂停功能功能

* 走路的小人

* 放大的爱心

* 滚动的车轮

* 上网查查还有没有好看的简笔画逐帧动画

* 优化加载缩略图速度

* 建立新手教程

## 加入功能

* 撤销/重做功能

## 发布更新

* [苹果商店更新流程](https://github.com/liudingzi/dranim/wiki/unity-iphone-deviceModel)

* [谷歌商店更新流程](https://github.com/liudingzi/dranim/wiki/unity-iphone-deviceModel)

## 遇到的问题

[unity WebException: The remote server returned an error: (403) Forbidden.](https://github.com/liudingzi/dranim/wiki/unity-WebException:-The-remote-server-returned-an-error:-(403)-Forbidden.)

[ScreenCapture.CaptureScreenshot](https://github.com/liudingzi/dranim/wiki/ScreenCapture.CaptureScreenshot%E7%A7%BB%E5%8A%A8%E7%AB%AF%E4%BC%9A%E8%87%AA%E5%8A%A8%E4%BF%9D%E5%AD%98%E5%88%B0persistentdatapath%E4%B8%8B)

## 版本更新纪录

dranim_win4.rar
  
  1.添加了白色

  2.修正了拓印bug

dranim_win5.rar

  1.0.0发布版

## 大事件
2019.3.5 上线taptap