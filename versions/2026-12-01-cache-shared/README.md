# 2026-12-01 缓存／共享通道版

适用机型为 Sony α7C II（ILCE-7CM2），实测机身固件版本为 2.01。此目录收录当时使用的六个文件，保留完整的 `usr/` 相对路径。机身通过「开启机内 HDR 合成」总开关控制任务，对齐和分块去鬼影按程序默认配置执行。

## 文件用途

| 文件 | 机身目标路径 | 用途 |
| --- | --- | --- |
| [hdr-arw](usr/bin/hdr/hdr-arw) | `/usr/bin/hdr/hdr-arw` | 读取曝光包围 ARW，完成对齐、分块去鬼影、RAW 融合、LCh 高光处理和 DNG 输出。 |
| [appFw.so](usr/lib/appFw.so) | `/usr/lib/appFw.so` | 修改后的 AP 主程序，包含 HDR 总开关、拍摄组触发和合成提示的接入。 |
| [hdr-file-bridge.so](usr/lib/hdr/hdr-file-bridge.so) | `/usr/lib/hdr/hdr-file-bridge.so` | 将合成进程的文件操作接入机身文件服务，并通过共享内存传输 RAW 条带。 |
| [hdr-launch.so](usr/lib/hdr/hdr-launch.so) | `/usr/lib/hdr/hdr-launch.so` | 收集当前曝光包围组，向机内文件服务提交合成任务。 |
| [sd-server.so](usr/lib/hdr/sd-server.so) | `/usr/lib/hdr/sd-server.so` | 管理原生读写、DMM 缓存、任务生命周期和 JPEG 回放登记。 |
| [string_simplifiedchinese_f.uxc](usr/share/app/string_simplifiedchinese_f.uxc) | `/usr/share/app/string_simplifiedchinese_f.uxc` | 与 AP 配套的简体中文菜单文字资源。 |

## 完整性校验

[manifest.json](manifest.json) 列出六个文件的体积和 SHA-256，数值均与当时的机身读回记录一致。下载或解压后，在本目录用 PowerShell 校验：

```powershell
$manifest = Get-Content -LiteralPath './manifest.json' -Raw | ConvertFrom-Json
foreach ($entry in $manifest.files) {
    $file = Get-Item -LiteralPath $entry.path -ErrorAction Stop
    $hash = (Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256).Hash
    if ($file.Length -ne $entry.bytes -or $hash -ne $entry.sha256) {
        throw "文件校验失败：$($entry.path)"
    }
    Write-Output "校验通过：$($entry.path)"
}
```

## 实测记录与使用范围

三张未压缩 ARW 的一次实机任务成功生成了 `HDR03311.dng` 和 `HDR03311.jpg`。程序内部耗时 **29.149 秒**，完整模块耗时 **30.178 秒**，日志确认子进程已退出，本次任务的 DMM 和共享描述符已回收。计时条件见[性能记录](../../docs/performance.md)。

这六个文件是对当时机身状态中相关组件的快照。`appFw.so` 已包含该机身当时的既有修改。原路径用于识别各组件的位置，本目录本身不能作为 Sony 官方固件包刷入。相机操作前请阅读[设备风险与使用约定](../../docs/notices.md)。
