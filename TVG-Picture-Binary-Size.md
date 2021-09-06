* Tested on ThorVG v0.5

![tvg_picture](https://user-images.githubusercontent.com/3711518/130417521-fcfca6b8-c117-45d6-94e9-fa1db14480cd.jpg)


Samples | SVG | TVG | TVG Compressed | Better?
-- | -- | -- | -- | --
favorite_on | 1,034 | 510 | 461 | o
gallardo | 340,873 | 68,910 | 58,017 | o
gradient_stroke | 420 | 300 | 200 | o
lineargrad1 | 514 | 207 | 128 | o
radialgrad1 | 501 | 203 | 131 | o
ranze-penguin | 8,950 | 1,737 | 1,341 | o
rg1024_eggs | 37,319 | 6,575 | 6,234 | o
tiger | 86,486 | 54,568 | 50,622 | o
bojo | 807 | 1,296 | 673 | o
dst | 794 | 1,136 | 655 | o
ietf | 643 | 919 | 469 | o
image-embeded | 1,705 | 2,282 | 1,231 | o
intertwingly | 958 | 1,094 | 579 | o
logo | 1,182 | 944 | 599 | o
opensearch | 1,023 | 896 | 555 | o
penrose-tiling | 1,592 | 1,561 | 658 | o
samsung-7 | 3,387 | 3,015 | 2,498 | o
samsung-galaxy-s | 7,211 | 6,358 | 5,747 | o
yadis | 633 | 801 |  406 | o
alphachannel | 262 | 533 | 284 | x
bzrfeed | 1,034 | 1,920 | 1,099 | x
cartman | 1,148 | 2,153 | 1,298 | x
duke | 1,495 | 1,850 | 1,859 | x
heliocentric | 732 | 1,467 | 1,068 | x
open-clipart | 1,004 | 1,766 | 1,356 | x
yinyang | 282 | 750 | 474 | x
Total | 501,989 | 163,751 | 138,642 | o

Average Compression Ratio: (Size Reduction)
* SVG -> TVG: -67%
* SVG-> TVG Compressed: -72%
* TVG -> TVG Compressed: -15%

----------

#file | SVG reduced* | TVG compressed | profit** [%]
-- | -- | -- | -- 
alphachannel.svg | 238 | 284 | 19.33
bojo.svg | 702 | 673 | -4.13
bzrfeed.svg | 1003 | 1099 | 9.57
cartman.svg | 960 | 1298 | 35.21
dst.svg | 708 | 655 | -7.49
duke.svg | 1495 | 1859 | 24.35
favorite_on.svg | 534 | 465 | -12.92
gallardo.svg | 127758 | 58056 | -54.56
gradient_stroke.svg | 369 | 210 | -43.09
heliocentric.svg | 656 | 1068 | 62.80
ietf.svg | 585 | 469 | -19.83
image-embeded.svg | 1653 | 1236 | -25.23
intertwingly.svg | 864 | 579 | -32.99
lineargrad1.svg | 321 | 131 | -59.19
logo.svg | 816 | 599 | -26.59
open-clipart.svg | 900 | 1356 | 50.67
opensearch.svg | 792 | 553 | -30.18
penrose-tiling.svg | 1096 | 658 | -39.96
radialgrad1.svg | 314 | 135 | -57.01
ranze-penguin.svg | 1786 | 1341 | -24.92
rg1024_eggs.svg | 12854 | 6239 | -51.46
samsung-7.svg | 3374 | 2498 | -25.96
samsung-galaxy-s.svg | 7153 | 5747 | -19.66
tiger.svg | 72964 | 50622 | -30.62
yadis.svg | 550 | 406 | -26.18
yinyang.svg | 268 | 474 | 76.87

*SVG file size reduced using https://www.svgminify.com/ or https://compress-or-die.com/ (min size selected)

**profit value < 0 indicates space saving

profit:
- average: -13% (using the TVG file format saves on average 13% of space)
- min: 77%
- max: -59%
- median: -25%

