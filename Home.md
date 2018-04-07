# hoAddinTemplate

Template for EA Addins with [GUI](Gui) written in C#. The features are:

-  Add-In with [GUI](Gui)
   -  Add-In Tab 
   -  Add-In Window
-  Settings in *.json
-  WIX installer for admin and non admin install
   - Single Package authoring
     -  per user install
	 -  per machine install
	 -  GUI to install
   - Build *.msi with product number

See: [Install Add-In without Admin privileges](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/AddInWithoutAdmin)

![](images/hoAddinTemplateMenuFile.png)

My environemt:

- Windows
- VS 2017 community as IDE
- WIX 3.11 for installer package


   If you have ideas, requests or advice feel free to contact me or participate.

   Best regards,

   Helmut

## Make your Addin


   1.  Open in Visual Studio
   2.  Update References 
       - interop.EA.dll
       - Newtonsoft.Json (Package Manager)
       - WixUIExtension (hoAddinTemplateSetup to c:\Program Files (x86)\WiX Toolset v3.11\bin\WixUIExtension.dll, my installation)
       - Project properties: hoAddinTemplateRoot, Debug, Start external program=C:\Program Files (x86)\Sparx Systems\EA\EA.exe, my installation)
   3.  Create Entry in registry for Addin 'hoAddinTemplate'
       -  Key: HKEY_CURRENT_USER\Software\Sparx Systems\EAAddins\hoAddinTemplate
       -  Value: (Default)   hoAddinTemplate.Root
   4.  Build and test as release and debug
       - Install from: hoAddinTemplateSetup\bin\Release\en-us\hoAddinTemplate.msi
       - Advanced, per user Install, to install without admin rights!


## References

- [Install Add-In without Admin privileges](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/AddInWithoutAdmin)
-  [Exploring EA, Non-admin installation of AddIns](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/)
-  [Microsoft: Single Package Authoring](https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396)
-  [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/)
-  [Tutorial, Geert Bellekens: Addin in 10 Minutes](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)
-  [EA Forum: Distributing Add-Ins with no admin privileges](http://www.sparxsystems.com/forums/smf/index.php?topic=30809.0)
-  [WIX](http://wixtoolset.org/)
-  [DLL registration by yourself](http://www.sparxsystems.com/forums/smf/index.php/topic,30809.msg241338.html#msg241338)
-  [DLL registration by code](http://www.sparxsystems.com/forums/smf/index.php/topic,30809.msg241183.html#msg241183)
-  [Microsoft Component Object Model, COM](https://msdn.microsoft.com/en-us/library/windows/desktop/ms694363(v=vs.85).aspx)
-  [Sparx Tricks and Traps](http://sparxsystems.com/enterprise_architect_user_guide/13.5/automation/tricksandtraps.html)


