# 2026-12-30：Windows 高 CPU 占用与可疑挖矿进程排查

## 概况

- **设备/系统：** Windows 电脑；具体型号和 Windows 版本未记录
- **问题类别：** 恶意软件 / 高 CPU 占用
- **状态：** 已缓解；安全收尾和账号保护情况未记录

## 现象

任务管理器出现异常高 CPU 占用（约 74%）。结束相关进程并停用最初发现的任务后，重启仍再次出现，说明当时还有另一个启动入口。

## 排查结果

1. 进程信息确认 `C:\Windows\SystemHealth\Update\python.exe` 运行 `xm_handler.py`，随后启动 `xmrig.exe`。XMRig 是挖矿程序；这条进程链与异常 CPU 占用相符。
2. 起初发现并停用了计划任务 `SysCheck2`，但它不是后续复发时的直接启动项。
3. 任务计划程序记录进一步定位到 `SysCheckX`：该任务以 `NT AUTHORITY\SYSTEM` 身份启动上述 Python。停用 `SysCheckX` 后，结束 Python 进程树，阻断了当时已确认的启动链。
4. Defender 曾检测并成功隔离 `Trojan:Win32/LummaStealer`，文件原路径为 `C:\ProgramData\logger_authenticate_x64\ASLFoundation.dll`。复查时原文件已不存在；Defender 记录显示该威胁非活动且 `DidThreatExecute=False`。
5. 复查时 `C:\Windows\SystemHealth\Update` 不存在、`xmrig.exe` 文件不在其原位置、当前没有 XMRig 进程；之后重启未再看到高 CPU 可疑进程。

## 已完成的处置

- 停用 `SysCheck2` 和后续定位到的 `SysCheckX`。
- 使用管理员 PowerShell 结束 Python 及其子进程（包含 XMRig）。
- 后续检查确认可疑载荷目录和 XMRig 文件已不在原位置，相关进程未运行。
- Defender 对 LummaStealer 检测项执行了成功隔离。

## 当前结论与限制

已知的矿工进程和启动链已停止，重启后症状没有再出现，因此记录为“已缓解”。这不能单独证明系统不存在其他残留，也不能证明 LummaStealer 过去从未执行。排查时对部分系统任务、服务和驱动的检查受权限限制。

对话中建议的 Defender 脱机扫描、之后再次完整扫描，以及从另一台可信设备更换重要账号密码并退出已有会话，没有可确认的完成记录；请按未确认事项处理。不要在 Defender 中允许或还原隔离项。

## 再次出现时

1. 打开管理员 PowerShell。若当前已经在普通 PowerShell 中，运行：

   ```powershell
   Start-Process powershell.exe -Verb RunAs
   ```

   在 Windows 用户账户控制（UAC）提示中选择“是”；在新打开的管理员 PowerShell 窗口中继续下面的命令。也可以从开始菜单搜索“Windows PowerShell”，右键选择“以管理员身份运行”。

2. 先记录进程 PID、可执行文件路径、命令行、父进程和时间，再处理进程；不要只结束 XMRig 子进程，因为启动器可能再次拉起它。
3. 在管理员 PowerShell 中查看指定进程（将 `12345` 换成实际 PID）：

   ```powershell
   Get-CimInstance Win32_Process -Filter "ProcessId=12345" |
     Format-List ProcessId,ParentProcessId,Name,ExecutablePath,CommandLine,CreationDate
   ```

4. 如果确认 Python 是启动器，先记录其信息，再结束它及其子进程：

   ```powershell
   taskkill /F /T /PID 12345
   ```

5. 查看最近的任务计划程序事件，查找启动来源；只停用证据指向的可疑任务：

   ```powershell
   Get-WinEvent -FilterHashtable @{
     LogName = 'Microsoft-Windows-TaskScheduler/Operational'
     StartTime = (Get-Date).AddMinutes(-15)
   } -ErrorAction SilentlyContinue |
     Where-Object { $_.Id -in 100,107,118,129,200,201 } |
     Select-Object TimeCreated,Id,Message |
     Format-List
   ```

   若日志未启用，管理员可启用后再观察新的启动记录：

   ```powershell
   wevtutil sl Microsoft-Windows-TaskScheduler/Operational /e:true
   ```

6. 运行 Defender 完整扫描；若复发或再次发现信息窃取木马，按 Windows 安全中心提示运行 Defender 脱机扫描。扫描前保存工作；脱机扫描会重启电脑。

## 后续安全事项

- 在可信设备上更换重要账号密码、退出已有登录会话，并检查邮箱、浏览器和金融账号的异常登录。
- 保持 Windows、Defender 实时保护和安全智能更新开启；不要为可疑文件添加排除项，也不要运行来源不明的激活器、破解包或管理员脚本。
- 若脱机扫描后仍出现新的 SYSTEM 启动项或信息窃取木马检测，备份个人文档后考虑使用可信安装介质重装 Windows。

## 参考

- [Microsoft：Windows 安全中心的病毒和威胁防护](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app)
- [Microsoft：保护历史记录](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app)
- [Microsoft：Trojan:Win32/LummaStealer](https://www.microsoft.com/en-us/wdsi/threats/malware-encyclopedia-description?Name=Trojan%3AWin32%2FLummaStealer)
