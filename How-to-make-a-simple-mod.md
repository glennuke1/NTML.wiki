# Instructions

1. Install Visual Studio if you haven't already from [here](https://visualstudio.microsoft.com/downloads/)
2. Create a "Class Library (.NET Framework)" and select .NET Framework 3.5
3. Rename your class to whatever you want (Has to be unique)
4. Right click on References and add the UnityEngine.dll that's located in "./NoTime_64(32)/Managed/UnityEngine.dll"

### Simple fps unlocker mod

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