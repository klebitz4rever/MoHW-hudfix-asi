# MoHW-hudfix-asi

**荣誉勋章：战士（Medal of Honor: Warfighter）HUD 缩放修复 · ASI 插件**

由deepseek完成。

游戏UI 在 1080p 以上会停止缩放：游戏从 1920×1080 开始把 UI 切成 `NoScale`，4
但是这个插件并不能修复过场CG字幕过小的问题

 - 仅支持零售版 **MOHW.exe 1.0.0.3（build 322991）**。其他版本会因字节校验不通过而**不做任何修改**。

## 原理

MoHW 的 `UIMovieInstance::onViewResized`（`MOHW.exe` RVA `0x8BEA10`）：

```asm
008BEA6B  81 FF 80 07 00 00   cmp edi, 1920
008BEA71  72 18               jb  lowres
008BEA73  81 FB 38 04 00 00   cmp ebx, 1080
008BEA79  72 10               jb  lowres
008BEA7B  ...                 movss xmm0,[scale]   ; >=1080p: NoScale
008BEA89  EB 05               jmp apply
008BEA8B  BD 01 00 00 00      mov ebp,1            ; <1080p : ShowAll
apply:
          setSafeRect / setViewScaleMode(ebp) / setViewAlignment / setViewport
```

插件把 `0x8BEA6D`、`0x8BEA75` 改为 `0xFFFF`（阈值 65535），所有分辨率都会通过ShowAll，始终允许缩放。

**实际上这个问题甚至跟隔壁战地3同源，只不过BF3是720P开始无法缩放而MoHW是1080P，鬼知道EA在干什么**

## 安装
依赖游戏目录里已有的 `dinput8.dll`（ASI 加载器，进程启动时注入）。
## 启用
将MOHWHudFix.asi置入游戏根目录即可。
除游戏本身的dinput8.dll外不需要额外的加载器。
 - 本补丁的原理是dll注入，在多人联机游戏中可能被判为外挂
## 卸载
直接删除MOHWHudFix.asi和MOHWHudFix.log即可。
