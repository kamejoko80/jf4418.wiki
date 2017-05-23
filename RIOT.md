# BUILD RIOT FOR JF4418

This guideline shows how to build RIOT and run RIOT on the JF4418 development kit.

## 1> Windows 7 environment setting:

  [Please follow this link](https://github.com/RIOT-OS/RIOT/wiki/Build-RIOT-on-Windows-OS)

## 2> Get RIOT source code:

```
$ git clone https://github.com/kamejoko80/RIOT.git
$ cd RIOT
$ git fetch origin
$ git checkout --track origin/S5P4418
```

## 3> Build RIOT for JF4418:

Open MinGW shell and do the following commands:

```
$ cd RIOT/examples/gnrc_networking
$ make BOARD=jellyfish
```
After that, we have the executable under 

```
examples/gnrc_networking/bin/jellyfish/gnrc_networking.elf
```

## 4> Running RIOT on JF4418:
 
First, we convert executable file .elf to .bin

```
$ arm-a9-eabi-objcopy -O binary gnrc_networking.elf gnrc_networking.bin
```

Copy gnrc_networking.bin into micro SDCard (FAT partition), we copy binary image to DDR RAM by using u-boot commands

```
u-boot > fatload mmc 0:1 0x48000000 gnrc_networking.bin
``` 

Then run the RIOT OS:

```
u-boot> go 0x48000000
```

# YOUTUBE DEMO CLIP

	
Complete Example

Expanding on @MGA's Answer
While its not possible to embed a video in Markdown you can "fake it" by including a valid linked-image in your Markdown file, using this format:

[![IMAGE ALT TEXT](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](http://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE "Video Title")

Explanation of the Markdown

If this markdown snippet looks complicated, break it down into two parts:

an image
![image alt text](http//example.io/link-to-image)
wrapped in a link
[link text](http//example.io/my-link "link title")

Example using Valid Markdown and YouTube Thumbnail:

Everything Is AWESOME

We are sourcing the thumbnail image directly from YouTube and linking to the actual video, so when the person clicks the image/thumbnail they will be taken to the video.

Code:

[Demo](https://www.youtube.com/watch?v=UWRXe6LUaw4)