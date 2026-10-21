## Prerequisites

- **Visual Studio**: 2022 (https://visualstudio.microsoft.com/downloads/)
- **Minimum Framework** : Net8.0
- **Minimum OS Version** : Windows 11
- **Please ensure the PC is connected to Wi-Fi with active internet access.**
- **Make sure the network is not restricted by a firewall that could block downloads or installation processes.**
- **Once the Visual Studio is launched for first time select the following options and install. **
<img width="1903" height="960" alt="image (1)" src="https://github.com/user-attachments/assets/c0f9b777-6312-4a2a-bb13-4e8a3354e060" />

- **To ensure reliable Bluetooth connectivity and optimal range, we recommend using a Bluetooth dongle.**

These are the Bluetooth dongles recommended and tested by Credence ID. They have been verified for compatibility and performance with our solutions. [Mini BT540](https://www.amazon.com/dp/B0DJJKV11H?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1) [Mini BT542](https://www.amazon.com/dp/B0DDLCH651?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)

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


That's it. Sync the project and now you should be able to access Tap2iD Windows SDK APIs.

**Important:** If you plan to create and distribute your own installation package for your application, please ensure that the [Tap2IdWinSdkSetup](https://credenceid.box.com/s/cm2msvj7ridi80mn5z5xy7jik7y295p3) is installed prior to deploying your app.
This step is critical, as it ensures that all necessary dependencies are properly installed. Omitting this installation may result in application malfunction or limited functionality.




### SDK APIs (mDoc + PDF417)

Once integrated, see **[Using the SDK](https://github.com/CredenceID/Tap2iD-SDK-Windows/wiki/Tap2iD-SDK-API-Documentation)** for the API reference. From version **2.2.0**, the SDK adds **PDF417 driver's-license barcode verification** (`VerifyPdf417Async`) alongside mDoc verification — including document-expiry attestation and CA / NY / VA cryptographic authenticity checks.

### Windows SDK projection version (NETSDK1148)

From version **2.3.0** the SDK targets `net8.0-windows10.0.22000.0` and requires **Windows 11 (build 22000) or later**; Windows 10 is no longer supported. Set an explicit `WindowsSdkPackageVersion` in your app's `.csproj` so the reference resolves on the .NET 8 SDK, and set your package's minimum version to `10.0.22000.0`:

```xml
<PropertyGroup>
  <TargetFramework>net8.0-windows10.0.22000.0</TargetFramework>
  <WindowsSdkPackageVersion>10.0.22000.57</WindowsSdkPackageVersion>
</PropertyGroup>
```

If you see **NETSDK1148** — *"a referenced assembly was compiled using a newer version of Microsoft.Windows.SDK.NET.dll"* — this pin resolves it (alternatively, update to a newer .NET SDK).

### Package dependencies (v2.3.0)

Installing **`Tap2iDSdk 2.3.0`** pulls the following packages automatically:

| Package | Version |
|---|---|
| **Tap2iDSdk** (install this) | **2.3.0** |
| Tap2iDBluetoothCommon | 1.4.0 |
| BluetoothBumble | 1.2.3 |
| BluetoothESP32 | 1.1.1 |
| BluetoothWinUI | 1.3.0 |
| BluetoothP35 | 1.0.1 |
| Logging | 1.3.0 |

`Tap2iDSdk.HidAtom 1.1.0` is a separate, optional add-on (only if you use an Access-IS ATOM / ATOM3K reader; the ATOM3K requires ADRS 6.0.0.4 or later) and is **not** pulled in by `Tap2iDSdk`. The PDF417 classifier is **statically linked** into the SDK, so it is **not** a NuGet dependency you need to restore.

```mermaid
graph TD
  SDK["Tap2iDSdk 2.3.0"]

  subgraph credence["Credence ID packages"]
    Common["Tap2iDBluetoothCommon 1.4.0"]
    Bumble["BluetoothBumble 1.2.3"]
    ESP32["BluetoothESP32 1.1.1"]
    WinUI["BluetoothWinUI 1.3.0"]
    P35["BluetoothP35 1.0.1"]
    Logging["Logging 1.3.0"]
  end

  subgraph thirdparty["Third-party"]
    IKVM["IKVM.Maven.Sdk 1.8.2"]
    JSON["Newtonsoft.Json 13.0.3"]
    PCSC1["PCSC.Iso7816 7.0.0"]
    PCSC2["PCSC.Reactive 7.0.0"]
    MGMT["System.Management 9.0.0-preview"]
    HTTP["System.Net.Http.Json 8.0.0"]
  end

  SDK --> Common
  SDK --> Bumble
  SDK --> ESP32
  SDK --> WinUI
  SDK --> P35
  SDK --> Logging
  SDK --> IKVM
  SDK --> JSON
  SDK --> PCSC1
  SDK --> PCSC2
  SDK --> MGMT
  SDK --> HTTP

  Classifier["CredenceID.Classifier 3.0.0 — statically linked, not a NuGet dependency"]
  SDK -. embedded .-> Classifier
  HidAtom["Tap2iDSdk.HidAtom 1.0.0 — optional add-on, not pulled by Tap2iDSdk"]
```
