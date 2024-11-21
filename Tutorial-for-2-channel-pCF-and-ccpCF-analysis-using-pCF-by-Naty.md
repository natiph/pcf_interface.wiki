# 2 channel pCF and ccpCF

Hello!


I'm assuming you already read the first tutorial. I suggest you do that first. Here I will show you how to use the interface for line data adquired in two channels. You can do the pair correlation separated for each channel or perform the cross correlation (ccpCF) between them. 

When dealing with two fluorosphores it is very likely you will have spectral bleeding and for correlation, this is catastrophic! But don't panic, we just need to filter the data. All this will be describe below.
Hope it's usefull.

I will use a new simulation to ilustrate how to proceed. In this simulation there are two populations. One diffuses with D = 40  μm2/s, emiting mainly on channel 1 (1000000 cpms) but with a 2% bleeding in channel 2. The other populations has D = 1 μm2/s, emiting mainly on channel 2 (1000000 cpms) and with a 1% bleeding in channel 1. 
We will need two supporting measurements (in this case, simulations). For each fluorosphore we need a measurement where there is only one of them present. In the case of the simulations I just repeated the simulation with only one of the two populations. 

First, open the interface and click on the _Load lines_ button. If you have confocal data in the format of _*.czi_ you will have only one file containing both channels. If you have _*.tif_ or _*.b64_ you should select two files to open, one per channel. When the data is uploaded, the interface should look like this:

![2ch1](https://github.com/user-attachments/assets/5ef43691-600f-4223-8182-0cf32bb959cb)

The _toggle kimogram_ on the top allows you to change over which kimogram will then lenses and the _H lines_  be performed. 
After exploring your data, you should decide the section of lines you want to analyse and complete the table data.
In the marvelous case where you are sure that you don't have any bleeding, you can perform the pair correlation by clicking the _Apply pCF_ button. It should open a new window like this one:

![2ch2](https://github.com/user-attachments/assets/01bcfe3b-31e7-4756-aae8-451c2aad00e6)


You can also click on _Apply ccpCF_ which will correlate channel 1 to channel 2. The visualization is analogous to the pCF. _Ch1 to Ch2_ means that the correlation was performed analyzing the intensity on CH1 and correlationg it with the one on CH2 at dr pixels after. The inverse is performed under the label _Ch1 to Ch2_.


For both the pCF and ccpCF, when you want to save the data it will open a window where you should select the location for the first file (CH1 or CH1 to CH2) after saving, it will automatically open a new saving window for CH2 or CH2 to CH1.

![ccpcf](https://github.com/user-attachments/assets/9656f0f9-6dbf-40b5-84e9-9014d2e724d4)


If you want to plot the _Profiles_ it will open a new window. By toggeling the channel button in the profile window you can change over which channel you want to plot the profiles. 

![2ch_profiles](https://github.com/user-attachments/assets/d067832f-0c42-4e28-97de-eff2161edf40)


## Filtering data

As I said already, if you are adquiring data with two fluorosphores on simultaneus channels it is very likely you will have spectral bleeding from one channel to the other. For most techniques, by changing your adquisition set up you may make it negletable but for correlation, even a 1% bleeding can interfere in the calculation leading to innacurate results. To properly fix that, you should always take control measurements for each fluorosphore. It is necesary, for filtering the data, to know how much of each fluorosphore is colected by each channel. Once you have your data plus the controls you can use the interface to perform the filtering and correlation computation.

Let's assume you already uploaded your data, you have completed the table data and now you want to perform pCF over it. Now click on the _Spectral filter_ button. This will open a new window to upload the control files. You will be ask to upload the control for the first protein (assuming it is the one you want to study in channel 1). If you upload a _*.czi_ file it will automatically ask you for the control for the second protein. This file does not need to be a line adquisition, it can be an image. If instead you upload a _*.b64_  (which should be the first channel file for the control for protein 1) you will be ask to upload an additional file for protein 1. After you upload the second channel for the protein 1 it will ask for the files for the second protein 

![flter](https://github.com/user-attachments/assets/88cd83a0-154c-4bcf-9bec-9010132c0e51)


![controlfiles1](https://github.com/user-attachments/assets/e8bb71dd-7071-4023-8d7b-13de1fa5f071)

![control1_2](https://github.com/user-attachments/assets/df438d4d-9700-4a9e-8ce0-5ee1b37340ae)


When you upload the files the interface should reflect it with a message. The you can run the correlation by clicking on the _Apply filtered pCF_ or _Apply filtered ccpCF_. 



