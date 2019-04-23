Welcome to the Platts_AAP_CW wiki!

The task in this coursework was to develop a utility plugin that could implement mid-side encoding and decoding, as well as this the plugin must have a parameter for adjusting the stereo width of a signal. It was also required to further enhance this core task with new features to add to the plugin.

**Core Task**

The core task consisted of implementing the stereo/mi-side encoding and decoding of input and output signals as well as creating a slider that could adjust the stereo width of the signal. 

The rough equations for implementing the encoding and decoding were give in the CW brief and implemented as follows in xcode.

Encoding of MS to Stereo:
 auto xSide = 0.5f * (channelDataLeft[i] - channelDataRight[i]);
 auto xMid = 0.5f * (channelDataLeft[i] + channelDataRight[i]);

Encoding Stereo to MS:
 auto xMid = channelDataLeft[i];
 auto xSide = channelDataRight[i];

Decoding of MS to Stereo:
 channelDataLeft[i] = (xMid + xSide);
 channelDataRight[i] = (xMid - xSide);

Decoding of Stereo to MS:
 xMid = channelDataLeft[i];
 xSide = channelDataRight[i];

The output of each of these signals was multiplied by 0.707 (-3dB) in order to reduce the effect of clipping on the master. With MS encoding and decoding it is common through the number of functions that the output can increase by 3dB. 

As well as the encoding and decoding equations, the CW brief gave further guidance towards implementing the stereo width equations.

Stereo Width:
 xSide = width * xSide;
 xMid = (2.0f - width) * xMid;

The values of all of these parameters were stored in the memory block. This was done by using the following code in the get state information block of the processor.cpp

e.g:
 MemoryOutputStream stream(destData, true);
 stream.writeFloat(*stereoWidth);

The following code was also used in the set state information block in order to restore the parameters.

e.g:

  MemoryInputStream stream(data, static_cast<size_t> (sizeInBytes), false);
  stereoWidth->setValueNotifyingHost(stereoWidth->getNormalisableRange().convertTo0to1(stream.readFloat()));



**User Interface**

In order for a user to have control over the plugin, an appropriate user interface was to also be created. 
The user interface required for the parameters and their type to be selected within the pluginprocessor.h file. The pluginprocessor.cpp file contained the bulk of the parameters for these controls. Parameters and their range of values were selected and assigned. 

Before the bulk of processing in the processblock these parameters were activated by linking their values to the parameters that they would be affecting. 

e.g: 
 auto inputChoice = inputSelect->getIndex();

This allows for the input to be selected when the associated index of the combo box is selected.

This method was done for all parameters including float and boolean values in order to allow control via the user interface. 

In the case of float values this consisted of just multiplying the associated value with an equation. With the combo boxes this consisted of creating an if statement that depended on the values of the combo box that were selected.

e.g: 

 if (inputChoice == 1 && outputChoice == 1)

This was done for each possible input and output choice, with different equations for each to allow for the correct output. 

**Advanced Task**

The advanced task consisted of further developing the plugin by adding new features. As this was a stereo plugin I decided on adding some features that are usually prominent in plugins of this type. These features included; Mid and side inversion, mid and side gain as well as a swap channels feature.

First we will look at the mid and side inversion.
Two boolean parameters were used for this. When selected the mid/side signal would be flipped on its y-axis. This was done by simply multiplying the the signal by -1 when the box was selected. This new flipped signal was stored in a variable and then multiplied by the gain of the signal. 

e.g:
 auto phaseM = invertChoiceM ? -1.0f : 1.0f;
 xMid = phaseM * xMid;
 auto phaseS = invertChoiceS ? -1.0f : 1.0f;
 xSide = phaseS * xSide;

Mid and side gain.
Another two float parameters were set up that would be used to control the mid and side gain within the plugin.
The following code was used in order to implement this. 

e.g:
 // Mid Gain
 xMid = gainM * xMid ;               
 // Side Gain
 xSide = gainS * xSide

Here the mid and side signals are just being multiplied by the float value. 

Channel Swap.
The channel swap feature swaps the left and right output channels. This was implemented using a choice box for OFF/ON selection with this choice box editing the getWritePointer values which assign what channel is what. The combo box would supply an alternative route for the audio to be routed in order to swap the channels. 



**Evaluation**

1) What aspects of the advanced task were you able to undertake? 

Initial research was undertaken into additional features that the plugin could have. This consisted of looking into already existing stereo plugins before deciding on what could be added. As mentioned above i had decided on adding a mid/side inversion, a mid and side gain control as well as a channel swap. The way in which these features were implemented were included above.

I had also looked into adding additional features such as a signal analyser and a dry/wet mix control. I attempted to add these features based off of research however I could not get them working.

2) What bugs does your plugin currently have (if any)?

When switching between controls sometimes the plugin has the tendency to pop and produce further clipping.  

3) Were you to continue to develop this project, what would be the next step(s)? How
would you improve upon or develop the work? 

Firstly, I would look further into implementing the features that I failed to get working. The addition of these features further enhances the functionality of the plugin. 
I would also like to look into using the GUI editor to allow for a more creative user interface design to my plugin. 

