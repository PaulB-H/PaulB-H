```pre
No  : AI Art, Music, Voices, or Story

Yes : AI Code*
      *With structure, constraints, tests, documentation, and disclosure
```
<!--

Tools:

Jason Booth - MicroVerse & MicroSplat 
   -> My first introduction to non destructive terrain tools
   https://assetstore.unity.com/publishers/25047

Wave Harmonics - Crest (5)
   -> An beautiful and comprehensive water system for Unity
   https://assetstore.unity.com/publishers/41652

BOXOPHOBIC -> The Visual Engine
    -> Unified foliage shader + a ton of features like interaction and tint
    https://assetstore.unity.com/publishers/20529
    
Dicewrench - Foliage Renderer 2
    -> Efficient GPU mass foliage rendering w/streaming and instancing 
    https://assetstore.unity.com/publishers/9674

Art

NHance Studio
    -> Stylized Modular Characters | Stylized NPC's creatures and enemies
    https://www.nhance.studio/
    
--->
<!--
---

Dec 22 / 2026

Don't blame AI because companies *still* don't want to spend money on or take cybersecurity seriously ~

Don't blame AI because your capitalist overlords replaced you with it.\
Did you think capitalism exists to make sure everyone has a job? ~\

Don't blame AI because your local government refuses to regulate the construction of and protect you from the noise and other pollution from Data Centers ~

But please, keep yelling at the computers.
--->
---

Dec 14 / 2026

LLM Generated Lava Shader + Volcano Effects

<img width="1602" height="1036" alt="image" src="https://github.com/user-attachments/assets/b444c65b-4ec2-46af-9cb9-a87837f05e90" />

---

Dec 5 / 2026

