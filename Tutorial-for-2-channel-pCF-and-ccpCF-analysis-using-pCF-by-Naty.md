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

![2ch_nofilter_pcf](https://github.com/user-attachments/assets/c53376b5-008d-4ad0-a9b7-cdaf2304ed16)

![2ch_nofilter_ccpcf](https://github.com/user-attachments/assets/25d37622-7e9e-47e6-b154-a42ad5c660c0)

If you want to plot the _Profiles_ it will open a new window. By toggeling the channel button in the profile window you can change over which channel you want to plot the profiles. 

![2ch_profiles_nofilter2](https://github.com/user-attachments/assets/a7bf432c-d3e9-47db-9fe6-562a265cc72f)

In the caso of the pCF for channel 2, you can see that the apparent D ≈ 60 μm2/s (an error of 50% over the simulation value). And if you see the ccpCF kimgrams or check the profiles you will see a possitive correlation even thogh this two types or particles are not correlating at all. That is due to the bleeding between the two channels.

![2ch_profiles_nofilter_ccpcf](https://github.com/user-attachments/assets/f0e1376e-a448-44f7-9fca-4c02065b1c3a)


## Filtering data

As I said already, if you are adquiring data with two fluorosphores on simultaneus channels it is very likely you will have spectral bleeding from one channel to the other. For most techniques, by changing your adquisition set up you may make it negletable but for correlation, even a 1% bleeding can interfere in the calculation leading to innacurate results. To properly fix that, you should always take control measurements for each fluorosphore. It is necesary, for filtering the data, to know how much of each fluorosphore is colected by each channel. Once you have your data plus the controls you can use the interface to perform the filtering and correlation computation.

Let's assume you already uploaded your data, you have completed the table data and now you want to perform pCF over it. Now click on the _Spectral filter_ button. This will open a new window to upload the control files. You will be ask to upload the control for the first protein (assuming it is the one you want to study in channel 1). If you upload a _*.czi_ file it will automatically ask you for the control for the second protein. This file does not need to be a line adquisition, it can be an image. If instead you upload a _*.b64_  (which should be the first channel file for the control for protein 1) you will be ask to upload an additional file for protein 1. After you upload the second channel for the protein 1 it will ask for the files for the second protein 

![flter](https://github.com/user-attachments/assets/88cd83a0-154c-4bcf-9bec-9010132c0e51)


![controlfiles1](https://github.com/user-attachments/assets/e8bb71dd-7071-4023-8d7b-13de1fa5f071)

![control1_2](https://github.com/user-attachments/assets/df438d4d-9700-4a9e-8ce0-5ee1b37340ae)


When you upload the files the interface should reflect it with a message. The you can run the correlation by clicking on the _Apply filtered pCF_ or _Apply filtered ccpCF_. This two computations will take a little longer to be completed, please be patient. Bear in mind that the program is filtearing each pixel of each line to be analysed before computing the corresponding correlation.
For the example simulation the pCF (filtered) result should be something like this:

![2ch_filter_pcf](https://github.com/user-attachments/assets/0319394c-6ee7-48d7-b086-66cfe3b107dd)


![2ch_profiles_filter_ch1](https://github.com/user-attachments/assets/5d38c67b-ca30-401d-8479-541228789da8)

![2ch_profiles_filter_ch2](https://github.com/user-attachments/assets/b03c2117-2510-440b-8599-5eb39cd2083c)

Now we retrieve D ≈ 1.2 μm2/s and D ≈ 38 μm2/s (the simulated values where 1 and 40 μm2/s). Not only does the correlation for each channel improve, but if you look at the cross correlation after filtering, there is no more positive correlation between the two channels, proving that the filtering worked.

![2ch_filter_ccpcf](https://github.com/user-attachments/a

![2ch_profiles_filter_ch1_ccpcf](https://github.com/user-attachments/assets/4fe6e45d-6946-4e96-8001-af752aa9262a)


![2ch_profiles_filter_ch2_ccpcf](https://github.com/user-attachments/assets/ed1d117b-5704-46be-bf93-c8494de537ac)

Now you can try it no your own data! 

Bye :)

