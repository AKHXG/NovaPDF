# NovaPDF

手写 PDF 引擎（C/NDK）＋ Kotlin 阅读器的安卓客户端。

- 结构解析：xref 表 / xref 流 / 对象流 / 线性化，全部走自研 C 引擎
- 阅读器：左右与上下翻页、页宽铺满、三档纸色（白 / 护眼 / 夜间）、亮度滑杆
- 性能：双线程优先级渲染队列、页面磁盘缓存、低内存自适应

## 下载

在 [Releases](https://github.com/AKHXG/NovaPDF/releases) 里下最新的 `NovaPDF-<version>.apk`，覆盖安装即可，签名固定。

应用内也会自动检查这里的更新：书库页点版本号可手动检查。
