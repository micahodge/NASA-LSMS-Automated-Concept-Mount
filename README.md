<h1>NASA LSMS Automated Concept Mount</h1>

<h2>Description</h2>
Project consists of a simple PowerShell script that walks the user through "zeroing out" (wiping) any drives that are connected to the system. The utility allows you to select the target disk and choose the number of passes that are performed. The PowerShell script will configure a diskpart script file based on the user's selections and then launch Diskpart to perform the disk sanitization.

For my internship project during the Fall 2025 semester at NASA Langley Research Center in Hampton, Virginia, I designed and prototyped an automated mount for the Lightweight Surface Manipulation System (LSMS). The NASA LSMS is a lightweight robotic crane that is planned to be used on the surface of the Moon and Mars to help build habitats and structures for astronauts on those surfaces. This purpose of this mount design was to create a structurally stable mount that could detach and reattach itself to mounts on different vehicles. The original/main location for the LSMS is intended to be a rigid lunar deck. With this mount, the LSMS could detach from the lunar deck, maneuver itself to a receptacle on a rover, re-attach itself, and go perform tasks while being mounted on the rover. The steps for the transition are as follows: <br /> <br />
(For my internship, steps 1 and 5 were assumed and not a part of my project plan).
1. Attach the LSMS end effector to an end mount (For the internship, this step was assumed and not a part of my project plan).
2. Detach the mount of the LSMS.
3. Manuever the LSMS mount (by using motor encoders onboard the LSMS) to standby over the new mount.
4. Re-attach the LSMS mount into the rover's receptacle, establishing mechanical, electrical, and data connections.
5. Detach the LSMS end effector from its end mount.
<br />

The mechanical connection includes four threaded rods attached to the bottom of the mount that would screw into the bottom of the receptacle. These threaded rods would align on a cone design system, similar to the cone mechanism that was used on the Docking System on the NASA Perseverance Rover. The electrical and data connections would be established through pogo pins surrounding the edge of the mount and receptacle. 
<h2>Tools/Software Used</h2>

- <b>Creo Parametric</b> 
- <b>Creo Simulate</b>
- <b>PrusaSlicer</b>
- <b>Prusa MK4S 3D-Printer</b>
- <b></b>

<h2>Environments Used </h2>

- <b>Windows 10</b> (21H2)

<h2>Program walk-through:</h2>

<p align="center">
Launch the utility: <br/>
<img src="https://i.imgur.com/62TgaWL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Select the disk:  <br/>
<img src="https://i.imgur.com/tcTyMUE.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Enter the number of passes: <br/>
<img src="https://i.imgur.com/nCIbXbg.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Confirm your selection:  <br/>
<img src="https://i.imgur.com/cdFHBiU.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Wait for process to complete (may take some time):  <br/>
<img src="https://i.imgur.com/JL945Ga.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sanitization complete:  <br/>
<img src="https://i.imgur.com/K71yaM2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Observe the wiped disk:  <br/>
<img src="https://i.imgur.com/AeZkvFQ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
