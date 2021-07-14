# Documents saved to OneDrive

If I save a document based on this template to my OneDrive folder I get this when double clicking on it.

![image](https://user-images.githubusercontent.com/13162784/125317456-ebdd0d00-e330-11eb-830c-3e52dc4c5658.png)

I have added my OneDrive folder into my Trusted Location in Word, but this has not suceeded.

![image](https://user-images.githubusercontent.com/13162784/125609418-b3bb7c67-71d2-42f4-a267-1c67285f3b9b.png)

The above did not work!

A bit more research lead me to the fact that you have to add the **https** variant of your OneDrive, not the mount point (C:\Users\Mike\OneDrive - domain\Documents)

i.e. https variant of my onedrive folder https://domain-my.sharepoint.com/personal/mike_domain/Documents/Documents

![image](https://user-images.githubusercontent.com/13162784/125634033-649874c8-7236-40cb-a243-11ff2b4860a6.png)

And tick "Allow Trusted Locations on my network"

![image](https://user-images.githubusercontent.com/13162784/125633865-501ba0f3-fb40-466a-b57c-aaced1429b12.png)

You get this error message if you forget to tick "Allow Trusted Locations on my network" in the above.

![image](https://user-images.githubusercontent.com/13162784/125609276-45af706c-b31b-4cc9-b38f-d2682bcaf919.png)

Last problem is now solved!

All I need to do now is automate the setting of registry keys in the installer

* HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\16.0\Word\Security\Trusted Locations
  * Value: "AllowNetworkLocations" DWORD = 1

* HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\16.0\Word\Security\Trusted Locations\Location{n} - where {n} is next in sequence
  * Value: "AllowSubfolders" REG_DWORD = 1
  * Value: "Date" REG_SZ = "07/14/2021 14:39"
  * Value: "Description" REG_SZ = "My OneDrive" - Note the saved value is in US format even though my system is set to UK format!
  * Value: "Path" REG_SZ = "https://domain-my.sharepoint.com/personal/mike_domain/Documents/Documents"

The value for the Path(s) ought to be able to be obtained by scanning the registry key HKEY_CURRENT_USER\SOFTWARE\SyncEngines\Providers\OneDrive for entries where LibaryType is "personal" and adding each unique UrlNamespace which is found and not already present in the existing Trusted Locations