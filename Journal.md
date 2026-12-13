# Journal

## **Fixing the top of the case** 0.5h

When I was looking at the case again I realized that the top of the case would be impossible to assemble as the usb-c, mic jack, and rotary encoder would not fit. To fix this I altered the design to include a removable that I will be able to either leave snug fit or glue/tape in place. (The different colors indicate the different peices that will be printable by themselfs)

***Original Before today***<br>
![alt text](/Journal_Pictures/image-9.png)

***After Fixing***<br>
![alt text](/Journal_Pictures/image-10.png)

Aug 24, 2026, 8:55 PM

# Journals From Machondo Hack Club (Was not able to Ship in that YSWS)
## **Starting on case and uploading project to GitHub with git history** 1.5h
Today I started working on a case in onshape and adding the git file that I already had from using git gui throughout the project. One may think that the Github would be the easy thing to do, "just upload the file", But idk why it took me so long, but it did. I spent prob 30 minutes uploading the Git, project, and Onshape files to Github. The other hour was spent re-learning how to use the "create part in context" tool in Onshape to create the case for the PCB.

![alt text](/Journal_Pictures/image-8.png)

Aug 22, 2026, 8:51 PM

## **Ordering and dealing with shipping** 4h
Today I spent an enormous amount of time trying to figure out how I was going to place the order for this project while minimizing shipping cost. I found out early in the day that I can combine my JLCPCB (pcb) order and my LCSC (components) order and got excited as it would save around $50 dollars. Little did I know that this realization would cost me the next 2 and a half hours of grueling agony. I placed the PCB order on JLCPCB, which was no trouble, and then I placed all the correct parts into my cart with LCSC and started the checkout process, making sure to follow the documentation given by LCSC. I eventually entered all the shipping information and read all the terms I was agreeing too and continued through the checkout process when I reached the option to pay. Keep in mind I had not yet reached the option to combine my JLCPCB order with my LCSC order. So, I did this again, restarting the process to see if maybe I messed something up the first time ... NO I did all the things correct the first time and the second, yet the option was still not showing up. I then tried contacting support through the live chat and after waiting for a long time they still had a full queue. I have now messaged the support through email and through the JLCPCB website and email, awaiting a response.

Edit: The next day I worked a bit more and I talked with some people from customer support, and I got the 2 orders together after an hour or so. Orig time 3 + this hour is the 4 hours logged.

PS: sorry for the long essay reported I hope you get a laugh out of my frustration in return for the long read.

![alt text](/Journal_Pictures/image-7.png)

Aug 19, 2026, 8:17 PM

## **Adding clearly readable silkscreen and the capacitor incident** 3h
Today I worked for about 45 minutes fixing the silk screen so when assembling the board I will be able to see what goes where and eventually I finished. I started moving to purchase the parts and I found that the capacitors I planed on using where discontinued. This forced me to adapt my design to use much larger polarized capacitor footprints causing me to need to reorganize and route the board. I finished this after 2 and a half ish hours and I think tomorrow I can order the pcb and parts.

![alt text](/Journal_Pictures/image-5.png)
![alt text](/Journal_Pictures/image-6.png)

Aug 18, 2026, 10:43 PM

## **PCB DESIGN TIME!!!!** 3h
Today I spent a long time on the pcb design for this project going from practically nothing to almost done with the layout. Some issues I came across were the orientation of some parts as one side needed space for things like capacitors and the other side was filled with GPIO inputs. I decided to move the whole part over so then I can have space on both sides. Other than that, the only other issue was there was lots of congestion in some areas, but that is bound to happen when trying to fit many parts in a small area.

![alt text](/Journal_Pictures/image-3.png)
![alt text](/Journal_Pictures/image-4.png)

Aug 17, 2026, 9:23 PM

## **Research, more research,adding through holes for module,and some more chips** 2.5h
I researched a variety of screens and I ended up landing on the "2.0" 320x240 Color IPS TFT Display with microSD Card Breakout" from adafruit. I plan on purchasing the screen, a module that will have a ribbon connector on it - so I don't need to risk soldering it to the board-, 2 differing lengths of 18 pin ribbon cable, and a 3*AAA holder from adafruit. I also had some troubles finding 3D models for the parts as almost half of the newly added part did not have 3d models on their JLCPCB page. I ended up finding a program that downloads them from somewhere, i'm assuming that it parces it from the JLCPCB assembly library, that I could then apply to the footprints in KiCad (marked the new 3D models in the second picture).

The program is called easyeda2kicad https://github.com/enduity/easyeda2kicad

![alt text](/Journal_Pictures/image-1.png)
![alt text](/Journal_Pictures/image-2.png)

Aug 16, 2026, 9:49 PM

## **Researching adding parts to take digital signals to audio and powering** 4h
From my flight computer project, I had used a rp2040 chip as the brain of the project. I, temporarily, permanently borrowed this design and altered it so then the circuit can be powered with batteries. I added an DAC to convert the digital signal from the rp2040 to a analog signal for the headphones, an amp to boost the current for the headphones, micro sd card holder/adapter, a rotary encoder with a button to control which song is playing, an LED to tell me when the board is on, and a bunch of test point for troubleshooting.

![alt text](/Journal_Pictures/image.png)

Aug 16, 2026, 11:56 AM