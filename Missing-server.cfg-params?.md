# How-To: Inject server.cfg parameters that are not directly supported by faster

1. Faster Profile -> Missions -> Enable Mission selector override

2. Use the Mission Override to inject values into the server.cfg

Example:

![grafik](https://github.com/user-attachments/assets/b9b97b5b-6b45-4838-a185-bfbceae0422b)


```sqf

class Missions
{
  class TestMission01
  {
      template = "AS_Op_HydrocarbonHemmorrage_CVOv03_NoACRE.Altis";
  };
};

class AdvancedOptions 
{
    LogObjectNotFound = false;
};

// forcedDifficulty = "custom";

kickTimeout[] = { {0, -1},{1, 5},{2, 180},{3, 5} };
```

> [!WARNING]  
> If a parameter is added twice, for example, once by faster and once via the missionOverride, you will recieve an error message and the server will not start.