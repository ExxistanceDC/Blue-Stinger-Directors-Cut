 <div align="center">
  <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/35a42079-f15d-4c15-b961-a684e366d46d">
   <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e0cf036e-a6b0-4730-a283-48676759e79a">  
   <img src="https://github.com/user-attachments/assets/e0cf036e-a6b0-4730-a283-48676759e79a" />
  </picture>
</div>

# Blue Stinger Director's Cut (Exxistance Take)

A hack that ports the English translation of Blue Stinger over to the Japanese version, letting players experience the original vision for the game. Plus, a little something extra to make this the ultimate version of Blue Stinger. 

## Table of Contents
1. [Overview](#Overview)
1. [Screenshots](#Screenshots)
1. [About the Game](#About-the-Game)
1. [Patching Instructions](#Patching-Instructions)
1. [Helpful Game Tips](#Helpful-Game-Tips)
1. [Credits & Special Thanks](#Credits)
1. [Release Changelog](#Release-Changelog)



## **Overview**

Blue Stinger went through a substantial camera rework prior to its overseas release, purportedly because the overseas publisher, Activision, thought that the fixed camera angles of the Japanese original (ala Resident Evil) were not exciting enough for a then next-gen game. As a result, the overseas release had an auto-centering third-person camera, which perhaps ironically, now feels more outdated than the original fixed camera angles.

YouTuber **HyperBitHero** detailed this better than I possibly could in their video <a href="https://youtu.be/uO-1ChKtBkc">The Lost Cinematography of Blue Stinger</a>. It was the inspiration for me attempting this patch, so I highly encourage you to give it a view.

The most realistic path forward for this patch was porting the English translation to the JP version as the code changes are much less invasive than porting the JP camera system to the overseas version. (Not to mention that being way beyond my skill level.)

In keeping with my vision of making a game feel 100% localized, I've made the following changes: 

- Menu tooltips now match the English version
- Item descriptions ported from the English version 
- Hardcoded JP subs suppressed during in-engine cutscenes
- New "Director's Cut" title screen texture
- Minor texture editing to make Japanese textures match USA translation (for example, "Labo Town" texture becomes "Lab Town")
- Cutscenes now match their English variants with no hardcoded JP subs
- Opening movie recut to feature "SEGA Presents" logo, new Director's Cut logo, as well as the ending recut to remove Activision logo (aka de-Activisioning)
- Minor improvements to the English USA translation, like removing minor legal "CYA" edits. (For example, the in-game hotel name was changed from "Hillton" to "Maple" in the USA version, presumably to avoid any association with Hilton Hotels. The JP original is now restored.)
- Minor improvements to analog control so that controlling Eliot feels smoother at full diagonal tilt

**But wait, that's not all!** New enhancements aim to make this the ultimate Blue Stinger experience:
- **Why choose?** Pick from the original fixed camera angles of the Japanese version or swap to the third person USA camera version on the fly!
- **New FREE camera!** For the first time ever, true dual analog camera movement in Blue Stinger (if using a Dreamcast emulator or device that supports a second Dreamcast analog stick)
- **Just want to experience the story?** Infinite Health and Infinite Ammo options (aka "Dad Mode")

If you feel like you're having deju vu, don't fret. It seems that <a href="https://github.com/espouaisso/Blue-Stinger-Directors-Cut-Patcher">great minds think alike</a>. Worth checking out espouaisso's patch if you're interested in a French language take.

## **Screenshots**

<!-- Row 1 -->
<p>
  <img width="900" src="https://github.com/user-attachments/assets/0030d639-88bd-4453-9ade-ee64ccbf998e" />
</p>

<!-- Row 2 -->
<p>
  <img width="900" src="https://github.com/user-attachments/assets/05462518-ec36-44a9-a53d-9091c17c71e6" /> 
</p>

<!-- Row 3 -->
<p>
  <img width="900" src="https://github.com/user-attachments/assets/4a487d2a-df4e-414c-ac77-2bde0bf32e19" />
</p>

<!-- Row 4 -->
<p>
 <img width="900" src="https://github.com/user-attachments/assets/bd6829f7-5430-44c6-b5af-f9d2521c31d0" />
</p>

<!-- Row 5 -->
<p>
  <img width="900" src="https://github.com/user-attachments/assets/307526e0-a4e0-403a-b4bd-126a64700457" /> 
</p>

## **About the Game**

<div align="center">
<table>
  <tr>
    <td><strong>Original Title</strong></td>
    <td>Blue Stinger</td>
  </tr>
  <tr>
    <td><strong>Localized Title</strong></td>
    <td>Blue Stinger</td>
  </tr>
  <tr>
    <td><strong>Developer</strong></td>
    <td>Climax Graphics</td>
  </tr>
  <tr>
    <td><strong>Publisher</strong></td>
    <td>SEGA</td>
  </tr>
    <tr>
    <td><strong>Original Release Date</strong></td>
    <td>1999-03-25 (JP), 1999-08-31 (USA) </td>
  </tr>
 </table>
</div>


## **Patching Instructions**

<img align="right" width="275" src="https://github.com/user-attachments/assets/8b9ebec7-4b92-45fb-bf2f-01034a56dacc">

1. Download <a href="https://github.com/DerekPascarella/UniversalDreamcastPatcher">Universal Dreamcast Patcher</a> (if you don't already have it) 
1. Select the **'Apply Patch'** tab
1. Click **'Source disc image'** to open the source disc image.
1. Click **'DCP patch file'** to locate and open the <kbd>Blue_Stinger_Directors_Cut_Exxistance_v1.0.dcp</kbd> DCP patch file.
1. Click **'Patched disc image output folder'** to select where you want to save the patched GDI
1. Click **'Apply Patch'** to generate the patched GDI, which will be saved in the folder from which the application is launched.
1. Once patching it complete, you can close the application. (Or just sit and admire how beautiful the v2.0 version looks.)

**--> Important! <--**
- Tested with release <kbd>Blue Stinger v1.006 (1999)(Sega)(JP)[!]</kbd>
- Tested on emulators Flycast and Redream, and real hardware via GDEMU

## **Credits**

**Hacking**
- Exxistance

**Textures/Video Editing**
- Exxistance (video editing... 😩)

**QA**
- rasputin3000
- Exxistance

**Special Thanks**
-  <a href="https://www.youtube.com/@HyperBitHero">HyperBitHero</a> (whose video <a href="https://youtu.be/uO-1ChKtBkc">The Lost Cinematography of Blue Stinger</a> inspired me to do this patch)

## **Reporting Issues**

If you find an issue, please [submit a new issue here](https://github.com/ExxistanceDC/Blue-Stinger-Directors-Cut/issues/new). 

## **Release Changelog**

- **Version 1.0.2 (12/23/2026)**
  - Fixed an issue with the opening cutscene playing at a lower framerate than the original.
 
- **Version 1.0.1 (11/21/2026)**
  - Fixed an issue with USA camera mode where your character would not lock in place when using the L trigger to enter first-person mode.
  - Applied same functionality to dual analog mode (aka "FREE" camera).

- **Version 1.0 (11/13/2026)**
  - Initial release


