# Command Prompt batch file example

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

@echo off

title IT Technician Toolkit

color 0A

:MENU

cls

echo =====================================

echo        IT TECHNICIAN TOOLKIT

echo =====================================

echo.

echo 1. Display Computer Information

echo 2. Display Network Information

echo 3. Test Internet Connectivity

echo 4. List Running Processes

echo 5. Generate System Report

echo 6. Exit

echo.

set /p choice=Select an option:

if "%choice%"=="1" goto COMPUTER

if "%choice%"=="2" goto NETWORK

if "%choice%"=="3" goto PINGTEST

if "%choice%"=="4" goto PROCESSES

if "%choice%"=="5" goto REPORT

if "%choice%"=="6" goto END

echo Invalid choice

pause

goto MENU

:COMPUTER

cls

echo === COMPUTER INFORMATION ===

hostname

echo.

systeminfo | findstr /B /C:"OS Name" /C:"OS Version"

echo.

pause

goto MENU

:NETWORK

cls

echo === NETWORK INFORMATION ===

ipconfig

echo.

pause

goto MENU

:PINGTEST

cls

echo === INTERNET TEST ===

ping 8.8.8.8 -n 4

echo.

pause

goto MENU

:PROCESSES

cls

echo === TOP PROCESSES ===

tasklist

echo.

pause

goto MENU

:REPORT

cls

echo Creating report...

set REPORT=%USERPROFILE%\Desktop\SystemReport.txt

echo System Report > "%REPORT%"

echo ========================= >> "%REPORT%"

echo Generated: %DATE% %TIME% >> "%REPORT%"

echo. >> "%REPORT%"

echo COMPUTER NAME >> "%REPORT%"

hostname >> "%REPORT%"

echo. >> "%REPORT%"

echo NETWORK INFO >> "%REPORT%"

ipconfig >> "%REPORT%"

echo. >> "%REPORT%"

echo TASKS >> "%REPORT%"

tasklist >> "%REPORT%"

echo Report saved to:

echo %REPORT%

pause

goto MENU

:END

echo Goodbye!

timeout /t 2 >nul

exit
