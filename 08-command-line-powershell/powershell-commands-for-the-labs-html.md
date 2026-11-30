# PowerShell commands for the labs

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

CPU Stress

$jobs = 1..2 | ForEach-Object {

  Start-Job -ScriptBlock {

    while ($true) { [Math]::Sqrt(123456789) | Out-Null }

  }

}

Get-Job  to get list of running jobs to stop

Stop Job:  select the ID to stop the job

To increase RAM

$memory = @()

1..4 | ForEach-Object {

    $block = [byte[]]::new(512MB)

    for ($i = 0; $i -lt $block.Length; $i += 4096) {

        $block[$i] = 1

    }

    $memory += ,$block

}

To stop increasing RAM

$memory = $null; $block = $null; [GC]::Collect(); [GC]::WaitForPendingFinalizers()

PowerShell read-only investigation

Get-Process | Sort-Object CPU -Descending | Select-Object -First 10

Get-Service | Select-Object -First 20

Get-WinEvent -LogName System -MaxEvents 10

Get-ComputerInfo | Select-Object CsName, OsName
