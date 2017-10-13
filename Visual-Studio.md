## Speed-Ups
* Add references via dialog search box

## Customize options
* Disable adding * for new lines in multi-line comments
* Disable CodeLens

## Shortcuts
* Ctrl+Shift+F12 -> Move to next error
* (Ctrl+Shift+F12) -> Goto next error
* (Ctrl+.) -> Quick fix
* (Ctrl+,) -> Navigate/GoTo
* (Ctrl+Shift+Space) -> Cycle overloads	
* (Alt+F12) -> Peek to definition
* (Ctrl+Shift+b) -> Build
* (Ctrl+q) -> Quick Launch
* (Alt+Up/Down arrow) -> Move code up or down 
* (Ctrl+k, Ctrl+d) -> Format document (Take XML as sample)
* (Ctrl+m+l) -> Fold/Unfold code
* (Ctrl+k, Ctrl+c) -> Comment line		
* (Ctrl+k, Ctrl+u) -> Uncomment line

For more shortcuts visit Mads Kristensens [complete list](http://visualstudioshortcuts.com).

## Links
* [MSBuild Task Reference](https://msdn.microsoft.com/en-us/library/7z253716.aspx)
* [Custom Tool (Single File Generator) for Visual Studio 2015](https://www.codeproject.com/tips/1023337/custom-tool-single-file-generator-for-visual-studi)
* [Using Regular Expressions in Visual Studio](https://msdn.microsoft.com/en-us/library/2k3te2cs.aspx)
* [Developer Community](https://developercommunity.visualstudio.com)

## Notes
* Project References
* Shared Projects in VS2015  
* EditorConfig (VS2017)

## Automation
    $dte = [System.Runtime.InteropServices.Marshal]::GetActiveObject("VisualStudio.DTE.11.0")
    $dte.solution.Create("D:\Testing", "Acme.sln")
    $dte.solution.SaveAs("D:\Testing\Acme.sln")
