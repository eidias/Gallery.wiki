## Which packages should I use?
The starting point is to search by tag or term on [Nuget](https://nuget.org). The results should be qualified as followed:
1. Check versions and download count -> more downloads of recent versions is better
2. Number of active developers -> more is better
3. Check dependencies -> fewer is better, dependency on already installed packages is better
## Well-known packages by topic
### IoC container
1. [Autofac](https://www.nuget.org/packages/Autofac)  
2. [StructureMap](https://www.nuget.org/packages/structuremap)  
3. [Castle](https://www.nuget.org/packages/Castle.Core)  
4. [Unity](https://www.nuget.org/packages/Unity)  
5. [Ninject](https://www.nuget.org/packages/Ninject)  
### Mocking Frameworks
1. [Moq](https://www.nuget.org/packages/Moq)  
2. [NSubstitute](https://www.nuget.org/packages/NSubstitute)  
3. [RhinoMocks](https://www.nuget.org/packages/RhinoMocks)  
4. [FakeItEasy](https://www.nuget.org/packages/FakeItEasy)  
5. [JustMock](https://www.nuget.org/packages/JustMock)
### Web API
1. [Refit](https://www.nuget.org/packages/Refit/)
## Create a standalone NuGet package
### Create the package.nuspec file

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
### Create the module.psm file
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
### Create the init.ps1 file
This file becomes part of the package and is automatically run by NuGet the first time a package is installed. It is typically used to add additional commands to the [Package Manager Console](https://docs.microsoft.com/en-us/nuget/tools/package-manager-console) in Visual Studio. NuGet drives the project system to add references, content items, and MSBuild imports by calling into [DTE](https://msdn.microsoft.com/en-us/library/envdte.aspx), which is the top-level Visual Studio automation interface.

	param($installPath, $toolsPath, $package, $project)

	if (Get-Module | ?{ $_.Name -eq 'module' })
	{
	    Remove-Module module
	}

	Import-Module (Join-Path $toolsPath module.psm1)
### Create the package using PowerShell
To create the package nuget.exe is required, which can be directly downloaded from [nuget.org](https://dist.nuget.org/win-x86-commandline/latest/nuget.exe). The download process can be integrated in the PowerShell file.

	Start-BitsTransfer https://dist.nuget.org/win-x86-commandline/latest/nuget.exe
	Start-Process .\nuget.exe -ArgumentList "pack package.nuspec" -Wait
