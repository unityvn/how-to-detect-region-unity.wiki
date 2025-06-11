# 🌍 How to detect regions in Unity
## ❓Problem Statement
- Recently, I received a task: `Change the logo/background for the loading screen if the user is in the Japanese market 🇯🇵`.
- When I got the task, I was confident it would be simple—just use `RegionInfo.CurrentRegion.TwoLetterISORegionName` to get the current region of the user's device. However, when running the game and logging the result, it didn’t work as expected. Even though I was in Vietnam, the results were inconsistent. I tested on various environments like Editor (Windows/macOS), iOS, and Android, but the results often returned `US` or `IV`, even though my device settings were set to Vietnam.
- After researching, I found several others facing the same issue:

  - [RegionInfo.CurrentRegion returns wrong region](https://discussions.unity.com/t/regioninfo-currentregion-returns-wrong-region/938267)
  - [C# CurrentCulture always return “en-US”](https://discussions.unity.com/t/c-currentculture-always-return-en-us/630359)
  - [CultureInfo.CurrentCulture always returning Invariant Language (Invariant Country)](https://discussions.unity.com/t/cultureinfo-currentculture-always-returning-invariant-language-invariant-country/714652)

- I still haven’t found an explanation for why the results are incorrect.

## 💡Solutions

- During my research, I found several ways to determine the user's region:
### 🧩 Method 1: Detect via System Language
Example:
```csharp
    private void Start()
    {
        if (Application.systemLanguage == SystemLanguage.Japanese)
        {
            // Handle logic
        }
    }
```
✅ Advantages:

- Easy to use as it is built into Unity.
- No access permissions required.

❌ Disadvantages:

- Low accuracy because users can change their system language.

### 🧩 Method 2: Detect via Device Region
Example:
```csharp
    private void Start()
    {
        if (RegionInfo.CurrentRegion.TwoLetterISORegionName.Equals("JP"))
        {
            // Handle logic
        }
    }
```
Example: Using [system region unity](https://github.com/unity-package/system-region-unity)
```csharp
    private void Start()
    {
        if (RegionHelper.GetCurrentRegion().TwoLetterISORegionName.Equals("JP"))
        {
            // Handle logic
        }
    }
```

✅ Advantages:

- Easy to use as it is built into Unity.
- No access permissions required.

❌ Disadvantages:

- Medium accuracy because users can change their device region (though this is rare).
- Results may be incorrect in some cases (as mentioned above). However, I wrote a library to handle this issue and provide accurate results on Android/iOS.
- You can use the [system region unity](https://github.com/unity-package/system-region-unity) library to get the current region of the device.

### 🧩 Method 3: Detect via Network IP Address

- Using some APIs, you can determine the user's location based on their IP address. Popular APIs include:
  - [ip-api.com](http://ip-api.com/json/)
  - [ipinfo.io](https://ipinfo.io/json)
  - [ipwhois.app](https://ipwhois.app/json)

- Example using [ipinfo.io](https://ipinfo.io/json):

```csharp
    void Start()
    {
        StartCoroutine(GetIPRegion());
    }

    IEnumerator GetIPRegion()
    {
        UnityWebRequest www = UnityWebRequest.Get("https://ipinfo.io/json");
        yield return www.SendWebRequest();

        if (www.result == UnityWebRequest.Result.Success)
        {
            Debug.Log(www.downloadHandler.text);
        }
        else
        {
            Debug.LogError("Error: " + www.error);
        }
    }
```

Result when running the game:

<img width="348" alt="Screenshot 2025-06-11 at 22 48 17" src="https://github.com/user-attachments/assets/01ab7750-fc3f-4411-80dc-5f356d1008f1" />

✅ Advantages:
- No permissions required (easily accessible via third-party APIs).
- Can determine country, region, and city (usually accurate to the city level).

❌ Disadvantages:
- Requires an internet connection (must be online to access the API).
- Relies on third-party services (if the API is down or changes, results may be affected).
- Requires JSON parsing to extract necessary information.
- Results may be inaccurate if the user uses a VPN.

### 🧩 Method 4: Detect via GPS (Global Positioning System)

✅ Advantages:
- High accuracy (can determine latitude, longitude, and altitude).
- Useful for location-based games/apps (e.g., AR games, tracking).

❌ Disadvantages:
- Requires location access permissions (on Android/iOS, user consent is needed).
- Consumes battery and resources (especially for continuous tracking).
- Not available in environments with poor signal (indoors, basements).

(If anyone has used this method, feel free to contribute an example. Thanks in advance! 😊)

## 📊 Summary of Advantages and Disadvantages of Region Detection Methods in Unity

| 💡Method                              | ✅ Advantages                                                                                   | ❌ Disadvantages                                                                                 |
|-------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| **System Language**                 | - Easy to use with `Application.systemLanguage`<br>- No permissions required                  | - Low accuracy as users can change their language settings                                      |
| **Device Region**                   | - Easy to use with `RegionInfo`<br>- No permissions required<br>- Can be improved with libraries | - Medium accuracy<br>- May return incorrect values on some devices or operating systems        |
| **Network IP (via API)**            | - Can accurately determine country, region, and city<br>- No permissions required             | - Requires internet connection<br>- Relies on third-party APIs<br>- Inaccurate with VPN<br>- Requires JSON parsing |
| **GPS**                             | - High accuracy<br>- Useful for location-based applications                                   | - Requires location permissions<br>- Consumes battery<br>- Ineffective in poor signal areas    |

> 🔗 Reference library for more accurate device region detection: [system-region-unity](https://github.com/unity-package/system-region-unity)

## 📌 Conclusion
- Each method has its own advantages and disadvantages. Depending on the specific requirements of your application, you can choose the most suitable method.
- In my case, I chose Method 2 because:

  - It is easy to use, does not rely on third-party services, and does not require permissions.
  - Medium accuracy is sufficient for my needs since my game allows offline play.
  - Users rarely change their device region (or leave it on automatic settings).