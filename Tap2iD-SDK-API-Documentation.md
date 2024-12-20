### Introduction
The Tap2iD SDK is based on the ISO/IEC 18013-5:2021 standard which establishes an interoperable digital representation for mobile based credentials such as mobile drivers licenses (mDL)

### Public APIs for SDK

#### Step 1: SDK Initialization 
 * Initializes the Tap2iD SDK with the provided configuration
 * @param config The SDK configuration specifying initialization parameters
 

Task<Tap2iDResultError> InitTap2iDAsync(CoreSdkConfig coreSdkConfig)

| Parameter               | Description   |
| ----------------------  | ------------- |
| config                  | class CoreSdkConfig (val apiKey: String)|


#### Step 2: Verify MDoc
 * Function to verify Mdoc using the provided engagement configuration
 * @param MdocConfig Configuration object that encapsulates settings for engagement features, such as QR code and NFC configurations
 * @param State listener to provide updates for success and failure of each stage of mDL

 Task<Tap2iDResult> VerifyMdocAsync(MdocConfig mdocConfig, DelegateVerifyState State);

<br>

| Parameter                    | Description   |
| ---------------------------  | ------------- |
| mdocConfig| class MdocConfig( <br>  string DeviceEngagementString = "", <br>  DeviceEngagementMode EngagementMode { get; set; } = DeviceEngagementMode.Ble, <br> ) |
| State| OnVerifyState onVerifyState |