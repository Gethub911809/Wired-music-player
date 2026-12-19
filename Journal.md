---
title: "Wired music player"
github: "https://github.com/Gethub911809/Wired-music-player"
description: "A mini ipod esque device that will use a wired headphone jack to play music. This will let me still listen to music, stored on a sd card, in the school hallways because there will be no access to wifi. 🕺🕺"
created_at: "2026-12-13"
total_time: "20h 30m"
---
###### The "created_at" date is when i created the project in [fabricate](https://fabricate.hackclub.com/projects/2354), I originaly created this project in [Machondo](https://macondo.hackclub.com/projects/16921) on 2026-8-15 

# August 16, 2026: Researching parts so digital signals->audio +Battery things

From my flight computer project, I had used a rp2040 chip as the brain of the project. I, temporarily, permanently borrowed this design and altered it so then the circuit can be powered with batteries. I added an DAC to convert the digital signal from the rp2040 to a analog signal for the headphones, an amp to boost the current for the headphones, micro sd card holder/adapter, a rotary encoder with a button to control which song is playing, an LED to tell me when the board is on, and a bunch of test point for troubleshooting.

![Image](https://fabricate.hackclub-assets.com/fb85aa614544895addcbfe2b9435dc611c40a942ea5c5d57631f5ce9f811a576/image-png/image-0.png)
[Image File](/Journal_Pictures/image-0.png)

Aug 16, 2026, 11:56 AM

**Total time spent: 4h**

# August 16, 2026: Lots of research, adding through holes for module,+chips

I researched a variety of screens and I ended up landing on the "2.0" 320x240 Color IPS TFT Display with microSD Card Breakout" from adafruit. I plan on purchasing the screen, a module that will have a ribbon connector on it - so I don't need to risk soldering it to the board-, 2 differing lengths of 18 pin ribbon cable, and a 3*AAA holder from adafruit. I also had some troubles finding 3D models for the parts as almost half of the newly added part did not have 3d models on their JLCPCB page. I ended up finding a program that downloads them from somewhere, i'm assuming that it parces it from the JLCPCB assembly library, that I could then apply to the footprints in KiCad (marked the new 3D models in the second picture).

The program is called easyeda2kicad https://github.com/enduity/easyeda2kicad

![Image](https://fabricate.hackclub-assets.com/dd58716622d2b084ad38efcfc49b761451494b193960fc6b5d28f7775b00215b/image-png/image-1.png)
[Image File](/Journal_Pictures/image-1.png)

![Image](https://fabricate.hackclub-assets.com/d4288685d8955f161956b39404e458967d387cdf54a49c91c01ce932ca9c283a/image-png/image-2.png)
[Image File](/Journal_Pictures/image-2.png)

Aug 16, 2026, 9:49 PM

**Total time spent: 2h 30m**

# August 17, 2026: PCB DESIGN TIME!!!!

Today I spent a long time on the pcb design for this project going from practically nothing to almost done with the layout. Some issues I came across were the orientation of some parts as one side needed space for things like capacitors and the other side was filled with GPIO inputs. I decided to move the whole part over so then I can have space on both sides. Other than that, the only other issue was there was lots of congestion in some areas, but that is bound to happen when trying to fit many parts in a small area.

![Image](https://fabricate.hackclub-assets.com/f2b8c31d87cc377479f935dfe68b94f88be4b8f8dbf1ceefb14d819bc8cccfd4/image-png/image-3.png)
[Image File](/Journal_Pictures/image-3.png)

![Image](https://fabricate.hackclub-assets.com/7cc1a15a559681dd8d829ec981e03f39920ab0685728042e9e9ceef23f0179f9/image-png/image-4.png)
[Image File](/Journal_Pictures/image-4.png)

Aug 17, 2026, 9:23 PM

**Total time spent: 3h**

# August 18, 2026: Adding clear, readable silkscreen and the capacitor incident

Today I worked for about 45 minutes fixing the silk screen so when assembling the board I will be able to see what goes where and eventually I finished. I started moving to purchase the parts and I found that the capacitors I planed on using where discontinued. This forced me to adapt my design to use much larger polarized capacitor footprints causing me to need to reorganize and route the board. I finished this after 2 and a half ish hours and I think tomorrow I can order the pcb and parts.

![Image](https://fabricate.hackclub-assets.com/f989110fc2529c38cc5b37f24a912469a4a53eadfaa88fc0f25133f5f0f689da/image-png/image-5.png)
[Image File](/Journal_Pictures/image-5.png)

![Image](https://fabricate.hackclub-assets.com/8464f3aab3867132dd8d766497f5184f23ae7a3ac5e1b42b86d606a8213e57cb/image-png/image-6.png)
[Image File](/Journal_Pictures/image-6.png)

Aug 18, 2026, 10:43 PM

**Total time spent: 3h**

# August 19, 2026: Ordering and dealing with shipping

Today I spent an enormous amount of time trying to figure out how I was going to place the order for this project while minimizing shipping cost. I found out early in the day that I can combine my JLCPCB (pcb) order and my LCSC (components) order and got excited as it would save around $50 dollars. Little did I know that this realization would cost me the next 2 and a half hours of grueling agony. I placed the PCB order on JLCPCB, which was no trouble, and then I placed all the correct parts into my cart with LCSC and started the checkout process, making sure to follow the documentation given by LCSC. I eventually entered all the shipping information and read all the terms I was agreeing too and continued through the checkout process when I reached the option to pay. Keep in mind I had not yet reached the option to combine my JLCPCB order with my LCSC order. So, I did this again, restarting the process to see if maybe I messed something up the first time ... NO I did all the things correct the first time and the second, yet the option was still not showing up. I then tried contacting support through the live chat and after waiting for a long time they still had a full queue. I have now messaged the support through email and through the JLCPCB website and email, awaiting a response.

Edit: The next day I worked a bit more and I talked with some people from customer support, and I got the 2 orders together after an hour or so. Orig time 3 + this hour is the 4 hours logged.

PS: sorry for the long essay reported I hope you get a laugh out of my frustration in return for the long read.

![Image](https://fabricate.hackclub-assets.com/b29e388e093d20fcfdd0dd5c983bd5c7379390bb5d69a9fb3ce62a80047b1329/image-png/image-7.png)
[Image File](/Journal_Pictures/image-7.png)

Aug 19, 2026, 8:17 PM

**Total time spent: 4h**

# August 22, 2026: Starting on case and uploading project to GitHub

Today I started working on a case in onshape and adding the git file that I already had from using git gui throughout the project. One may think that the Github would be the easy thing to do, "just upload the file", But idk why it took me so long, but it did. I spent prob 30 minutes uploading the Git, project, and Onshape files to Github. The other hour was spent re-learning how to use the "create part in context" tool in Onshape to create the case for the PCB.

![Image](https://fabricate.hackclub-assets.com/ba9e56bf5729dbd407fe8c544ca078961c51948a4bec9c1be7d2bc9cc639ff1e/image-png/image-8.png)
[Image File](/Journal_Pictures/image-8.png)

Aug 22, 2026, 8:51 PM

**Total time spent: 1h 30m**

# All that is above this is from Machondo.

## August 24, 2026: Fixing the top of the case

When I was looking at the case again I realized that the top of the case would be impossible to assemble as the usb-c, mic jack, and rotary encoder would not fit. To fix this I altered the design to include a removable that I will be able to either leave snug fit or glue/tape in place. (The different colors indicate the different peices that will be printable by themselfs)

***Original Before today***<br>
![Image](/Journal_Pictures/image-9.png)

***After Fixing***<br>
![Image](/Journal_Pictures/image-10.png)

Aug 24, 2026, 8:55 PM

**Total time spent: 0h 30m**

# December 18, 2026: Added top plate and battery stuff

I started working today with creating a place for the battery to connect with the PCB. I did this though aligning the 3d model of the connector on the PCB to a point where I could bend the contacts in a way to have the connector at a 90-degree angle. I then created a slot for the connector in the case so the wires could actually reach it.

I then started working on the cover for the front of the shell so then I can attach the screen to the body while also being able to access the inside when needed. I spent some time looking for the correct screws for the project, but I found that I only have M2 and M3 screws and the module requires M2.5 screws so imma have to get those.

I then created the holder for the battery so then there is a place for it to rest.

![Image](https://fabricate.hackclub-assets.com/aa78f3e7165912eb55b5ba517f722908e136ab4e4993eff8c28fa74df945bb35/image-png/Screenshot%202026-12-18%20190119.png)
[Image File](/Journal_Pictures/image-11.png)

![Image](https://fabricate.hackclub-assets.com/b49686f1aaab086f6ee4d11a57f5c2bd06396cff533dc328229925d0c845f58e/image-png/Screenshot%202026-12-18%20190140.png)
[Image File](/Journal_Pictures/image-12.png)

**Total time spent: 2h 30m**
