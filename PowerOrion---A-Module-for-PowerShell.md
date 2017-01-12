## What is it?
PowerOrion is a PowerShell Module, based on the Orion SDK. Essentially it is an attempt to take some of the sample scripts included in the SDK, and to convert those to PowerShell Cmdlets 
## Why A Module?
Converting this code into a module has several benefits:
1. By creating Cmdlets, actions can be performed much faster. For example, to add nodes, rather than editing a script and calling that, you can now just call something like
 $swis = Connect-Swis -UserName admin -Password "" -Hostname 10.160.5.75 
New-OrionNode -SwisConnection $swis -IPAddress 10.160.5.10
 	
 What this boils down to is when writing your own scripts, these can now be much smaller in size, and faster to develop, as a lot of the “plumbing” is already done (instead of having to copy and paste a 75 line script, you can now achieve the same in a couple of lines).
2.	It’s more intuitive, and fits conventional PowerShell Verb-Noun naming conventions
3.	By building in error handling, and through the use of defaults and parameter sets, there is less chance for user error. For example, when building statements in either the console or the IDE it can prompt on possible options for parameters. 
4.	Built-in documentation. By using native functionality in PowerShell help and examples can be included with the modules. 

## Installing the Module

You can get the PowerOrion files by cloning the SDK repo (`git clone https://github.com/solarwinds/OrionSDK.git`). PowerOrion will be in the `Samples\PowerShell\PowerOrion` directory. Or you can just grab [PowerOrion.psd1](https://raw.githubusercontent.com/solarwinds/OrionSDK/master/Samples/PowerShell/PowerOrion/PowerOrion.psd1) and [PowerOrion.psm1](https://raw.githubusercontent.com/solarwinds/OrionSDK/master/Samples/PowerShell/PowerOrion/PowerOrion.psm1) directly from GitHub.

The simplest way to install the module is to create a "PowerOrion" directory in either one of these module folders, one for the system and one for the current user.

System:        
$pshome\Modules 
(%windir%\System32\WindowsPowerShell\v1.0\Modules)

Current user:  
$home\Documents\WindowsPowerShell\Modules
(%UserProfile%\Documents\WindowsPowerShell\Modules)

- or -

$home\My Documents\WindowsPowerShell\Modules
(%UserProfile%\My Documents\WindowsPowerShell\Modules)

Then, in to this folder copy in the PowerOrion.psm1 and PowerOrion.psd1 files.

Finally, to load the module run

	Import-Module PowerOrion
	
To see a list of all commands:
		Get-Command -Module PowerOrion
		

For more information on installing and using modules see

	Get-Help About_Modules
