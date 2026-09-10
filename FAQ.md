# 一些常见问题及解决办法

<details>
<summary>Linux 平台的问题</summary>

## 1、Linux系统下无法正常预览PDF文档，有以下日志

```
Sep 10, 2026 4:22:00 PM org.apache.pdfbox.io.IOUtils unmapper
严重: Unmapping is not supported.
java.lang.reflect.InaccessibleObjectException: Unable to make public jdk.internal.ref.Cleaner java.nio.DirectByteBuffer.cleaner() accessible: module java.base does not "opens java.nio" to unnamed module @4ee9e7ae
        at java.base/java.lang.reflect.AccessibleObject.throwInaccessibleObjectException(Unknown Source)
        at java.base/java.lang.reflect.AccessibleObject.checkCanSetAccessible(Unknown Source)
        at java.base/java.lang.reflect.AccessibleObject.checkCanSetAccessible(Unknown Source)
        at java.base/java.lang.reflect.Method.checkCanSetAccessible(Unknown Source)
        at java.base/java.lang.reflect.Method.setAccessible(Unknown Source)
        at org.apache.pdfbox.io.IOUtils.unmapper(IOUtils.java:284)
        at java.base/java.security.AccessController.doPrivileged(Unknown Source)
        at org.apache.pdfbox.io.IOUtils.<clinit>(IOUtils.java:105)
        at org.apache.pdfbox.pdmodel.PDDocument.<init>(PDDocument.java:164)
        at icu.hearme.vrain.utils.ExportPdf_jvmKt$preViewPdfPage$2.invokeSuspend(ExportPdf.jvm.kt:101)
        at kotlin.coroutines.jvm.internal.BaseContinuationImpl.resumeWith(ContinuationImpl.kt:34)
        at kotlinx.coroutines.DispatchedTask.run(DispatchedTask.kt:100)
        at kotlinx.coroutines.scheduling.CoroutineScheduler.runSafely(CoroutineScheduler.kt:586)
        at kotlinx.coroutines.scheduling.CoroutineScheduler$Worker.executeTask(CoroutineScheduler.kt:807)
        at kotlinx.coroutines.scheduling.CoroutineScheduler$Worker.runWorker(CoroutineScheduler.kt:717)
        at kotlinx.coroutines.scheduling.CoroutineScheduler$Worker.run(CoroutineScheduler.kt:704)

Sep 10, 2026 4:22:01 PM org.apache.fontbox.ttf.CmapSubtable processSubtype14
警告: Format 14 cmap table is not supported and will be ignored
Sep 10, 2026 4:22:01 PM org.apache.pdfbox.pdmodel.font.PDCIDFontType2 findFontOrSubstitute
警告: Using fallback font LiberationSans for CID-keyed TrueType font KaiTi
Sep 10, 2026 4:22:01 PM org.apache.pdfbox.pdmodel.font.PDType0Font toUnicode
警告: No Unicode mapping for CID+2477 (2477) in font KaiTi                    

```

将字体文件 `*.ttf` 放到 `/usr/share/fonts/truetype/` 目录下，然后运行命令 `sudo fc-cache -fv` , 重新启动程序即可。

> 系统自带字体可能仍然无法正确显示，尽量使用新添加的字体。
>
> 仅影响软件内PDF预览，不影响导出的PDF字体。


</details>

## 