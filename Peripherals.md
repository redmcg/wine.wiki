# Logitech Extreme 3D Pro
1. Disable SDL by setting 'Enable SDL' off (with: `wine64 reg add 'HKLM\System\CurrentControlSet\ Services\WineBus' /v 'Enable SDL' /t REG_DWORD /d 0 /f`); and
2. Delete all registry entries with your PID and VID (for example: look in system.reg and remove any line with `VID_046D&PID_C215`)