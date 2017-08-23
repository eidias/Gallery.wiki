## Useful tools
* [PowerShell Module Browser](https://docs.microsoft.com/de-ch/powershell/module)

## Remoting
Good readup can be found [here](https://github.com/AppVeyor/AppRolla/wiki/Configuring-Windows-PowerShell-remoting). In many situations you will have to skip the CA check upon connection as most Remotes PS ports don't use official certificates.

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

    $action = {
        Write-Host $Event.SourceEventArgs.NewEvent.TargetInstance.PartComponent
    }
    $query = 'SELECT * FROM __InstanceCreationEvent WITHIN 10 
        WHERE TargetInstance ISA "CIM_DirectoryContainsFile"
        AND TargetInstance.GroupComponent = "Win32_Directory.Name=\"c:\\\\Temp\""'
    Register-WmiEvent -Query $query -SourceIdentifier "WatchFolder" -Action $action
    Unregister-Event -SourceIdentifier "WatchFolder"

