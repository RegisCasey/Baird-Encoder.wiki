

## VoyagerImb

For software you can use to display the image, aizquier's [VoyagerImb program](https://github.com/aizquier/voyagerimb) can read and display audio from the Baird Decoder as the audio is structured like a basic analog television signal.

**Keep in mind that VoyagerImb only supports mono .wav files. The program cannot display .sld or stereo/multi-track .wav files.**

![image](https://github.com/RegisCasey/Baird-Encoder/assets/138264475/e7f94999-8e34-431d-a067-252a9645a20d)

Pros of **VoyagerImb**:
- Displays a new render of the image whenever "REPLOT", allowing to make precise adjustments on the fly.
- You don't *strictly* need to know the size of the image; you can put play around with the numbers until an image starts to appear.

Cons:
- Cannot rip each frame individually.
- Does not have any corrections against image slanting.

## Baird Decoder

Regis' [Baird Decoder](https://github.com/RegisCasey/Baird-Decoder) can also build image files from audio samples, and save each frame as a `.bmp` file.

**For .wav files, the Baird Decoder can only support mono .wav files.**

![image](https://user-images.githubusercontent.com/138264475/251069393-945974f8-39a0-4c5e-92d9-dc114a03a525.png)

Pros of **Baird Decoder**:
- Saves each frame in the audio as an image.
- Has Slant Correction.
- Support for .sld files, as well as color and compressed .sld files.

Cons:
- Adjustments cannot be made on the fly (you have to run the script again if you modify the values)
- You **HAVE** to know a good amount about the image within the audio, such as resolution and frame rate, to get a decent picture.
- Not GUI based (you have to modify values in a script to use it).

Cons of both:
- Cannot stabilize audio signals (assuming the audio came from a cassette or another medium where timing isn't perfect)
