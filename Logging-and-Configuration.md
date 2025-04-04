# Logging and Configuration

## Log File Generation

A log file will be generated when calling the `VerifyMdocFactory.CreateVerifyMdoc(true)` method with the `debug` parameter set to `true`. The log file will be available in the following location:

- **Path:** `C:\Users\My Documents\Tap2ID`
- **File Name:** `Tap2IdLogyyyyMMdd.txt`

## Configuration File

In the same folder, a configuration file is available with the following structure:

```json
{
    "Transport": "usb:1"
}
```


This configuration file describes which port is used for the BLE dongle. This parameter and file are automatically generated when using the Tap2idSDKInstaller.


## Certificate Storage

A folder is created where the operating system stores the certificates downloaded from VwC (Verify with Credence backend). The certificates are stored in the following location:

 C:\Users\\#userName#\AppData\Roaming\Tap2Id

