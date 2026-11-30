# PowerShell example

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

Below is a sample PowerShell that will install VLC media player, Notepad++ and 7-zip software

On your Staff VM, open up Notepad and paste the code below.  Save the file to a location as app.ps1 (be sure to change the "Save as Type" to "all files".  Otherwise it will save as a txt file and will not work as a PowerShell script

Once saved, set the execution policy and then run the .ps1 script. Once completed, you should see the 3 apps on your system

Beginning of PowerShell code

-------------------------------------------------------------------------------------------------------------------------------------

$apps = @(
    "7zip.7zip",
    "Notepad++.Notepad++",
    "VideoLAN.VLC"
)

foreach ($app in $apps) {
    Write-Host "Installing $app..." -ForegroundColor Cyan

    winget install --id $app --exact --silent `
        --accept-package-agreements `
        --accept-source-agreements

    if ($LASTEXITCODE -ne 0) {
        Write-Warning "$app returned exit code $LASTEXITCODE"
    }
}

Write-Host "Installation attempts completed."

-------------------------------------------------------------------------------------------------------------

End of PowerShell code
