

# EXTRACTING FRAMES FROM VIDEOS FOR CONVERSION 
**The Baird Encoder currently cannot read from video files, such as .mp4.**

If you wish to convert videos to an audio format, there's a way you can do this (although it requires you to have a video editor that can export individual frames). If you don't have one, both VirtualDub and [VirtualDub2](http://www.virtualdub2.com/) can export image frames, and the programs are both freeware.

I'm going to be covering this using VirtualDub2, but the idea is similar for various other video editors

**For these tutorials, we are converting the video to a 64x68 image size at 30fps. PLEASE BE AWARE THAT .WAV DOES NOT SUPPORT THIS RESOLUTION AT SUCH FRAME RATES, and these images will need to be compiled as a .sld file.**

## VirtualDub2

To get started, open your video in **VirtualDub2**, it should look something like this:

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/1a395222-b55f-4a05-9dcf-d6f56d5416ab)

Next, go to **Video > Filters**, and a new window will pop up. From there, click **Add...**, and look for **Resize**.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/2a026247-6aef-439b-84ce-405c6e8dd62a)

Set the height size to `68`, and the program will adjust the video scaling for you like this:

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/786064a9-c1f8-4d65-bf5b-96a471b04bab)

Hit **OK** and add another effect called **Crop**.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/6a0d606e-b0d2-4f73-9165-ad2b2cbb8f47)

Crop the sides until the image sizes says it's `64x68`, and click **OK**.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/560e6fd8-c3ee-4bdc-865b-d0602f4f28b8)

The last effect you are going to add it called **Canvas size**, so add it to our filter list, and set the mode to **Add/remove borders**, and set the Y value to `2`.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/32fd1ce3-5c91-47fd-bc43-b37d647765b0)

What this will do is add a black bar on the top and bottom of the frame, which is necessary for image alignment and frame indication. 

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/517ea10c-b325-49f1-8488-bf90ac20c89d)

Click **OK** on the *Filters* window to apply your filters, and to return to the main screen. Once there, go to *Video > Frame Rate*.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/16279a6a-19b7-444b-bca2-8f890cf9e269)

Under *Frame Rate Conversion*, set it to **Convert to FPS**, and set the value to `30`, then hit OK.

Once that's done, trim the video if necessary or add additional effects, but now you're going to go to **File > Export > Image Sequence**.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/6f9fcafe-e0dc-4509-b5ea-1b34173fe5b0)

Once there, set the *Output Format* as `.png`, and don't forget to set a directory for the frames (there will be many of them). Once that's done, click OK.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/d18be59d-8814-4c94-a0d4-6a0841421b38)

Let VirtualDub2 do its thing, and you should be left with a folder full of video frames to work with.

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/146d3f20-ce9c-4a5c-b163-c76b5a3f83de)
