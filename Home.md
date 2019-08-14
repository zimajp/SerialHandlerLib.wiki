# What is this
This library support to handle serial port in Unity.

# How to use

## Step 1. Download the library file.

1. Access [here](https://github.com/zimajp/SerialHandlerLib/blob/master/SerialHandlerLib.dll).
1. Click Download button.
![download](https://user-images.githubusercontent.com/19573497/62994934-9ff56500-be88-11e9-8b8b-6a7607fc479a.png)

## Step 2. Import the library file to Unity project.

1. Create "Plugins" folder in "Assets" folder.
![createfolder](https://user-images.githubusercontent.com/19573497/62995056-332e9a80-be89-11e9-88aa-00389879b29d.png)
1. Drag & Drop “SerialHandlerLib.dll” in "Plugins" folder.
![drag drop](https://user-images.githubusercontent.com/19573497/62995076-4c374b80-be89-11e9-834d-19a159782d8f.png)

## Step 3. Change setting for using the library.

1. Select "Edit" -> "Project Settings..." in menu bar.
1. Select "Player" -> “Other Settings” in "Project Settings" window.
![othersettings](https://user-images.githubusercontent.com/19573497/62995094-5e18ee80-be89-11e9-98e8-d9103cd0aad5.png)
1. Change "Api Compatibility Level" to ".NET standard 2.0".
![changesetting](https://user-images.githubusercontent.com/19573497/62995278-09c23e80-be8a-11e9-945c-a2d1cdf4cfd5.png)

## Step. 4 Create a C# script in Unity.

1. For example, create the following script and attach it to a GameObject.
```C#
using System;
using SerialHandlerLib;
using UnityEngine;

public class SerialHandlerTest : MonoBehaviour
{
    private SerialHandler serialHandler;

    void Start()
    {
        serialHandler = new SerialHandler();
        serialHandler.OnDataReceived += OnDataReceived;
        serialHandler.SendLog += WriteLog;
        serialHandler.Init("/dev/cu.usbmodem14101", 115200);
        serialHandler.StartRead();
    }

    void OnApplicationQuit()
    {
        serialHandler.Dispose();
    }

    void OnDataReceived(string message)
    {
        try
        {
            Debug.Log(message);
        }
        catch (Exception e)
        {
            Debug.LogWarning(e.Message);
        }
    }

    void WriteLog(string message)
    {
        try
        {
            Debug.Log(message);
        }
        catch (Exception e)
        {
            Debug.LogWarning(e.Message);
        }
    }
}
```
![log](https://user-images.githubusercontent.com/19573497/62995773-54dd5100-be8c-11e9-81b4-0bc0d30a9e28.png)
1. In [Example](https://github.com/zimajp/SerialHandlerLib/tree/master/Example), values written to the serial port from Arduino is used in Unity.





