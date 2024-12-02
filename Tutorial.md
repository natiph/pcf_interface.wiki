Welcome to the pair Correlation Analysis Software (p-CAS) tutorial!

By Natalia Philipp, Estrada lab, UBA-CONICET, Argentina.

 **Tutorial for pCF**

Hello!

This is a tutorial for the **p-CAS** interface. This interface was created to process line data and perform pair correlation function to your data. It is inspired by the famous SimFCS comercial program by Enrico Gratton. We made an open access update where we left out a lot of functions that we don't need for this particular analysis (the SimFCS does a lot more than pCF) and added some other funciton that we needed for analysis and the comercial version doesn't give. Plus, since it was written in Python, the code is open access and if the you want, you can change and add more functions to it.


# **Let's start with the tutorial**

When you open the interface it should look like this:
![image1](https://github.com/user-attachments/assets/3377361b-e11d-466c-8f4d-dc8a437098fa)

On the left upper corner you have two buttons:

1) Load lines: use this one for uploading you measurements

2) Load pCF files: this is an alternative option if you already did you analysis, saved the pCF performed and now you want to reopen that pCF to visualize it.

This program allows three types of files:

a)_*.czi_: which is the data format of the Zeiss files.

b) _*.tif_: typical image files. You can transform your .czi, .lsm etc into this format as well.

c) _*.b64_: simulated data

You can upload up to two files at a time. This is usefull when you have two channels of adquisition. In the case of the _*.czi_ files you just need to upload one, the interface will interpreter the two channels and separate them.

I will use simulations for the tutorial, they are available in this github, you can use them to replicate the results. 
The first simulation is a box containing two populations separated by an impenetrable wall. On one side, the particles difuse with D= 1 µm2/s and the others with D= 40 µm2/s.

Once you uploaded the data, the kimogram will be displayed. 
![image2](https://github.com/user-attachments/assets/a3d6495f-2a9e-4485-878f-f8403da1f59a)

The buttons on the top of the kimogram are helpfull for exploring your lines. The _lenses_ can be use to see with more detail a certain area of the kimogram. Since the lines are averaged to fit the whole image, it is usefull to zoom in to average less. 
The _h-lines_ button will open a new window where you can see the profile of intensity by averaging as many lines as you want (and have). In cases where you have a membrane like in this simulation, this function is helpfull to point out where it is located.
![hlines](https://github.com/user-attachments/assets/625206d1-0799-40be-89f9-f0ac9cd9f97d)


The _togggle kimogram_ is only relevant if you have more than one kimogram. I will get back to that later. 
Finally, the _choose colormap_ option allows you to choose between a few different colormaps for your plots. The default is _smooth viridis_. If you are fond of the way the SimFCS plots looked, you can choose the jet colormap but be aware that the color gradient is not linear. For more info on that check [this page](https://matplotlib.org/stable/users/explain/colors/colormaps.html).

Now lets turn our attention to the parameters table:
![imgt3](https://github.com/user-attachments/assets/26bb6377-7665-4aa8-813f-17a184407f47)


You should complete this information for the correlation to be performed. It is quite similar to the SimFCS Carpet Analysis window. Lets upack it:

*  Line time: this is your adquisition time. line time = 1/Sampling frequency. If you upload a _*.czi_ or _*.B64_ file, the interface will obtain this parameter from the metadata. The _*.tif_ files don't have that, so you will have to provide it. Attention!! Your are suposse to provide this parameter in miliseconds (ms).

* First and last line: after exploring your data you should select the lines over which you want to perform the correlation.

* Distance (px): choose the pCF distance to compute in pixels. For autocorrelation write 0.

* H and V smoothing: these are the smoothing performed horizontally (H) and vertically (V), which correspond to averaging pixels and lines correspondingly. The defaults are set to 4 pixels (in out case that matches the PSF size) and 10 lines. Feel free to change them as you like.

* Reverse: click it if you want the correlation to be performed in reverse.

* Normalize: click it if you want the amplitude of you pCF(dr) to be normalize by the G(0).

Once you have completed the table, click the _Apply pCF_ button. As an example, I will perform the pCF(16) on the simulation. It should open a new window where the kimogram for the computed corrrelation is displayed.

![pcf_window](https://github.com/user-attachments/assets/e3fd14e1-819b-4f70-8e84-4f4448632895)


If you want to save the correlation data click on the _Save data_ button and choose the file name and location. You can also save the correlation time with the _Save Time_ button. The _Save Plot_ one will save the kimogram as a _'*.png' file.
By looking at the kimogram you can already see the diference in the two populations with different correlation times. To quantify it you can use the _Profile_ button at the bottom. It will open a window like this:

![image](https://github.com/user-attachments/assets/409edb73-37b4-4967-b53b-efcccbc63bb6)

Never mind the _Channel 1_ part, that will only matter when you have a second channel. By choosing a pixel (and how many you want to average) you can plot the correlation. By clicking in a point in the plot, the values will be displayed on the bottom so you can get your correlation time. 

As an example:
![profile2](https://github.com/user-attachments/assets/ebd9a0b6-0dc8-4345-9f4f-7a576dc6a32a)


In my simulation the pixel size is 50nm so for a pCF(16), t = 0.004s corresponds to a D = 40 µm2/s which is what I had simulated for this region. By changing which pixels I'm averaging I can, for example see the efect of the impenetrable wall in the middle. For the pixels correlation from one side to the other there is no clear correlation peak.
 

![profile3](https://github.com/user-attachments/assets/194fd376-7045-4779-9030-c322c66ae131)


This concludes the most basic analysis you can do with this interface. Hope you like it :)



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

![2ch_nofilter_pcf](https://github.com/user-attachments/assets/c53376b5-008d-4ad0-a9b7-cdaf2304ed16)


You can also click on _Apply ccpCF_ which will correlate channel 1 to channel 2. The visualization is analogous to the pCF. _Ch1 to Ch2_ means that the correlation was performed analyzing the intensity on CH1 and correlationg it with the one on CH2 at dr pixels after. The inverse is performed under the label _Ch1 to Ch2_.


For both the pCF and ccpCF, when you want to save the data it will open a window where you should select the location for the first file (CH1 or CH1 to CH2) after saving, it will automatically open a new saving window for CH2 or CH2 to CH1.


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

![2ch_filter_ccpcf](https://github.com/user-attachments/assets/69a9764d-8551-43ee-94df-ce87af250d26)

![2ch_profiles_filter_ch1_ccpcf](https://github.com/user-attachments/assets/4fe6e45d-6946-4e96-8001-af752aa9262a)


![2ch_profiles_filter_ch2_ccpcf](https://github.com/user-attachments/assets/ed1d117b-5704-46be-bf93-c8494de537ac)

Now you can try it no your own data! 

Bye :)

