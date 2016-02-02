# Plugin Channel Configuration

Every plugin needs to the set the number of input and output buses.
A bus is the way to transfer audio data between the plugin and the DAW.
Each bus contains a layout of channels (mono, stereo, quadraphonic, etc).

By default all plugins have one input and one output bus both of which contain stereo channels.
However, we can change a bus and also edit their channels.

### **Set channel configuration:**
The processor contains a struct of audio buses. These are the input and output buses that we can edit by following the next steps.

1 In the constructor of the processor class we can add/remove an input/output bus.
Note: it is obvious that every plugin must have at least one input and one output buses! So, don't delete them all!

2 Override the setPreferredBusArrangement (bool isInputBus, int busIndex, const AudioChannelSet& preferred) method.
This method is called from the DAW many times for each one of the avalaible buses and sets the layout of its channels.


Examples:

1 Plugin Channel Config 
(In, Out) = (Mono, Mono), (In, Out) = (Stereo, Stereo) and (In, Out) = (Mono, Mono->Stereo)
- We have 3 different channel configurations. So, we can use one bus. 
However, our processor already contains one bus so we 
don't have to add/remove any bus in the constructor of the processor.
- Our setPreferredBusArrangement method would be
    
        bool setPreferredBusArrangement (bool isInputBus, int busIndex, const AudioChannelSet& preferred) 
        {
        // get the number of all the supported channels (mono, stereo, quadraphonic, 5.1, etc)
        const int numChannels = preferred.size();
    
        // do not allow disabling channels as out input is either Mono or Stereo
        if (numChannels == 0) return false;
    
        // pass the call on to the base class	
        return AudioProcessor::setPreferredBusArrangement (isInputBus, busIndex, preferred);
        }

2 Plugin Channel Config (In, Out) = (Mono, Mono) and (In, Out) = (Stereo, Stereo) 
- We have 2 different channel configurations. So, we can use one bus. 
However, our processor already contains one bus so we don't have to add/remove any bus in the costructor of the processor.
- Our setPreferredBusArrangement method would be
	
        bool setPreferredBusArrangement (bool isInputBus, int busIndex, const AudioChannelSet& preferred) 
        {

        // get the number of all the supported channels (mono, stereo, quadraphonic, 5.1, etc)
        const int numChannels = preferred.size();
	    
        // do not allow disabling channels as out input is either Mono or Stereo
        if (numChannels == 0) return false;

        // support only mono and stereo channels
        if ((numChannels > 2)) return false;
	    
        // always have the same channel layout on both input and output on the main bus
        // as we need the input and output channels of each to be equal.
        if (! AudioProcessor::setPreferredBusArrangement (! isInputBus, busIndex, preferred))
              return false;

        // pass the call on to the base class
        return AudioProcessor::setPreferredBusArrangement (isInputBus, busIndex, preferred);
        }



3 Plugin Channel Config (In, Out) = (0, Stereo) and (In, Out) = (0, 16xStereo) 
- We have 2 different channel configurations. 
Here we need 17 output buses with stereo channels.
So, in the constructor we have to clear the output buses and add 17 output buses.

        // Clear the default stereo output bus.
        busArrangement.outputBuses.clear();
 
        // add  17 output buses.
        for (int busNr = 0; busNr < 17; ++busNr)
        {
            busArrangement.outputBuses.add (AudioProcessorBus (String ("Output Bus ") += String (busNr), 
                                        AudioChannelSet::disabled()));
        }


- Our setPreferredBusArrangement method would be
        
	    bool setPreferredBusArrangement (bool isInputBus, int busIndex, const AudioChannelSet& preferred) 
	    {
	    // get the number of all the supported channels (mono, stereo, quadraphonic, 5.1, etc)
	    const int numChannels = preferred.size();
	    
	    // suport only stereo buses
            if ((numChannels != 2)) return false;
	    
	    // pass the call on to the base class
	    return AudioProcessor::setPreferredBusArrangement (isInputBus, busIndex, preferred);
	    }
