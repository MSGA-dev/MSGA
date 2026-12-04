# MSGA (My Starcraft Graphics & Audio engine)
<div align="right">
  <b>English</b> | <a href="./README.md">한국어</a>
</div> <br>

> *Make Starcraft Great Again — Add some MSG to your UMS.* <br>

| ![1](demo_gif/1.gif) | ![2](demo_gif/2.gif) | ![3](demo_gif/3.gif) |
| :---: | :---: | :---: |
| ![1](demo_gif/4.gif) | ![2](demo_gif/5.gif) | ![3](demo_gif/6.gif) |

<br>MSGA is a dedicated engine that breaks past the graphics, audio, and UI limitations of classic StarCraft, enabling Use Map Settings (UMS) creators to build and play completely new games inside StarCraft.<br>

To use this program, you must own StarCraft: Remastered, run it in 64-bit mode, and have the HD graphics option enabled.<br><br>


**1\. File Structure** <br><br>

MSGA.exe : The MSGA CLI runner. <br>
MSGA.dll : The engine module injected into StarCraft: Remastered.<br>
MSGA_worker.exe : A standalone worker that executes MSGA scripts in a sandboxed environment. (Because it uses AppContainer + Job Object isolation, it is copied to a temporary folder before execution.)<br><br>


**2\. Usage** <br><br>

Go to the Releases page, download the latest version, extract the archive, and double-click MSGA.exe to run it.<br>
If you have multiple StarCraft instances running and need to target a specific PID, use the --pid (PID) command.<br>
To check your MSGA version, use the --version command.<br>
You can also integrate MSGA into your own custom launcher. Launch it with the CREATE_NO_WINDOW flag and implement text input/output separately via WriteConsoleInput + stdout.<br>

The following commands are available while MSGA is running:<br><br>

status : Print the current status<br>

sync : Sync MSGA save data with the cloud<br>

log : Print recorded logs<br>

quit : Exit<br>

record arm, record stop, record status : Commands used by map creators to debug MSGA maps<br><br>


**3\. How Does MSGA Work?** <br><br>

MSGA features are only activated on maps packaged with MSGA_Studio, while game logic still runs on EUD triggers.<br>
Because MSGA only affects client-side presentation such as graphics and audio, it does not cause data desyncs between MSGA users and non-MSGA users.<br>
If a map creator designs their map with compatibility in mind, MSGA users and non-MSGA users can play together in the same lobby.<br><br>

<img src="demo_gif/7.gif" width="400" alt="1"> <br>
<sub>Compatible map : A standard StarCraft map enhanced with MSGA graphics and sound effects.</sub><br><br>
<img src="demo_gif/3.gif" width="400" alt="1"> <br>
<sub>MSGA-only map : A map that uses no StarCraft units and runs purely on MSGA and EUD logic.</sub><br><br>


**4\. Warnings & Disclaimer** <br><br>

This program operates by patching StarCraft: Remastered's code.<br>
It may be flagged by Blizzard's detection systems, which can result in an account ban.<br>
You assume full responsibility for any issues arising from using MSGA. If you do not agree, do not use this program.<br><br>


**5\. Is It Safe?** <br><br>

MSGA does not communicate directly with any external servers, other than calling StarCraft's internal functions to sync save files with Blizzard's cloud servers.<br>
Aside from copying and running MSGA_worker.exe in a temporary folder for sandbox isolation (as explained in Section 1), it does not secretly create or execute any other programs.<br>
This is very easy to verify (using a packet sniffer, process monitoring tools, etc.), so if you have any doubts, feel free to check it yourself.<br><br>

Due to how it works (memory injection and a packer applied to protect map assets), antivirus software is very likely to flag it as a false positive.<br>
Verify file integrity using the SHA-256 hash on the Releases page and add an exclusion if you wish to use it. **If you still feel uneasy, do not use it.**
