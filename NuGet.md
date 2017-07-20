# Create a standalone NuGet package
## Create the package.nuspec file
    <?xml version="1.0"?>
    <package>
        <metadata>
            <id>demo</id>
            <title>demo</title>
            <version>0.0.0.0</version>
            <authors>Someone</authors>
            <description>Demonstrates standalone NuGet generation.</description>
        </metadata>
        <files>
            <file src="mylib.dll" target="lib\net40"/>
            <file src="myotherlib.dll" target="tools"/>
            <file src="..\lib\bin\*.*" target="tools"/>
            <file src="init.ps1" target="tools"/>
            <file src="module.psm1" target="tools"/>
        </files>
    </package>
## Create the module.psm file
    function Add-Something
    {
        [CmdletBinding()]
        Param(
            [Parameter(Mandatory=$True,ValueFromPipeline=$True)]
            $name
        )
        Process
        {
    	Write-Host "We are adding something."
        }
    }

    function Remove-Something
    {
        [CmdletBinding()]
        Param(
            [Parameter(Mandatory=$True,ValueFromPipeline=$True)]
            $name
        )
        Process
        {
    	Write-Host "We are removing something."
        }
    }

    Export-ModuleMember @('Add-Something', 'Remove-Something')
## Create the init.ps1 file
	param($installPath, $toolsPath, $package, $project)

	if (Get-Module | ?{ $_.Name -eq 'module' })
	{
	    Remove-Module module
	}

	Import-Module (Join-Path $toolsPath module.psm1)
## Create package in PowerShell
	Start-BitsTransfer https://dist.nuget.org/win-x86-commandline/latest/nuget.exe
	Start-Process .\nuget.exe -ArgumentList "pack package.nuspec" -Wait
