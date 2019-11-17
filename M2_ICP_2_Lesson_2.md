Introduction

Major task was to classify audio using “pytorch” library.

and pytorch library for audio classification
We have used 10 classes of classification.

Then, we proceeded with the audio classification part. Audio classification was challenging as we had to convert it into spectrogram and applied deep learning algorithms on spectrogram images.

## Audio Classification:
1. We used google colab for developing Python code.
2. Import pytorch library.
3. We Converted the .wav files into .png files in order to get their spectrograms. We saved the spectrograms of 10 different classes in 10 different folders. 
4. We used torch data loader to load images and create datasets. 
5. We trained our models on the datasets by calculating loss and doing Back-Propagation. 
6. We tested our output using validation dataset.

We were struggling with the validation percentage when the classes were increased to 10. We got 98% accuracy with only 2 classes.

We learned audio classification using deep learning.