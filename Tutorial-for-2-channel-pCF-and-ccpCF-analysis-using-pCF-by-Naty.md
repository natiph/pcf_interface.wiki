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


You can also click on _Apply ccpCF_ which will correlate channel 1 to channel 2 