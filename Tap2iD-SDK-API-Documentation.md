### Introduction
The Tap2iD SDK is based on the ISO/IEC 18013-5:2021 standard which establishes an interoperable digital representation for mobile based credentials such as mobile drivers licenses (mDL)

### Public APIs for SDK


#### Step 1: SDK Initialization 

```cs

/// <summary>
/// Initializes the SDK with the given configuration.
/// </summary>
/// <param name="coreSdkConfig">The configuration object containing api key and necessary parameters to initialize the SDK</param>
/// <param name="sdkInitlistener">This listener object to listen for the results of the Tap2iD SDK initialization process.</param>
public void InitSdk(CoreSdkConfig coreSdkConfig, InitSdkResultListener sdkInitlistener);

```



```cs
public class CoreSdkConfig
{
    // Api Key needed for authentication
    public string ApiKey { get; set; } = "";
}

/// <summary>
///  A delegate that is invoked when the SDK initialization is successful. 
///  The delegate receives an SdkInitializationResult object as a parameter, 
///  providing information about the initialization result.
/// </summary>
public delegate void OnInitializationSuccess(SdkInitializationResult result);

/// <summary>
///  A delegate that is invoked when the SDK initialization fails. 
///  The delegate receives a Tap2iDResultError object as the first parameter, 
///  representing the error that occurred, and a string as the second parameter, 
///  containing a more detailed error message.
/// </summary>
public delegate void OnInitializationFailure(Tap2iDResultError error, string ErrorMessage);

/// <summary>
///  This class is used to listen for the results of the Tap2iD SDK initialization process.
/// </summary>
public class InitSdkResultListener
{
    public OnInitializationSuccess? OnInitializationSuccess { get; set; }
    public OnInitializationFailure? OnInitializationFailure { get; set; }

}
```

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