Trees and Grass: [BK](https://www.bk-prod.fr/)

LLM Generated Foliage Shaders (Not BK Ports) & Seasonal System

https://github.com/user-attachments/assets/03b89e26-92c6-41b1-a69a-61efca6472a8

---

Dec 2 / 2026

LLM Generated water shader, with a special addition for breaking waves *but* part of the unified water shader, not an injected shape or height trick.

<img width="1580" height="877" alt="big_breaker" src="https://github.com/user-attachments/assets/b2437d92-5a34-4902-b0b0-ac193fde7820" />

---

Nov 29 / 2026

LLM Generated water shader + Whirlpool effect, including flow + forces to pull our kinematic character under the surface

https://github.com/user-attachments/assets/4b6cbe1c-87dc-45e3-9a2b-b49825d9f2f7

---

Oct 9

Busy first month already.

From latest to oldest:

<strong><ins>Neon Arena Emissive Lit Only - Unreal</ins></strong>

<img width="1920" height="1080" alt="arena_final_blockout" src="https://github.com/user-attachments/assets/1f1bd867-18ce-4a77-b779-9371e1dc2281" />


<strong><ins>Infinite driving - Unreal</ins></strong>

https://github.com/user-attachments/assets/f57e69b4-ee49-4fba-8704-b85dd679dfd9

<strong><ins>2d side scrolling mechanics - Unity</ins></strong>\
Inspired by Nifflas "Within a deep forest"\
Would like to spend some more time on this one...

https://github.com/user-attachments/assets/1bb2a1e8-dd36-4e47-a92f-a5dcacaf7f7c

---

Sep 3

Characters in ~ Looking much better with a Monospaced Japanese font too

LLM converted HLSL port of my handmade JavaScript DigitalRain effect

https://github.com/user-attachments/assets/4c842473-72b5-4bba-bc31-ee99bf65619a

---

Sep 2

First attempt at porting my JavaScript DititalRain effect to HLSL with Deepseek

https://github.com/user-attachments/assets/6ce64fa0-ac74-428d-a457-4198af616301

---

Aug 22

Made a track with Spline + Spline Extrude for the road + Spline Instantiate for side details.
Tweaked Radiant GI & some post processing effects.

<img width="1920" height="1080" alt="post_final_MIN" src="https://github.com/user-attachments/assets/fd81cafa-1098-4fca-8b90-bd369decc420" />

---

Aug 20

https://github.com/user-attachments/assets/ee61dfa1-91be-4b5c-8c89-73515544a758

---

Aug 14

Laya Designs, BK, Kronnect

<img width="1920" height="1080" alt="forest_village_final_Reduced_LODS_MIN" src="https://github.com/user-attachments/assets/e3f34272-91fd-47fb-8500-7b7b0ed3f1e6" />

https://github.com/user-attachments/assets/ba057596-6f0e-4da6-9fc0-90bc58fb7c09

---

Aug 12

Spent a few days exploring some Unreal assets, then exporting to FBX & importing and setting them up in Unity.

Here's a scene I made with some of them.

Structures from Laya Designs, Stylized Water 3 w/planar reflections and scaled up ocean quads for view distance, Boxphobic height fog, beautify (aces, sharpen, dither, bloom, dof), TAA, BK cloud shader with extended view matrix.

<img width="1920" height="1080" alt="final_MIN" src="https://github.com/user-attachments/assets/dd0b46bc-5110-4ecf-aab8-1115097443fa" />

---

Aug 4

Wired up player-block-hit reaction, fullscreen blood effect, and tweaked blood splash & decal

The first attack I fail to block cause you need to be facing 60 deg to successfully block (Can tweak this for diff weapons / shields etc)

Its working pretty well so far, there are a few things I would like to add such as multiple NPC's on the same faction detecting each other, and trying to flank the player / staying out of each others way during combat

Player + Enemy controllers & enemy behavior LLM generated

https://github.com/user-attachments/assets/73376601-267a-44c0-aaf6-c85fe050bbf3

<!--

---

jul 28

Blocking Test\
&nbsp;&nbsp;&nbsp;&nbsp; -> 100% chance to react to attack\
&nbsp;&nbsp;&nbsp;&nbsp; -> 100% preference to block\
&nbsp;&nbsp;&nbsp;&nbsp; -> Forced 3 second hold on chose to block

https://github.com/user-attachments/assets/f1470d5e-ce99-4a84-8fe5-e4fbbc9f5f6e

Binding some bracers to this first person rig so I can allow some customization

<img width="863" height="723" alt="image" src="https://github.com/user-attachments/assets/2066e06e-1e91-4377-afbb-50f5df427cf5" />

---

jul 25

bit more behavior for ai

It has a chance to notice a player attack, and has its own reaction speed range that it can use to react (block or dodge)

It listens to stamina draining events from the player, and can use that to identify a good time to attack

https://github.com/user-attachments/assets/ec19d5c4-967c-46e4-8836-0397b4defee1


---
jul 24

npc who circles

this is with 100% chance to dodge

https://github.com/user-attachments/assets/1ed8048f-f7ba-4412-aa54-370d9aeb26d2

---

jul 23

Found some hidden first person sword animations in the FPS - Gun FBX

Having a lot of fun with them ~

https://github.com/user-attachments/assets/9fe47dab-f284-4fa3-94ad-026ec24004b4

https://github.com/user-attachments/assets/41eb4399-0bfd-4ce9-bee1-f62e7e81295c


---

jul 21/2026\
whats new....

Custom EQS like system using unitys navmesh

Breakable Glass: free asset tweaked a bit

FPS Controller: free asset im using to learn first person a bit more\
&nbsp;&nbsp;&nbsp;&nbsp;-> This is only for gun...\
&nbsp;&nbsp;&nbsp;&nbsp;-> Need first person melee animations...
        
Creating custom breakable objects using the Fracture addon in Blender\
&nbsp;&nbsp;&nbsp;&nbsp;-> Need to figure out how to make them hollow before fracture\
&nbsp;&nbsp;&nbsp;&nbsp;-> Amazed the UV data stays intact too

https://github.com/user-attachments/assets/255e40cb-29a9-4cdb-b4c1-c3a95652e493

<img width="906" height="777" alt="blender_fracture_ingame" src="https://github.com/user-attachments/assets/39c6aace-4638-4f6f-ab35-fb5eb048e9db" />

<img width="690" height="619" alt="blender_fracture" src="https://github.com/user-attachments/assets/5802345e-ee4f-4036-ac81-dfffa103e0a7" />

https://github.com/user-attachments/assets/c6c84487-53a7-4666-a579-1ad81debc9ae

https://github.com/user-attachments/assets/8f28fadd-cca4-4a45-99ef-f27e7452e50c

https://github.com/user-attachments/assets/4eb95400-ac9f-4ccf-b851-9eed26ff546d

<img width="678" height="784" alt="no_seeed_glass" src="https://github.com/user-attachments/assets/150247a3-46cd-4cd5-9fd8-5760012ebda9" />

<img width="1433" height="815" alt="seed_glass" src="https://github.com/user-attachments/assets/565c360d-dc0a-461a-b57e-bbfdf1712458" />

https://github.com/user-attachments/assets/76d1d1a7-9418-41e9-b5af-50077f26670a

eqs like system using unitys navmesh\
<img width="695" height="665" alt="unity_eqs" src="https://github.com/user-attachments/assets/b3ae64e6-48f0-4d19-a6d2-9c8756fd1720" />

-->

<!--
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/229ddbba-b281-4883-b139-7e504c8f63e3" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/356f1e13-2192-4c15-8d4a-17de685bed8c" /> 

https://github.com/user-attachments/assets/fe2ddcba-8b8a-4cde-8340-34aa856183a3

https://github.com/user-attachments/assets/8b09d9e5-f082-40a6-a007-5e1258b276d0

-->
