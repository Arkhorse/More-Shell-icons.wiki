1. First, you need to use wottools multy. This is to allow reading of the xml's.
2. Then you need to add all the icons that will be used from Icons Source, into the top part of the xml
3. Then you need to replace all the default names. `apbc` is the default ap icon here.
4. Then you need to do some research. The easiest way is to have the game open, and have a single tier in the comparison. This way you can see which tank use what shell (Hover over the shell icon, and it will tell you the name of the shell). Hovering over the gun will tell you that guns name. Please note that there are alot of guns in the game, and most of them are just clones of other guns. The best way to tell that is to check the shell name. If its using another guns shells, then skip that gun.
5. Once you have **all** shells done, DELETE the WG original icons. These are:

`<ap>ARMOR_PIERCING.png 0 0</ap>`
`<ap_he>ARMOR_PIERCING_HE.png 0 0</ap_he>`
`<ap_cr>ARMOR_PIERCING_CR.png 0 0</ap_cr>`
`<he>HIGH_EXPLOSIVE.png 0 0</he>`
`<he_premium>HIGH_EXPLOSIVE_PREMIUM.png 0 0</he_premium>`
`<hc>HOLLOW_CHARGE.png 0 0</hc>`

We dont want to ever load these. 