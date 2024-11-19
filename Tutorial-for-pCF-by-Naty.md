Hello!

This is a tutorial for the **pcf by Naty** interface. This interface was created to process line data and perform pair correlation function to your data. It is inspired by the famous SimFCS comercial program by Enrico Gratton. What we propouse is an update where we left out a lot of functions that we don't need for this particular analysis (the SimFCS does a lot more than pCF) and added some other funciton that we needed for analysis and the comertial version doesn't give. Plus, since it was written in Python, the code is open access and if the user choses to, can change and add more functions to it.


# **Let's start with the tutorial**

When you open the interface it should look like this:
![image1](https://github.com/user-attachments/assets/3377361b-e11d-466c-8f4d-dc8a437098fa)

On the left upper corner you have two buttons:

1) Load lines: use this one for uploading you measurements

2) Load pCF files: this is an alternative option if you already did you analysis, saved the pCF performed and now you want to reopen that pCF to visualize it.

This program allows three types of files:

a) _*.czi_: which is the data format of the Zeiss files
b) _*.tif_: typical image files. You can transform your .czi, .lsm etc into this format as well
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

*  Line time: this is your adquisition time. line time = 1/Sampling frequency. If you upload a _*.czi_ or _*.B64_ file, the interface will obtain this parameter from the metadata. The _*.tif_ files don't have that, so you will have to provide it.

* First and last line: after exploring your data you should select the lines iver which you want to perform the correlation.

* Distance (px): choose the pCF distance to compute. For autocorrelation write 0.

* H and V smoothing: these are the smoothing performed horizontally (H) and vertically (V), which correspond to averaging pixels and lines correspondingly. The defaults are set to 4 pixels (in out case that matches the PSF size) and 10 lines. Feel free to change them as you like.

* Reverse: click it if you want the correlation to be performed in reverse.

* Normalize: click it if you want the amplitude of you pCF(dr) to be normalize by the G(0).

