## Remoting
Good readup can be found [here](https://github.com/AppVeyor/AppRolla/wiki/Configuring-Windows-PowerShell-remoting)

    Get-Counter '\Memory\Available MBytes'
    Get-Counter '\Processor(_Total)\% Processor Time'
    Get-Counter -ListSet *memory* | Select-Object -ExpandProperty  Counter
    $operatingSystem = Get-WmiObject win32_OperatingSystem
    $freeMemory = $operatingSystem.FreePhysicalMemory
    $totalMemory = $operatingSystem.TotalVisibleMemorySize
    $memoryUsed = ($freeMemory/ $totalMemory) * 100
    $percentMemoryUsed = "{0:N2}" -f $memoryUsed

## WMI
Listening to [WMI events](https://foxdeploy.com/2016/12/16/registering-for-wmi-events-in-powershell).
