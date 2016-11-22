1.	Open IJ and create an **Audio Application** or **GUI Application**. Delete all source files except for `main.cpp`
2.	Add `JUCE/modules/juce_audio_plugin_client/Standalone/juce_StandaloneFilterWindow.h` in the app
3.	Add plug-in source code files via IJ
4.	In main.cpp:
    - Add extra definitions
> ```c++ 
#define JucePlugin_MaxNumInputChannels 2
> #define JucePlugin_MaxNumOutputChannels 2

    - Include 
>```c++
#include "juce_standalonefilterwindow.h"

    - Create
>```c++
PropertySet* defaultSet = nullptr;

    - In private data add:
>```c++
ScopedPointer<StandaloneFilterWindow> mainWindow;

    - In constructor: 
>``` c++
mainWindow = new StandaloneFilterWindow(getApplicationName(), Colours::black, defaultSet, true);
mainWindow->setTitleBarButtonsRequired(DocumentWindow::allButtons, false);
mainWindow->setVisible(true);
mainWindow->setResizable(true, true);

5. Save and open in IDE. 