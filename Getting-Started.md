# Instant Gratification
Here is a quick way to get some use out of Convolve-J:

Download [Convolve-J.jar](https://github.com/cjritola/convolve-j/blob/master/ConvolveJ/ConvolveJ.jar?raw=true).

* Download a pre-generated reverb impulse [here](https://drive.google.com/file/d/0BxvD4PHJkNOncGozbE1SbDVFRUE/view?usp=sharing).

* Download a music snippet as the input [here](https://drive.google.com/file/d/0BxvD4PHJkNOnYmJ2YlFKMWk4MlU/view?usp=sharing).

...save them to the same directory as ConvolveJ.jar

From that directory run:
`java -jar ConvolveJ.jar smb2.wav reverbImpulse16b44k.wav output.wav`

Play output.wav in your favorite audio player.

# Note
Convolve-J prefers to have the same number of channels for both input and impulse, such as making both stereo even if the input is intended to be mono. The output will have the number of channels of the input (the audio to be convolved) file.