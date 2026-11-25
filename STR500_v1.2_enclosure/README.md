# STR-500 enclosure design 

This folder has the files I use for drilling and etching the enclosure for the STR-500. 

The enclosure I use is a Hammond 1590V. It is available as bare metal (1590V), pre-painted black (1590VBK) or grey (1590VGY).

The Gametrak string mechanism I'm using is a particular size and shape, which means the enclosure needs to be a certain height and width. I wanted something that I could buy off the shelf (rather than 3D print or build from scratch), and I really like metal enclosures. The Hammond 1590V fulfills all of these requirements - just! It's a very tight fit in there and the holes need to be drilled just right. The only issue is that it's a relatively unusual model, so I can't use the standard drill/paint services that most effects and instrument companies use. 

Instead, the process is: 
• buy the black pre-painted enclosures
• laser etch the design onto the lid
• give it a good wipe with rubbing alcohol
• use a punch on the hole points laid out by the laser on the lid
• drill the holes into the lid
• use a little jig I laser cut to drill all the holes in the sides of the enclosure (for Gametrak mounting and the sockets)

I find the black enclosures make for better laser etching than the grey. 

Another option is to get the bare metal enclosures and powder coat them to a color of your choosing. When I have taken that approach, the process is: 
• get them powder coated blue at an industrial painting place
• put the lids into a laser cutter and etch the powder coating away in the design I want
• fill the etching with a wax crayon, wipe the excess with rubbing alcohol
• light spraypaint for texture

The painting and etching is, of course, totally optional. You can definitely make your own design or just leave it bare metal and unlabeled. 

If you want to follow my own process, the files are all here for you to laser cut your own drill guide. You may find some other useful method for drilling the holes. 

Drilling the holes accurately is challenging! I would recommend first drilling small holes (2-3mm) and then using a stepped bit to get them up to size. The large hole for the Gametrak string is particularly hard to get just right. I usually end up needing to adjust the exact horizontal placement of the Gametrak string using washers on the M5 bolts holding it in place.

Software-wise, the vectors files for the hole locations are made in Affinity, and the laser cutting files are for Lightburn. 

## Hole sizes
Here are the hole sizes I drill in the enclosure:

### sides
• Audio and footswitch sockets on the back: 10mm
• Power socket on the back: 8mm
• Side holes for Gametrak mounting: 5mm
### lid
• power, filter, pitch switches, LED hole, and calibration buttons: 5mm
• PCB mounting holes: 3mm
• play/record buttons: 10mm