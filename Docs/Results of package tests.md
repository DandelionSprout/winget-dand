♪ = Made it to extras before its cutoff/death date. RIP 2026-2026.

## Packages uncreatable for various reasons (Unsorted):
* "Overføringsverktøy for brukere (veiviser for overføring av innstillinger)" (Missing OCMANAGE.dll)
* `https://catalog.update.microsoft.com/Search.aspx?q=kb5007651` (Fails to install)
* `https://github.com/shorthorn-project/One-Core-API-Binaries/releases` (Very unusual type of self-extracting file)
* `https://winget•tplant•com•au/cache/source(2)•msix` / WingetPkgsSource / winget-font (All but `winget-font` are updated upstream too often. Installing the source MSIX, does not actually add it as a source repo. The pkgs pipelines can't handle it either; see `https://github.com/microsoft/winget-pkgs/issues/400253`. And `winget-font` is in essence dead; see `https://github.com/pl4nty/winget-extras/pull/746`)
* ♪ AMD Ryzen Master (Very weird installer)
* ASUS Business Manager (Strange installer)
* ASUS Device Discovery (Error 2147753984)
* Cisco Packet Tracer (Installer is behind a login wall)
* COAA.PlanePlotter (Pipeline bug treats the launch prompt as that it hasn't finished installing)
* crypto20111.IDR (Has disasm as a post-installation dependency; hard to tell which disasm version is the correct one)
* DirectXInput (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* DS2vJoy (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* DS5Windows (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* DualSense4Windows (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* DualSenseCompanion (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* DualSenseMapper (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* DualSenseX (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* DuckStation's .exe installers (Heavily customised installer)
* EitherMouse ("System.Xml.XmlException: 'v3' is an undeclared prefix."; `https://stackoverflow•com/questions/7557464/workaround-for-undeclared-prefix-error-on-xelement-load`)
* ELowry Winget Updater (Its attempts at removing the "Unknown" version status of many of my apps, caused problems for at least Sublime Text and TrackMania United Forever)
* ♪ EpicGames.EpicOnlineServicesSDK.C (Constantly error -2147467260)
* Epson Fax Utility (Requires separate scanner drivers)
* Firefox's MSI installers (Winget fails to realise that the installation has finished)
* FMCM (Requires post-installation folder movement)
* FS-UAE (Requires manual folder moves)
* gg sans (Absurdly restrictive licence)
* GNU.APL (Missing "cyggcc_s-1.dll")
* hіfihеdgehоg anything (Practising Сhristian and/or Mоrmоn)
* irzyxa.Volume2 (The 2025 x64 builds throw "DAMAGE: after Normal block (#56) at 0x02CE1860" errors; see https://github.com/irzyxa/Volume2/issues/383)
* IwaraTool (Comically large amounts of malware engine detections)
* jklewa.ATVDesktopRemote (Requires Python 3, but which Python 3.x version should be specified?)
* KB9114440 Network Diagnosis ("Not enough memory resources available (...)")
* LogExperts.LogExpert (Fails to detect .NET Runtime 10 x64 installations)
* Lynx Browser ("No SSL library found" seemingly no matter what)
* MediaWiki (Its only .exe-s in the zip archive are outdated Lua installers)
* Microsoft Audit Collection Services for UNIX/Linux (Has Microsoft System Center Operations Manager as a dependency)
* Microsoft Log Monitor / LogMonitor / Windows Container Tools (Requires a config JSON that is not automatically created)
* Microsoft Monitoring Agent / MOMAgent (Error 1603)
* Microsoft SQL Server 2025 Evaluation Edition (Refuses to recognise /ENU when Windows 11 is set to nb-NO)
* Microsoft System Center 2025 Operations Manager Server / SetupChainerUI.exe / SCOM 2025 (Requires manually setting the name of the "/SqlServerInstance")
* Microsoft System Center Operations Manager Web Console (Error 1943)
* Microsoft System Center Orchestrator Service Management Automation Web Servers (Requires turning on the IIS service "Basic Authentication")
* Microsoft System Center Service Management Automation Runbook Worker (Requires manually setting SERVICEACCOUNT and SERVICEPASSWORD)
* Microsoft System Center Virtual Machine Manager Client (Winget-pkgs can't silently install it)
* Microsoft.DotNet.docfx (Post-installation error "Cannot find config file C:\(...)\docfx.json"; and also the absurd decision to lock off the entire `Microsoft.DotNet` namespace)
* Microsoft.DotNet.Native.Framework.1.3 (No known Microsoft-owned distribution places for 1.3.24211.0; and also the absurd decision to lock off the entire `Microsoft.DotNet` namespace. Furthermore, Team .NET rejected the idea of a Microsoft.DotNet.Native.Framework(.2.2) in `https://github.com/dotnet/runtime/issues/139258`, making any further Native packages in pkgs impossible.)
* Microsoft.DotNet.Native.Runtime.1.7 (No known Microsoft-owned distribution places for 1.7.27422; `https://www.nuget.org/packages/Microsoft.Net.Native.Compiler/1.7.6` only has 1.7.25531; and also the absurd decision to lock off the entire `Microsoft.DotNet` namespace. Furthermore, Team .NET rejected the idea of a Microsoft.DotNet.Native.Framework(.2.2) in `https://github.com/dotnet/runtime/issues/139258`, making any further Native packages in pkgs impossible.)
* Microsoft.Edge.GameAssist (Team Edge decided that MV3 was a good idea. It is not.)
* Microsoft.EnterpriseManagement.GatewayApprovalTool («Could not load file or assembly 'Microsoft.EnterpriseManagement.DataAccessLayer, (...)»)
* Microsoft.HIS.2020.MigrationTool / Host Integration Server (Overly complicated to use)
* Microsoft.MIDI.LoopbackService (Pipelines bafflingly complain about error 2180251649)
* Microsoft.ReportViewer 2015 (Has "Microsoft System CLR Types for SQL Server 2014" as a dependency)
* Microsoft.WindowsAppRuntime.DDLM.2.msix (Has Microsoft.WindowsAppRuntime.2.msix as a hard dependency, which must be of the same version and which is unlikely to be noticed as being already installed.)
* Mozilla Maintenance Service (Its Mozilla developers got *really* pissy about it)
* Mozilla Thunderbird Nightly ("Device wide install for msix type is not supported in packaged context.")
* MPSeal («Could not load file or assembly 'Microsoft.EnterpriseManagement.Core, (...)»)
* MSI NBFoundation Service (The installer at https://github.com/xchwarze/msi is clearly unofficial)
* Norton anything (No easily apparent installer URLs, and I can't be bothered to look deeper into URLs since it's Norton)
* NTCore DisasMSIL (Its only .exe is a non-interactive test)
* PadSense-CE (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* Path of Exile 1 standalone client (Conflicting indications on whether the installer is behind a login wall or was delisted years ago)
* PatrickGaskin.PulseAudio / pgaskin (Setup installer doesn't work; while the portable `pulseaudio•exe` fails with `../../src/pulseaudio/src/pulsecore/core-util.c: Secure directory creation not supported on this platform.`)
* PDFMachine (.exe is in a .zip inside a .zip)
* PHP "Test Pack" ("The package file is not a valid zip archive.")
* PHP.PHP "tests package (phpt)" ("The package file is not a valid zip archive.")
* pl4nty.winget-pkgs-selfhost (Its GitHub repo's owner stated it wasn't his app.)
* PostGIS for PostgreSQL (Requires post-installation folder moves)
* Project Diablo 2 (Apparently has the Diablo games as hard dependencies in order to be installed)
* PSAppDeployToolkit ("This application is designed to be used with the PSAppDeployToolkit PowerShell module and should not be directly invoked.")
* PyEnv (Error 240)
* Python's appendpath.msi (Installer crashes silently with 0xc00000FD)
* Python's core.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's core_d.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's core_pdb.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's dev.msi (Installer crashes silently with 0xc00000FD)
* Python's dev_d.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's doc.msi (Installer crashes silently with 0xc00000FD)
* Python's exe.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's exe_d.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's exe_pdb.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's freethreaded.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's freethreaded_d.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's freethreaded_pdb.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's lib.msi (Installer crashes silently with 0xc00000FD)
* Python's lib_d.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's lib_pdb.msi ("The TARGETDIR variable must be provided when invoking this installer.")
* Python's path.msi (Installer crashes silently with 0xc00000FD)
* Python's pip.msi (Is merely a bootstrap, and not the actual pip package)
* Python's tcltk.msi (Installer crashes silently with 0xc00000FD)
* Python's test.msi (Installer crashes silently with 0xc00000FD)
* Python's ucrt.msi (Installer crashes silently with 0xc00000FD)
* RabbitMQ (Installation fails with error 21; probably warrants re-testing)
* RadioDJ (Requires a very, very insecurely configured MySQL in order for a silent installation to succeed)
* RetriX ("An error occured during the app package analysis")
* Samsung Browser for Windows (MV3 browser)
* Samsung.Escargot (Depends on the WebAssembly library "Walrus", for which no executables exist)
* SF Mono (.dmg file)
* Some kind of W10-supported app with "Gait" in its name, circa 7 letters, its main menu had a grey 3D model walking. Saw the app at a Stadium Ski store in Åre, but instantly forgot its full name, and now I can't find it again. The app is not present at the Stadium Outlet store in Tiller.
* SQL Server SSMA for Access (Has Microsoft Data Access Objects libraries as a hard dependency, for which no installer URL is known.)
* Tizen Studio (`https://samsungtizenos•com/docs/sdk-tools/dotnet/vscode/baseline-sdk/common-tools/overview` strangely claims that the non-VC versions, quote, "must not be installed or used.")
* Tor Tails (Is an .img file)
* Update Root Certificates ("The package file is not a valid zip archive.")
* UpdateStar (Microsoft Defender considers it PUP. The app also isn't all that good.)
* vDS (Has a hard dependency that is made by an utter dіsgustіng sсumbag of a br*ny)
* VibeMate (No extension support)
* Vuze ("could not create unpack process")
* WinDump (Has Npcap as dependency)
* Yamaha Vocaloid (.exe is in a .zip inside a .zip)
* ♪ Bluegrams.ScreenRuler (Supposedly broke repo guidelines about SourceForge)
* ♪ Command & Conquer: Red Alert 2 & Yuri's Revenge (Has the paid version of Red Alert 2 in a hardcoded folderpath as a dependency for silent installs)
* ♪ GarudaLinux.FireDragon (ARM64 version has a false positive "Can't install silently" pipeline error)
* ♪ Microsoft System Center Orchestrator Runbook Designer (Pipelines get stuck)
* ♪ Microsoft Visual C++ 2012/2013 Redistributable Arm32 (Incompatibility of the ARM64 pipelines. I too wasn't able to get it working on 23H2 ARM64, and I haven't for the bloody life of me been able to run W10 18H2 in any way on the Samsung Galaxy Book Go 4GB.)
* ♪ Microsoft.AccessibilityInsights (Its dev was pissy about it as of 2023)
* ♪ Microsoft.DotNet.Runtime.1_1 (The absurd decision to lock off the entire `Microsoft.DotNet` namespace)
* ♪ Microsoft.vcpkg (Post-installation requires a separate vcpkg-root app)
* ♪ MozillaBuild (Not all that useful, since end-users must still build the post-installation files on their own)
* ♪ Wine Mono (Bafflingly tries to start a 2nd installer for a support tool before having finished the 1st installer. The 2nd installer also fails with error 2762.)
* ♪ USBip-win(2) (Apparently requires driver test-signing system mode?)
* Collabora Office (Version number in registry collided with LibreOffice; while as of August 2026 it was no longer possible to determine if any installer URLs still existed.)
* Microsoft.WindowsAppRuntime.2.msix (Does not show up as an installed app post-installation)
* Microsoft.WindowsAppRuntime.Main.2.msix (Has Microsoft.WindowsAppRuntime.2.msix as a hard dependency, which must be of the same version and which is unlikely to be noticed as being already installed.)
* Microsoft.WindowsAppRuntime.Singleton.2.msix (Has Microsoft.WindowsAppRuntime.2.msix as a hard dependency, which must be of the same version and which is unlikely to be noticed as being already installed.)
* ShowKeyPlus (.exe is in a .zip inside a .zip)
* Nagi Anthonyy232's ARM64 versions (The `wminet_utils.dll` glitch)
* Sefirah shrimqy's ARM64 versions (The `wminet_utils.dll` glitch)
* Avast Secure Browser (Is MV3)
* FreeCOM by FreeDOS (Its executable has the .com file extension instead of .exe)
* WinMerge Context Menu Package ("Windows cannot install package WinMerge_1.0.8.0_neutral__(...) because it must be installed with an external location. (0x80070032)")
* Microsoft Edge Beta ARM64 MSIX ("App installation failed with error message: Windows cannot install package Microsoft.MicrosoftEdge.Beta_(…)_arm64__8wekyb3d8bbwe because this package is not compatible with the device. The package can only be installed on the following device families: Windows.Core Windows.Holographic Windows.Xbox (0x80073cfd)")
* ASUS "Utility supports MFP (Multi-function Peripheral, MFP or All-in-One Printer)" / ASUS Printer Setup Utility (Customised installer)
* Microsoft Edge Update Setup, as seen on `https://edgeupdates•microsoft•com/api/products/` ("Unknown installer error")
* TrumpBsAlert (While it has no problems running on my PC, it crashes during startup when run in Windows Sandbox for unclear reasons)
* Voicemod (Installer is behind a login)
* AnWave (.rar file)

## Entire companies that I myself would have my doubts about:
* NVIDIA anything (Considering the 2026 megascandal, or perhaps magascandal, it's not tempting for me to add more of their apps). Ones with other problems on top of that:
* * NVIDIA Mellanox WinOF-2 (Installer fails for no apparent reason)
* * NVIDIA Texture Tools Exporter (Installer is behind a login wall)
* * NVIDIA FrameView SDK (No currently known standalone installer URLs)
* * NVIDIA HD Audio Driver (No currently known standalone installer URLs)
* * Nvidia.Nsight.Systems (〜30min time-expirant installer URL)
* * NVIDIA Control Panel (AppX inside self-extracting 7Z, no currently known installer switches dedicated to it.)
* * NVIDIA.CCCL ("No supported installer(s) found in zip archive.")
* HP anything (Involved in [corruption that aims to destroy my home country](https://newrepublic.com/post/216672/list-white-house-ballroom-donors-trump-corruption)). Ones with other problems on top of that:
* * HP Detect My Device / HP Web Products Detection (Error -3)
* * HP Documentation (No known installer URLs)
* * HP Inc. Energy Star (No known installer URLs)
* * HP Connection Optimizer (No apparent silent switches)
* * HP Universal Printer Driver / Universal Printing (Can't be silently installed)

## No known installer URLs:
* "Hikvision (mvu3v) MvisionUSB"
* Altova XML-Schema Manager
* ASUS Armoury Crate SE Service (The "Armoury Crate SE Installer" just installs the regular Armoury Crate)
* CertsUpdater Saber Interactive
* CodeMeter Runtime Kit Reduced
* HHDSoftware.HexEditorNeo.Sparse (No known standalone installer URL)
* Keysight Licensing Daemon / Keysight License Server (No known functioning installer URL)
* Microsoft Access Database Engine 2010 (No installer URL is known to still exist)
* Microsoft Consumer Hub v3
* Microsoft SQL Server 2019 LocalDB (No known standalone installer URL)
* Microsoft Windows Application Compatibility Fix Database
* Microsoft WindowsWorkload pretty much anything
* Nahimic 2 ("All access to this object has been disabled")
* Mono ≥6.14.1 by WineHQ
* NinjaOne (No known installer URLs)
* OneDrive Photos (No known standalone installer URLs)
* PlayStation Link PC Driver
* Riot Client (No immediately known standalone installer URL)
* Rockstar Games SDK (No known standalone installer URL)
* Samsung.Odin (No widely established installer URLs)
* Scoop
* Stellar Codec Pack
* Tavernworker (Unless Blacksmith Launcher counts as one)
* Unlocker
* vs_CoreEditorFonts
* WestlawVideoClipping (No known standalone installer URL)
* Wine Mono Windows Support (No known standalone installer URL)
* WinRAR Shell Extension (No known standalone installer URL)
* Xensam Xearch
* Zygor Client (Installer is behind a login wall)
* Microsoft EpmShellExtension (Its MSIX is only present post-installation after installing `EPMAgent.msi`, and no known ZIP of EPMAgent exists)
* Microsoft PowerToys PowerRename Context Menu (The Releases page only offer .exe-s, and `PowerRenameContextMenuPackage.msix` is not hosted in the PowerToys repo despite that generator scripts for the MSIX are there)
* Microsoft WindowsWorkload.PSTokenizerShared.Data
* OpenAI Codex Primary Runtime (Neither the Codex repo nor any of the ZIP files in Releases contain the MSIX)
* AdobeAcrobatReaderCoreApp
* Notepad++ NppShell.msix (Is not in the portable ZIPs that I could tell)
* Microsoft PowerToys Command Palette (The PowerToys repo makes conflicting claims on where the MSIX is, none of which are correct)
* Microsoft Defender On-device Registry Filter / MdOdrMcpFilterPackage / MdOdrMcpFilter
* Update for Windows (KB5001716) (.msi version)
* Xbox Service
* PeaZip Configuration
* OneNote Virtual Printer
* Microsoft.OneDrive.Photos
* NESticle
* Microsoft Visual Studio Setup WMI Provider

## Can't be silently installed:
| App | Cause (if specific) | PackageUrl | Had pkgs PR
| --- | ------------------- | ----- | -
| Mousemux | | `https://www•mousemux•com/files/mousemux-v2-installer.exe`
| Anything that uses InstallForge | No silent switches | N/A
| Arm Performance Studio | Generic error 1603 when run silently | `https://developer•arm•com/tools-and-software/arm-performance-studio#Downloads`
| Astrometa DVB-T2 Driver | Throws Error -5, "File not found", for whatever unholy reason I spent 1½ hours failing to figure out how to solve | `https://www•.astrometa•com•tw/news/index•html` |
| ASUS Device Discovery | InstallShield inside an InstallScript | `https://www•asus•com/networking-iot-servers/wifi-7/all-series/asus-rt-be92u/helpdesk_download` (Windows 11 64-bit) | 
| ASUS Support Agent | No silent switches | 
| Audeze.AudezeHQ | | | [Issue](https://github.com/microsoft/winget-pkgs/issues/124308)
| BrunnerInnovation.vJoy | Gets stuck on the last prompt, "vJoy installed successfully" | | [Yes](https://github.com/microsoft/winget-pkgs/pull/314549)
| Clue digital ordbok | Can't be silently installed, especially as its MSI version is fake | `https://clue-online•no/nb`
| CM&V.DVBViewerDemo | | 
| CyberLink pretty much anything | No silent switches | 
| Devail1.WindowCenterResize | | | [Yes](https://github.com/microsoft/winget-pkgs/pull/312322)
| Epson Firmware Updater | |
| Epson Product Setup | |
| Fluent Store | | | [Yes](https://github.com/microsoft/winget-pkgs/pull/247942)
| Fujitsu/Ricoh ScanSnap Home | Custom installer inside an InstallScript | `https://www•pfu•ricoh•com/imaging/ssacc/en/sshoffline•html` | [Yes](https://github.com/microsoft/winget-pkgs/issues/101044)
| GamesCleaner setup | |
| Google WebP codec | No known silent parameters despite being a WIX | `https://storage•googleapis•com/downloads•webmproject•org/releases/webp/index•html` | [Issue](https://github.com/microsoft/winget-pkgs/issues/86103)
| Intel Memory and Storage Tool CLI | | `https://www•intel•com/content/www/us/en/download/19520/intel-memory-and-storage-tool-cli-command-line-interface.html`
| K7 Antivirus Premium | | `https://www•k7computing•com/us/home-users/antivirus-premium` | 
| Microsoft.WindowsHardwareLabKit | |
| Mideej | | 
| Nevrona Rave Reports | | | [Yes](https://github.com/microsoft/winget-pkgs/pull/156144)
| NextPVR | No apparent silent switches | 
| On-premises data gateway Microsoft | | | [Issue](https://github.com/microsoft/winget-pkgs/issues/279746)
| PowerPanel Business Local/Remote | Gets stuck on "Please select one component to install." | | [Issue](https://github.com/microsoft/winget-pkgs/issues/98381)
| Qt Linguist | | | [Issue](https://github.com/microsoft/winget-pkgs/issues/267413)
| Rockchip Driver Assistant | Heavily customised installer | 
| TuneBlade | | | [Issue](https://github.com/microsoft/winget-pkgs/issues/126993)
| Unident Onepix Server | Extremely heavily customised MSI-disguised-as-.exe, with various parts including the licence acceptance and SQL login credentials having no known ways to skip. | `https://onepix•app/en/download` | 
| VirtİO's MSI versions | | | [Yes](https://github.com/microsoft/winget-pkgs/pull/398701)
| Virtual AC3 Decoder | Has VB-CABLE Virtual Audio Device as a dependency | 
| VIVEPORT | No silent switches | 
| wxTED | Gets stuck on a prompt on whether to restart Explorer•exe or not | 
| Yamaha.AG08Controller | |
| Yamaha.ConsoleFileConverter | | | [Yes](https://github.com/microsoft/winget-pkgs/pull/273962)
| Yamaha.DM3Editor | |
| Yamaha.MOXFRemoteEditor | | | [Yes](https://github.com/microsoft/winget-pkgs/pull/273964)
| ZoneAlarm Free Antivirus | |
| GIGABYTE OSD Sidekick | Gets stuck on the final prompt ("Finish") | `https://www•gigabyte•com/us/Support/Utility/Monitor` | [Issue](https://github.com/microsoft/winget-pkgs/issues/502237)
| FabFilter Total Bundle | Customised installer | `https://cdn-b•fabfilter•com/downloads/fftotalbundlex64•exe`

* ♪ 'Vense Connect (Driver install prompt that can only be closed manually)
* ♪ 'Vense Remote (Driver install prompt that can only be closed manually)
* ♪ Artifex Software Ghostscript
* ♪ AVerMedia anything
* ♪ EqualizerAPO(64) (Gets stuck on "Please select the devices for which Equalizer APO is to be installed.")
* ♪ Final Fantasy XIV
* ♪ Genshin Impact / MiHoYo / HoYoPlay / Cognosphere
* ♪ InstallForge
* ♪ Locale Emulator
* ♪ Microsoft Remote Desktop Connection (No known silent switches)
* ♪ Npcap
* * ♪ Sniffnet (Has Npcap as a dependency)
* ♪ Ultra HD Blu-ray Advisor (`/S /v/qn` fails to make InstallShield progress silently for this app; a strange "Customer Information" prompt is possibly a factor)
* ♪ Xbox main EXE (No known silent switches)
* ♪ FreeFileSync
* ♪ ESET Online Scanner
* ♪ VB-CABLE Virtual Audio Device
* ♪ TeX Live
* ♪ TP-Link.tpPLC
* ♪ WinPcap
* ♪ Konami e-Amusement / Konast / Amusement Game Station ("This installer can only be run in full UI mode")
* ♪ Microsoft Office Subject Interface Packages for Digitally Signing VBA Projects / Sips
* Adobe Fresco
* LINE Desktop / Life on LINE (No silent switches)
* Pixia (Silent installation fails with error 4294967292)

## Can't be silently installed (Known to initiate driver installers):
* AlkaidLab.foundation-sunshine
* Arm Keil MDK-ARM
* Saleae.Logic2 (Driver install prompt that can only be closed manually)
* SPICE Guest Tools (Driver install prompt that can only be closed manually)
* Motorola Software Fix (Driver install prompt that can only be closed manually)
* Jigsaw.OutlineClient (Driver install prompt that can only be closed manually)
* BenQ anything (Gets stuck on pointless VCredist installation prompt)
* VueScan (Driver install prompt that can only be closed manually)
* Thrustmaster.TARGET (Driver install prompt that can only be closed manually)

## App is pointless:
* VLC FreeSans font (Pointless due to it being a singular GNU-available font)
* gnome.phodav (Almost certainly an outdated version of Spice.SpiceWebDAVd)
* GNU.gzip (Probably made irrelevant and extremely outdated by GnuWin32.Gzip)
* Microsoft Defender Antivirus security intelligence updates (It's only relevant for offline computers, but offline computers can't use Winget.)
* Microsoft.ShaderConductor (Pointless due to containing an outdated version of Microsoft.DirectX.ShaderCompiler)
* Microsoft.SimpleRemote (Pretty much just one big vulnerability + Depends on another and unknown app)
* Mozilla.Firefox.EMEfree (The app is completely pointless)
* ASUS XG-C100C 10G Adapter Driver (Is an older version of `aqnic650.inf`)
* McAfee Safe Connect (Was allegedly shut down in mid-August 2026)
* ASUS PCE-BE6500 Bluetooth Driver (Is an older version of `mtkbtfilter.inf`, a.k.a. MediaTek Bluetooth Adapter)
* ASUS PCE-BE6500 Tri-band PCIe WiFi Adapter (Is an older version of `mtkwecx.inf`, a.k.a. MediaTek Wi-Fi 7 MT7925 Wireless LAN Card #6)
* Klarna Desktop App (Turned out to be such a successful phish that I myself nearly fell for it. Those guys were pros.)
* TurtleWoW (Was shut down)
* Intel® Wireless Wi-Fi Drivers / Intel PROSet/Wireless Software (No longer writes to registry as of 24.60)
* Bitwarden Web Self-Hosted (Its only executable is an icons-font)
* Nvidia 3DVision USB Driver (Focus should be given to nv3d-vision-restoration, `https://github.com/pancreations/nv3d-vision-restoration`, instead)
* AirMac (Exact clone of AirPort)
* Optimized-azerty-win springcomp (I have to presume that Microsoft is right about [it being in ≥24H2](https://learn.microsoft.com/en-us/globalization/keyboards/azerty_english).)

## App doesn't work or is incomprehensible:
* Abdi-Suufi.WeatherApp
* Apertus Forecast
* BrianPeek.MultipleWiimoteTester/WiimoteLib
* Egyptology Extended
* EuanRiggins.BulkURLOpener
* GamesCleaner portable ("Zugriffsverletzung bei Adresse 004CFF50 in Modul 'GamesCleaner.exe'. Lesen von Adresse 00000000")
* GNOME Glom (Crashes on launch)
* Hydraulic.Conveyor
* `https://github.com/dekotan24/iwara-downloader`
* JFrog.ArtifactoryCommunityEdition
* lixkote PRIExplorer ("This application could not be started")
* Microsoft GDI+ Detection Tool
* Microsoft Office 365 Centralized Deployment Checker
* Microsoft SQLToolsService Migration
* Microsoft.Azure.WindowsVMAgent
* Microsoft.Delprof
* Microsoft.legacyapp
* Microsoft.settingchange
* Microsoft.SystemCenterManagement(...)
* Microsoft.Teams.NetworkAssessmentTool
* Microsoft.WindowsAppRuntime.2.Experimental
* Mupen64Plus-Core (Incomprehensible setup process)
* NETGEAR.RAIDar (Fails to detect Java system installations)
* osmanonurkoc.WinGetInstaller
* Samsung CHashApp / ScanAndDecode
* samuelngs.apple-emoji-ttf
* UniGetUI Widgets (Compatibility removed in newer UniGetUI versions; see `https://github.com/Devolutions/UniGetUI/issues/4798`)
* winget-new-repos DanielTaufiq
* Microsoft.PhyloD (App's purpose and commands are incomprehensible)
* Microsoft GameInputRawInputProxy (Its .exe doesn't seem to do anything)
* DriverIdentifier (Running it results in "action: scan not found")
* SetupAdmin.exe Apple
* ♪ EdenwareApps.Megacubo
* ♪ Microsoft ROS / Robot Operating System (Completely incomprehensible how it works)

## All sorts of certificate errors:
|   |   |
| - | - |
| • 2fast (ZIP)<br>• ActualBudget AppX<br>• AdventurerClientJS AppX<br>• AnyFSE AppX<br>• Baulk AppX<br>• Bifrost/SamloaderKotlin MSIX<br>• BookViewer3 / BookViewerApp3 (ZIP)<br>• chARpack AppX<br>• Cynnexis Tide MSIX<br>• FluentFlyouts (MSIXBundle)<br>• Flycast AppX<br>• gabboxl.FluentWeather (MSIXBundle)<br>• Gorilla UI<br>• HDRImageViewer (ZIP)<br>• Hiddify MSIX<br>• Houseclub FrayxRulez (MSIXBundle)<br>• Intag MSIX<br>• IRCameraView (ZIP)<br>• KeePassPasskey (ZIP)<br>• Kodi MSIX<br>• LibreWolf MSIX | • LRReader (MSIXBundle)<br>• Microsoft eBPF for Windows - MSI (Doesn't have a valid signature... in an MSI file)<br>• • Microsoft.bpf_performance (Has "eBPF for Windows (MSI)" as a post-installation dependency)<br>• Microsoft.SensorExplorer / busiotools (MSIXBundle)<br>• Mockoon AppX<br>• Mélodie Feugy AppX<br>• Ossia Score AppXBundle<br>• Passbolt (ZIP)<br>• RetroArch AppX<br>• RevoltChat AppX<br>• SimpleWeather (MSIXBundle)<br>• TasksORG MSIX<br>• TheElixZammuto Moonlight UWP (MSIXBundle)<br>• TouchXRPT (ZIP)<br>• Tracky-Mouse MSIX<br>• UltraPad/RectifyPad MSIX<br>• underpig1 Octos MSIX<br>• Unpaint (Running it portably throws "MSVCP140_ATOMIC_WAIT_APP.dll not found")<br>• VideoLAN.VLC-UWP (Also lacks "SharedLibrary.dll", etc.)<br>• WebcamOnDesktop (MSIXBundle)<br>• Wino Mail (MSIXBundle)<br>• XBSX2 (MSIXBundle)<br>• Bitwarden MSIX<br>• Raycast (Running it portably crashes on launch)

## Time-expirant installer URLs:
* 3DMark (≤ 3min)
* ASUS anything on rog•asus•com (Fixable by changing the URL to `dlcdnets`)
* Azure VPN Client (Version on appcenterMS has time-expirant installer URLs)
* BlackBerry Access (≤ 5min)
* Citrix DeviceTrust Client Extension
* Cricut Design Space (〜60min)
* Game Jolt anything (24 hours)
* ItchIO anything except its main client (1min)
* Panda3DS' nightly builds
* Realtek anything (5min)
* Splice Instrument (1min)
* McAfee WebAdvisor (3〜6 days)
* Syrinscape Online
* Readwise Reader
* reWASD
* STMicroelectronics stuff (Single-use installer URLs)
* Badgy Premium Suite 2 (1〜2 hours)
* Klim Test Fonts
* Eclipso Toolbox (+ Can't be silently installed)
* DaVinci Resolve

## HTTP "Forbidden" or similar:
* AltDVB
* AmpliTube
* ASUS anything hosted on asuswebstorageCOM (HTTP "Unauthorised")
* BatchPatch (Installer download is somehow generated client-side from a "tmstv" script thingie)
* download-center•epson•com
* ExecTI Winaero
* FTDI CDM Driver Package (…) / FTDI Chip
* IK Product Manager
* Marvell anything
* Mod The Sims anything
* Native Access
* No$gba
* phpBB•com
* Segger J-Link (Anti-bot measures for its download link)
* AMD pretty much anything ("Download Not Complete" anti-"external access" measures)
* * AMD Software: Adrenalin Edition
* * ♪ AMD Chipset Drivers (Almost certainly "InternetOpenUrl() failed.")
* * AMD Cleanup Utility ("InternetOpenUrl() failed.")

## Self-extracting 7Z-s disguised as .exe-s:
* Microsoft Endpoint Community Manager (Self-extracting 7Z)
* Microsoft Keyboard Layout Creator (Setup .exe-/.msi-s inside self-extracting 7Z)
* ZohoCRM (Self-extracting 7Z)
* Apple Mobile Device Support up-to-date versions (.msi inside self-extracting .7z)

## "No supported installer(s) found in zip archive.":
|   |   |
| - | - |
| • Apache Maven<br>• DirectoryLister<br>• dxwrapper (elishacloud)<br>• FineFTP Server<br>• GNOME "atk", "gail", "gnome-common", "gnome-vfs", "goocanvas",<br>"gtkhtml", "gtksourceview", "intltool", "libcroco", and "libglade"<br>• GoldSrcModelThumbnailProvider<br>• Google.re2<br>• Gradle Distributions<br>• KeeperSecurity keeper-sdk-dotnet / PowerCommander<br>• kemnnx64<br>• Kotlin Language Server<br>• LazyDuchess.MonoPatcher<br>• LazyDuchess.TS2-Extender<br>• libsdl-org.SDL<br>• Microsoft QDK Samples<br>• Microsoft React Native WinRT<br>• Microsoft UEFI Debug Tools<br>• Microsoft.FactoryOrchestrator Service<br>• Microsoft.vc-ue-extensions<br>• Microsoft.Windows-appsample-marble-maze<br>• Microsoft.Windows-appsample-photo-editor<br>• Microsoft winget-cli-restsource<br>• Mozilla CrashReporter Symbols<br>• Npcap SDK<br>• NVDA Controller Client<br>• OpenBIOS.OpenBIOS<br>• pascatl.ha-dhl<br>• PHP.PHP "Development package (SDK to develop PHP extensions)" | • PHP.PHP Debug Pack<br>• Pixel Streaming Infrastructure<br>• SignPath.CryptoProviders.Cryptoki<br>• simdjson singleheader<br>• Tiny UI Fix for The Sims 3<br>• Ultimate ASI Loader<br>• WebView2Browser<br>• windows-heic-thumbnails<br>• zlib<br>• Microsoft.OnnxRuntime<br>• Atola MultiDrive WinPE<br>• Enhanced-GPU-PV<br>• worproject "storage_v4", "aicwlan_arm64", and "rpi5-uefi"<br>• iTerm2<br>• libsdl-org.SDL<br>• Windows 10 Universal C Runtime<br>• WineD3D For Windows<br>• Mosby Rufus<br>• Samsung System Event Controller<br>• PSScriptAnalyzer<br>• PowerShellEditorServices<br>• PowerShell ConsoleGuiTools<br>• Webmin

## Hardware-/OS-dependent
* AdtServer.msi (Requires Windows Server)
* ASUS DriverHub (Requires an ASUS motherboard to complete installation)
* ASUS MB Manager (Requires an ASUS motherboard in order to be installed)
* ASUS System Control Interface 3 ("This version of ASUS System Control Interface driver of your machine cannot support some function, click "OK" for more information."⁽ˢⁱᶜ⁾)
* Dell SupportAssist (Error 9505: "This app is only available for Dell and Alienware PCs.")
* Lenovo Dolby Vision Provisioning Kit (Unable to confirm if the package works or not.)
* Microsoft System Center Data Protection Manager (Requires Windows Server)
* Microsoft System Center Operations Manager Gateway Server / MOMGateway.msi (Requires Windows Server)
* Microsoft System Center Operations Manager Reporting Server / OMReporting.msi (Requires Windows Server)
* Microsoft System Center Operations Manager Server / OMServer.msi (Requires Windows Server)
* Microsoft Visual C++ 20xx Redistributable Itanium (Pipelines don't support it even if marked as Neutral)
* Samsung Frame Manager ("This setup is only for windows 7 operating system"⁽ˢⁱᶜ⁾)
* Samsung Recovery Solution 5 ("There is no Samsung Recovery area on your hard drive")
* ♪ puhitaku.mtplvcap (Requires a Nikon DSLR device to run properly)
* ♪ Wine Gecko ("The file browser!blocklist.xml can't be installed because the file doesn't exist in the cabinet file winegecko.cab. (...)" The non-existence of MSIX support in Wine doesn't help either.)

## Ruled out from "Project Portable MSIX-s" due to internal EXE-s not launching:
* DavidSungaila.SUBSTitute
* Elgato.WaveLink (Fails to assign the "wavelink" protocol)
* Iterate.MountainDuck
* Microsoft.AppControlPolicyWizard
* Microsoft.WindowsApp
* PowerClouds.CertoNiuchacz
* Prog.ProgTV.3
* Schlaubi.Tonbrett ("Failed to launch JVM")
* SEA.OssAccess
* Sparxsoft.DatabasePilot

## False positive detections:
* ♪ Bioruebe.UniExtract2 (False positive malware detection by Sophos)
* ♪ Bol-van's builds of Zapret2 (Avira/Avast false positives; https://github.com/microsoft/winget-pkgs/pull/375864#issuecomment-4477591311)
* Dinger.RDHost (ESET false positive)
* ♪ łzbench (A likely false positive detection by ESET)

## Would likely work, hadn't Winget been dead (2020-26, rest in peace) and that Wingetcreate throws "Failed to parse the package from":
* ♪ BabelPad
* BabelMap
* GhostPCL
* GhostXPS
* Gammu standard (Set ShiningLight.OpenSSL.LTS.Light as a dependency)
* Ventris bquenin
* FreeDOS certain apps: FDISK, Format, Label, Move, xcopy, probably more
* Punycode jonasbn
* AbracaDABra
* MyNextBase Player

## Would likely work, hadn't Winget been dead (2020-26, rest in peace):
* Stream Master
* ['Vense OBS Plugin](https://github.com/DandelionSprout/winget-dand/tree/main/manifests/l/Lovense/OBSToolset)
* Microsoft.Windows.Console.ConPTY, as seen in the Microsoft Terminal repo (There's probably not all that big of a market for what is simply Command Prompt, though weirder things have happened)
* PowerShell [FxDependentWinDesktop](https://github.com/DandelionSprout/winget-dand/tree/main/manifests/m/Microsoft/PowerShell/FXDependentWinDesktop)/FxDependent (Set Microsoft.DotNet.Runtime.11(.x64) as a dependency. Pkgs have also locked off the PowerShell namespace because they couldn't handle that I know much better in every way than Team PowerShell.)
* [Anubis TecharoHQ](https://github.com/DandelionSprout/winget-dand/tree/main/manifests/t/Techaro/Anubis)
* Probably some stuff from `https://swcatalog•apple•com/content/catalogs/others/index-windows-1•sucatalog•gz`
* * [VoiceOver Kit / iPodVoiceOver](https://github.com/DandelionSprout/winget-dand/tree/main/manifests/a/Apple/iPodVoiceOver) (Set iTunes as a dependency; but even then throws `Validation-No-Executables`)
* [Ubisoft Sharpmake](https://github.com/DandelionSprout/winget-dand/tree/main/manifests/u/Ubisoft/Sharpmake)
* [Visual Studio Installer standalone](https://github.com/DandelionSprout/winget-dand/tree/main/manifests/m/Microsoft/VisualStudio/Installer) (Use the same InstallerUrl as Visual Studio Community, with the parameters `--installerOnly --quiet --norestart`)
* Microsoft Administrative Templates (.admx) for Windows Server 2025

## I cannot in good spirit add these due to my personal conscience, but I wouldn't stop others from adding them:
* Microsoft.Services.Store.Engagement (I'm in the adblocking community for a reason)
* Microsoft.Advertising.Xaml (Same reason)
* VLC Skin Editor (Requires Java)
* Apache Tomcat (Requires Java)
* Apache Lenya (Requires Java)
* PSO2 SymbolArt ThumbnailHandler (Weebery)
* ZipmodThumbnailHandler (Weebery)
* ExplorerLens (Vibecoding with various documentation falsehoods)
* AirDash (I have genuine deep phobia of the word Flutter and anything related to it)
* Namida (I have genuine deep phobia of the word Flutter and anything related to it)
* SoftOrbits Icon Maker (Raving imbeciles who only when trying to export an image shows a prompt about needing a licence)
* OneSky Forecast (Only handles USA and Canada)
* GNU Unifont (One of the top 5 ugliest fonts I've ever seen)
* Segoe UI Variable (The newest version is 2.03, but `https://learn.microsoft.com/en-us/windows/apps/design/downloads/` only offers 2.02)
* LibRetro Ludo (Ugly logo)
* Meld Spark Plugin for OBS (I'm too old for Aİ-functions-only stuff)
* AntiCheatExpert (Tencent/PRC app)
* PiMon (PRC app)
* "wch.cn (CH343SER_A64) Ports" (PRC app)
* Anything related to Forgejo and Codeberg (Turns out their leaders are **those** kinds of Linux fans). Also includes at least some of the apps hosted there, such as:
* * Nano Boy Advance
* AOC Agon G-Menu (PRC app according to its hosting domain tpv-techCOM)
* Wuthering Waves (PRC app)
