# Fix Loading Issues #2

Running code in project $/FullyQualifyAssemblyLocation solves the issue of splattering the dlls around

The code in this project has been adapted from a soultion presented by Microsoft at
https://docs.microsoft.com/en-us/visualstudio/vsto/deploying-an-office-solution-by-using-windows-installer?view=vs-2019

This transforms the document's customProperties from this
```xml
<Properties xmlns="http://schemas.openxmlformats.org/officeDocument/2006/custom-properties" xmlns:vt="http://schemas.openxmlformats.org/officeDocument/2006/docPropsVTypes"> 
    <property fmtid="{D5CDD505-2E9C-101B-9397-08002B2CF9AE}" pid="2" name="_AssemblyLocation"> 
        <vt:lpwstr>MyFirstTemplate.vsto|bb4e6b6e-9e93-4b70-8077-5954ecf46713|vstolocal</vt:lpwstr> 
    </property> 
    <property fmtid="{D5CDD505-2E9C-101B-9397-08002B2CF9AE}" pid="3" name="_AssemblyName"> 
        <vt:lpwstr>4E3C66D5-58D4-491E-A7D4-64AF99AF6E8B</vt:lpwstr> 
    </property> 
</Properties> 
```
into this by prefixing the filename of the vsto with it's path
```xml
<Properties xmlns="http://schemas.openxmlformats.org/officeDocument/2006/custom-properties" xmlns:vt="http://schemas.openxmlformats.org/officeDocument/2006/docPropsVTypes"> 
    <property fmtid="{D5CDD505-2E9C-101B-9397-08002B2CF9AE}" pid="2" name="_AssemblyLocation"> 
        <vt:lpwstr>C:\Dev\GitHub\Word-VSTO-Template\MyFirstTemplate\bin\Debug\MyFirstTemplate.vsto|bb4e6b6e-9e93-4b70-8077-5954ecf46713|vstolocal</vt:lpwstr> 
    </property> 
    <property fmtid="{D5CDD505-2E9C-101B-9397-08002B2CF9AE}" pid="3" name="_AssemblyName"> 
        <vt:lpwstr>4E3C66D5-58D4-491E-A7D4-64AF99AF6E8B</vt:lpwstr> 
    </property> 
</Properties> 
```

Running of the exe built $/FullyQualifyAssemblyLocation is now integrated in as a PostBuild Event of MyFirstTemplate