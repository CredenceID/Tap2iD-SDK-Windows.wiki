## Prerequisites

- **Visual Studio**: 2022 (https://visualstudio.microsoft.com/downloads/)
- **Minimum Framework**** : Net8.0
- **Minimum OS Version** : Windows 11

### Step 1: Add setting xml file in Maven Local repository

Add the Nexus repository to the settings.xml file of your maven local repository.

You can create it if it does not exist, you will need to add it in Users\<User>\.m2\settings.xml

settings.xml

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

### Step 2: 

Launch a new or existing windows application in which Windows SDK needs to be integrated

Right Click on the project and select "Manage NuGet Packages"

![1](https://github.com/user-attachments/assets/912701f5-bcf6-4bf2-9dc5-3e2e5e9308da)

Click on the Settings option

<img width="1062" alt="Screenshot 2025-05-19 at 11 41 51 PM" src="https://github.com/user-attachments/assets/ab9bce44-e87b-4c81-8e34-0a745000eeaa" />

Click on "+" button

<img width="630" alt="Screenshot 2025-05-19 at 11 42 56 PM" src="https://github.com/user-attachments/assets/a9e05231-b4d2-40dc-8fc6-ab3c8994e329" />

### Step 2 : Configure Nexus Repository in Visual Studio

Configure the NuGet package source in your project adding the path https://nexus.credenceid.com/repository/tap2id-sdk-nuget/ : 

![image](https://github.com/user-attachments/assets/1512d034-026a-47a7-b227-65f4ce9dca35)

### Step 3: Add the Tap2iD SDK Dependency

Add the nuget package in reference of your project
 - Tap2iDSdk.x.x.x.nupkg

The following package should automatically be downloaded:
 - BluetoothWinUI.x.x.x.nupkg
 - BluetoothBumble.x.x.x.nupkg
 - Tap2idBluetoothCommon.x.x.x.nupkg
 - Logging.x.x.x.nupkg


That's it. Sync the project and now you should be able to access Tap2iD Windows SDK APIs.
