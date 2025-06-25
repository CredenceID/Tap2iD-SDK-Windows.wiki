# Prerequisites

1. Before proceeding with the installation of the SDK and MSIX application, ensure that **Developer Mode** is enabled on your Windows machine. This is required to allow sideloading and debugging of applications.
2. To ensure reliable Bluetooth connectivity and optimal range, we recommend using a Bluetooth dongle.
These are the Bluetooth dongles recommended and tested by Credence ID. They have been verified for compatibility and performance with our solutions. [Mini BT540](https://www.amazon.com/dp/B0DJJKV11H?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1) [Mini BT542](https://www.amazon.com/dp/B0DDLCH651?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)

## 🧰 Enable Developer Mode

### On Windows 10

1. **Open Settings**:
   - Press `Win + I` or click the **Start** menu and select **Settings**.

2. **Go to Update & Security**:
   - Click on **Update & Security**.

3. **Open For Developers**:
   - In the left pane, click **For developers**.

4. **Enable Developer Mode**:
   - Under "Use developer features", select **Developer mode**.
   - Click **Yes** when prompted to confirm.

### On Windows 11

1. **Open Settings**:
   - Press `Win + I` or click **Start > Settings**.

2. **Navigate to Privacy & Security**:
   - In the left menu, click **Privacy & security**.

3. **Select For Developers**:
   - Scroll down and click **For developers** under the "Security" section.

4. **Turn on Developer Mode**:
   - Toggle the **Developer Mode** switch to **On**.
   - Confirm when prompted.

> ⚠️ Enabling Developer Mode allows your device to install apps from any source and is necessary for development and testing purposes.

---

# Installation


1. **Connect Your Dongle via Bluetooth**
   - Ensure your Bluetooth dongle is properly connected to your computer.

These are the Bluetooth dongles recommended and tested by Credence ID. 
They have been verified for compatibility and performance with our solutions.
To ensure reliable connectivity and optimal range.
[Mini BT540](https://www.amazon.com/dp/B0DJJKV11H?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)
[Mini BT542](https://www.amazon.com/dp/B0DDLCH651?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)


2. **Download the Tap2IdWinSDK Installer**
[Tap2iD-Installer](https://credenceid.box.com/s/lftghcrdv1nhq9ehmktqwhwcnmo0tv2r)

3. **Launch the Tap2IdWinSDK Installer**
   - Double click on the installer to begin the installation process.
   - Click on "More info"
    
<img width="845" alt="2" src="https://github.com/user-attachments/assets/15d7983b-9169-45cf-897b-6110337d366f" />

  - Click on "Run anyway" and "Yes"
<img width="709" alt="3" src="https://github.com/user-attachments/assets/38e39e95-015e-4a9f-88b9-165572567cdb" />

  -  Do not change the file location and  Click on "Next" button
<img width="728" alt="5" src="https://github.com/user-attachments/assets/3f3d15c3-4487-43d7-a144-ef725d9a558e" />

  - Click on "Install"

<img width="738" alt="6" src="https://github.com/user-attachments/assets/f62215a5-1453-4496-ba30-9f8e3886681f" />

<img width="732" alt="7" src="https://github.com/user-attachments/assets/ab9f50d1-8be5-491f-99c3-64bc77073799" />

  - Wait till Python installation is complete

<img width="885" alt="8" src="https://github.com/user-attachments/assets/6563dd63-65c3-4aae-8486-5e7defbf01fc" />


3. **Select Bluetooth Device for MDL Transaction**
   - When prompted, choose the Bluetooth device you want to use for the MDL transaction. Enter `1` and press **Enter**.

   ![Device Selection](https://github.com/user-attachments/assets/f2cda442-6853-4b60-88b0-261b0f332d2a)
<img width="749" alt="13" src="https://github.com/user-attachments/assets/247a8ae1-2a98-40a8-b00f-43a24bae396d" />



4. **Complete Installation**
   - The installer will proceed with the installation of the necessary drivers and the `Tap2IDSample` application. The application should start automatically once the installation is complete.

   ![Installation Completion](https://github.com/user-attachments/assets/1e888ce4-f97e-40bf-a499-bed39b0e06d8)

5. **Troubleshooting**
   - If prompted, install .NET to proceed.
   - If you encounter any errors during the installation process, please contact **Credence ID support** and provide them with the log file `Tap2ID.log`, which is located in `C:\Program Files (x86)\Tap2IdWinSDKInstaller`.

Connect Your Dongle via Bluetooth
Ensure your Bluetooth dongle is properly connected to your computer.
These are the Bluetooth dongles recommended and tested by Credence ID. They have been verified for compatibility and performance with our solutions. To ensure reliable connectivity and optimal range. [Mini BT540](https://www.amazon.com/dp/B0DJJKV11H?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1) [Mini BT542](https://www.amazon.com/dp/B0DDLCH651?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)