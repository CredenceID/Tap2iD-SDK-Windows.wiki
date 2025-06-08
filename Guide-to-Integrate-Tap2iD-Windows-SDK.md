## Prerequisites

- **Visual Studio**: 2022 (https://visualstudio.microsoft.com/downloads/)
- **Minimum Framework**** : Net8.0
- **Minimum OS Version** : Windows 11
- **Please ensure the PC is connected to Wi-Fi with active internet access.**
- **Make sure the network is not restricted by a firewall that could block downloads or installation processes.**

### Step 1: Add setting xml file in Maven Local repository

Add the Nexus repository to the settings.xml file of your maven local repository.

You can create it or [download](https://credenceid.box.com/s/swihn0zbrns81bwd4t8ixzlt898nnjvt) it if it does not exist, you will need to add it in Users\\(Username)\\.m2\settings.xml

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">

    <profiles>
        <profile>
            <id>nexus</id>
            <repositories>
                <repository>
                    <id>nexus</id>
 		    <name>Nexus Repository</name>
                    <url>https://nexus.credenceid.com/repository/credenceid-sdk-group</url>
                </repository>
            </repositories>
        </profile>
    </profiles>

    <activeProfiles>
        <!-- Activate the profile to use the Nexus repository -->
        <activeProfile>nexus</activeProfile>
    </activeProfiles>
</settings>
```

### Step 2 : Configure Nexus Repository in Visual Studio

Launch a new or existing windows application in which Windows SDK needs to be integrated

Right Click on the project and select "Manage NuGet Packages"

![1](https://github.com/user-attachments/assets/912701f5-bcf6-4bf2-9dc5-3e2e5e9308da)

Click on the Settings option

<img width="1062" alt="Screenshot 2025-05-19 at 11 41 51 PM" src="https://github.com/user-attachments/assets/ab9bce44-e87b-4c81-8e34-0a745000eeaa" />


Click on "+" button
Configure the NuGet package source in your project adding the path https://nexus.credenceid.com/repository/tap2id-sdk-nuget/.

Make sure to select all "Nuget.org" and "Microsoft Visual Studio Offline" Packages as per the screenshot below:

![2](https://github.com/user-attachments/assets/c0e0abcb-16f0-41de-b334-4822f56891df)

Select "All" package source.

![3](https://github.com/user-attachments/assets/ba65a175-1bf2-4f08-a726-829d00841824)

### Step 3: Add the Tap2iD SDK Dependency

- Before installing the Tap2iDSdk dependency, please ensure the device is connected to Wi-Fi with active internet access.
- Make sure the network is not restricted by a firewall that could block downloads or installation processes.

Browse for "Tap2iDSdk" and click on "Install".

![4](https://github.com/user-attachments/assets/f8d0ed3b-eb74-40e4-bde4-51d5fd33c09d)

Click on "Apply"

![5](https://github.com/user-attachments/assets/68f42c2c-f7e8-4e8c-80fe-84ea25f3a76b)

Click on " I Accept"

![6](https://github.com/user-attachments/assets/2f88c684-e027-4898-bd23-afdad1d026bb)

Installation on NuGet Package Tap2iDSdk will be finished
![7](https://github.com/user-attachments/assets/54f88bcd-8efd-49f2-bb83-2a2e480c7b81)


Check the added nuget package in reference of your project
 - Tap2iDSdk.x.x.x.nupkg

The following package should automatically be downloaded:
 - BluetoothWinUI.x.x.x.nupkg
 - BluetoothBumble.x.x.x.nupkg
 - Tap2idBluetoothCommon.x.x.x.nupkg
 - Logging.x.x.x.nupkg

![8](https://github.com/user-attachments/assets/b71938db-2559-459c-a9a0-6dd0be58c486)

Finally, you need to link the configuration and Python files to your .NET project application. This can be achieved by adding the following entries to your project file (e.g., .csproj):


```xml
<Content Include="$(UserProfile)\.nuget\packages\bluetoothbumble\1.1.0\contentFiles\any\net8.0\device1.json" Link="device1.json">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    <Pack>true</Pack>
    <PackagePath>\</PackagePath>
</Content>
<Content Include="$(UserProfile)\.nuget\packages\bluetoothbumble\1.1.0\contentFiles\any\net8.0\BluetoothBumble.py" Link="BluetoothBumble.py">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
	<Pack>true</Pack>
	<PackagePath>\</PackagePath>
</Content>
```

These entries ensure that the device1.json and BluetoothBumble.py files are included in your project and copied to the output directory during the build process.

That's it. Sync the project and now you should be able to access Tap2iD Windows SDK APIs.

**Important:** If you plan to create and distribute your own installation package for your application, please ensure that the [Tap2IdWinSdkSetup](https://credenceid.box.com/s/7qhrnwee8m0c3vlgs7sphn0einh1tld2) is installed prior to deploying your app.
This step is critical, as it ensures that all necessary dependencies are properly installed. Omitting this installation may result in application malfunction or limited functionality.



