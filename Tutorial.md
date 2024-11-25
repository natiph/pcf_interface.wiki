Welcome to the pcf_interface tutorial!

By Natalia Philipp, Estrada lab, UBA-CONICET, Argentina.

 **Tutorial for pCF**

Hello!

This is a tutorial for the **pcf by Naty** interface. This interface was created to process line data and perform pair correlation function to your data. It is inspired by the famous SimFCS comercial program by Enrico Gratton. We made an open access update where we left out a lot of functions that we don't need for this particular analysis (the SimFCS does a lot more than pCF) and added some other funciton that we needed for analysis and the comercial version doesn't give. Plus, since it was written in Python, the code is open access and if the you want, you can change and add more functions to it.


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