# Instructions

1. Install Visual Studio if you haven't already from [here](https://visualstudio.microsoft.com/downloads/)

<img src="https://cdn.discordapp.com/attachments/962420663438692365/1120749948879777792/image.png" width=800>

2. Create a "Class Library (.NET Framework)" and select .NET Framework 3.5

<img src="https://cdn.discordapp.com/attachments/962420663438692365/1120750143218667550/image.png" width=800>

3. Rename your class to whatever you want (Has to be unique)
4. Right click on References and add the UnityEngine.dll that's located in "./NoTime_64(32)/Managed/UnityEngine.dll"

<img src="https://cdn.discordapp.com/attachments/962420663438692365/1120750513353412608/image.png" width=500> 
<img src="https://cdn.discordapp.com/attachments/962420663438692365/1120753544820178944/image.png" width=800>

### Simple fps unlocker

        int fps;
        void Update()
        {
            fps = int.Parse(File.ReadAllText(Application.dataPath + "/Mods/CustomFPS/CustomFPS.txt"));
            Application.targetFrameRate = fps;
        }

        void Start()
        {
            Debug.Log("CustomFps");
        }