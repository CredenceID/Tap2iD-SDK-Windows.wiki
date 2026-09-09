### Introduction
The Tap2iD SDK is based on the ISO/IEC 18013-5:2021 standard which establishes an interoperable digital representation for mobile based credentials such as mobile drivers licenses (mDL)

### Public APIs for SDK


#### Step 1: SDK Initialization 

You need to initialize SDK before doing any mdoc verification.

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

After initialisation, you can call the VerifyMDocAsync method 

```cs
/// <summary>
/// Verifies the mDoc in a single-step process, handling engagement, connection, and data retrieval.
/// </summary>
/// <param name="mdocConfig">Configuration with engagement string and Engagement Mode</param>
/// <param name="State">State of the Mdoc verify process</param>
/// <returns> Tap2iDResult containing the error code and the Identity data.</returns>
public Task<Tap2iDResult> VerifyMdocAsync(MdocConfig mdocConfig, DelegateVerifyState State);
```
**Configuration & State Classes:**

```cs
public class MdocConfig
{
    public const int MinTimeout = 5;
    public const int MaxTimeout = 300;

    public const int DefaultNfcTimeout = 30;
    public const int DefaultBleConnectionTimeout = 10;
    public const int DefaultBleDataTimeout = 30;

    /// <summary>
    /// Gets or sets the device engagement string.
    /// This string is used for establishing a connection with the mDoc system.
    /// </summary>
    public string DeviceEngagementString { get; set; } = "";

    /// <summary>
    /// Gets or sets the device engagement mode.
    /// Specifies the mode of engagement, such as QR Code or NFC.
    /// </summary>
    public DeviceEngagementMode EngagementMode { get; set; } = DeviceEngagementMode.QrCode;

    /// <summary>
    /// Gets or sets the BLE (Bluetooth Low Energy) write option.Write or Write without response.
    /// </summary>
    public BleWriteOption BleWriteOption { get; set; } = BleWriteOption.Write;

    /// <summary>
    /// Gets or sets the reader authentication.
    /// </summary>
    public bool IsReaderAuthentication { get; set; } = false;

    /// <summary>
    /// Gets or sets a string to select a specific NFC reader by name.
    /// If null or empty, the first available reader is used.
    /// If set (e.g., "nfc"), the first reader whose name contains this string will be used.
    /// </summary>
    public string? NfcReaderNameFilter { get; set; } = null;

    /// <summary>
    /// Timeout for NFC engagement. 
    /// Default: 30s. Enforced Range: 5s - 300s.
    /// </summary>
    public int NfcDeviceEngagementTimeout { get; set; } = DefaultNfcTimeout;

    /// <summary>
    /// Timeout for establishing the Bluetooth connection (Scanning + Connecting).
    /// Default: 10s. Enforced Range: 5s - 300s.
    /// </summary>
    public int BleConnectionTimeout { get; set; } = DefaultBleConnectionTimeout;

    /// <summary>
    /// Timeout for the Data Transfer phase (Waiting for Consent + Receiving Data).
    /// This timer starts immediately AFTER the connection is established.
    /// Default: 30s. Enforced Range: 5s - 300s.
    /// </summary>
    public int BleConsentAndDataTransferTimeout { get; set; } = DefaultBleDataTimeout;
}

public delegate void OnVerifyState(VerifyState verifyState);

public class DelegateVerifyState
{
    public OnVerifyState? OnVerifyState { get; set; }
}

public enum VerifyState
{
    Unknown,
    DeviceEngagementStarted,
    DeviceEngagementEnded,
    DeviceConnectionStarted,
    DeviceConnectionEnded,
    UserConsentStarted,
    UserConsentEnded,
    DataTransferStarted,
    DataTransferEnded,
    DataValidationStarted,
    DataValidationEnded,
}
```

#### Step 3: Handling Results (Tap2iDResult)

The Tap2iDResult object contains the outcome of the transaction. The SDK supports multi-document transactions (e.g., receiving an mDL and a Photo ID simultaneously).

**Structure:**
```cs
public class Tap2iDResult
{
    // The global result of the transaction (e.g., OK, ERROR_CONNECTION, etc.)
    public Tap2iDResultError ResultError { get; set; }

    // A list of all documents retrieved and verified in this session.
    public List<VerifiedDocument> Documents { get; set; }

    // [Legacy] Flat identity object (Deprecated - prefer using Documents list)
    public CIdentity? Identity { get; set; }
}
```

**VerifiedDocument Structure:**

Each item in the Documents list represents a single credential.

```cs
public class VerifiedDocument
{
    // The document type (e.g., "org.iso.18013.5.1.mDL")
    public string DocType { get; set; }

    // Security verification results for this specific document
    public AuthenticationResult Authentication { get; set; }

    // The raw data organized by Namespace -> Attribute -> Value
    public List<NamespaceData> Namespaces { get; set; }
}
```

#### Step 4: Retrieving Data

The VerifiedDocument object contains a list of Namespaces. You must iterate through these namespaces and their items to retrieve the attribute values.

**Example: Extracting Data and Images**

```cs
foreach (var doc in result.Documents)
{
    Console.WriteLine($"Document Type: {doc.DocType}");

    // Iterate through all namespaces (e.g. "org.iso.18013.5.1")
    foreach (var ns in doc.Namespaces)
    {
        // Iterate through all data items in this namespace
        foreach (var item in ns.Items)
        {
            string key = item.Key;
            object value = item.Value;

            // 1. Handle Portrait (Returned as byte[])
            if (key.Equals("portrait", StringComparison.OrdinalIgnoreCase) && value is byte[] portraitBytes)
            {
                // vm.ProfileImage = await LoadImageAsync(portraitBytes);
                Console.WriteLine("Portrait found (Binary Data)");
                continue; 
            }

            // 2. Handle Signature (Returned as byte[])
            if (key.Equals("signature_usual_mark", StringComparison.OrdinalIgnoreCase) && value is byte[] sigBytes)
            {
                 // vm.SignatureImage = await LoadImageAsync(sigBytes);
                 Console.WriteLine("Signature found (Binary Data)");
                 continue;
            }

            // 3. Handle Text/Numeric Data
            Console.WriteLine($"{key}: {value}");
        }
    }
}
```

#### Step 5: Checking Security Status

Each document includes an AuthenticationResult object detailing the security checks performed.

```cs
var auth = doc.Authentication;

// 1. Check if the Issuer is Trusted (Root CA found in TrustStore)
bool isTrusted = auth.TrustAttributes.IsIssuerTrusted;

// 2. Check Cryptographic Integrity
bool deviceSigned = auth.SecurityChecks.IsDeviceSignedValid; // ECDSA/MAC verification
bool issuerSigned = auth.SecurityChecks.IsIssuerSignedValid; // MSO Signature verification

// 3. Check Data Integrity
bool digestsValid = auth.SecurityChecks.AreDigestsValid; // Hashes match MSO

// 4. Check Validity Period
var msoStatus = auth.MsoValidity.Status; // Valid, NotYetValid, Expired

// 5. Validation Errors (Detailed list of issues)
if (auth.ValidationErrors.Count > 0)
{
    foreach (var error in auth.ValidationErrors)
    {
        Console.WriteLine($"Error: {error.Message}");
    }
}

```

#### Step 6: Verify a PDF417 Barcode (Physical Driver's License)

In addition to mobile documents, the SDK verifies the **PDF417 barcode** on the back of a physical AAMVA driver's license / ID. Capture the raw barcode string — from a camera decode, an HID / keyboard-wedge scanner, or a dedicated barcode reader — and pass it to `VerifyPdf417Async`. An AAMVA payload starts with the compliance indicator `@`, which is a convenient way to route a scanned value to PDF417 vs. mDoc engagement.

```cs
/// <summary>
/// Verifies a PDF417 driver's-license barcode.
/// </summary>
/// <param name="request">Wraps the raw AAMVA PDF417 string.</param>
/// <returns>A Pdf417VerificationResult with the verdict, extracted fields, crypto status and attestations.</returns>
public Task<Pdf417VerificationResult> VerifyPdf417Async(Pdf417VerificationRequest request);

public record Pdf417VerificationRequest(string Pdf417Value);
```

**Result structure**

```cs
public record Pdf417VerificationResult(
    Pdf417Verdict Verdict,                          // Real | Fake | Suspicious | Error
    int ConfidenceLevel,                            // 0 - 100
    string? StateCode,                              // e.g. "CA"; null if unparseable
    IReadOnlyDictionary<string, object?> Fields,    // ISO mDL attribute names -> values
    IReadOnlyList<Pdf417ValidationError> Errors,    // Code + Message
    Pdf417CryptoResult Crypto,                      // cryptographic authenticity (CA / NY / VA)
    Pdf417Attestations Attestations                 // profile-driven attestations
);

public enum Pdf417Verdict { Real, Fake, Suspicious, Error }

public record Pdf417CryptoResult(
    string Authority,   // e.g. "CA_DMV", "NY_DMV", "VA_DMV"
    bool Checked,       // true when a signature check was evaluated
    bool Verified,      // true when the signature is valid (card cryptographically authentic)
    string? Detail
);

public record Pdf417ValidationError(int Code, string Message);   // codes below 5000 are warnings, not failures

public record Pdf417Attestations(
    bool DocumentExpired = false,        // true when the document's expiry date is strictly before today
    bool? AgeAttestationPassed = null    // holder meets the configured minimum age; null if not requested
);
```

**Example**

```cs
try
{
    var result = await verifier.VerifyPdf417Async(new Pdf417VerificationRequest(barcode));

    Console.WriteLine($"Verdict: {result.Verdict} ({result.ConfidenceLevel}%)  State: {result.StateCode}");

    // Cryptographic authenticity (supported issuing authorities: CA, NY, VA)
    if (result.Crypto.Checked)
        Console.WriteLine($"Crypto ({result.Crypto.Authority}): {(result.Crypto.Verified ? "VERIFIED" : "NOT verified")}");

    // Document-expiry attestation (evaluated when the active profile requests the expiry field)
    if (result.Attestations.DocumentExpired)
        Console.WriteLine("Document is EXPIRED");

    // Extracted fields (ISO mDL attribute names, e.g. family_name, given_name, birth_date, expiry_date)
    foreach (var field in result.Fields)
        Console.WriteLine($"{field.Key}: {field.Value}");

    // Errors / warnings (codes below 5000 are informational warnings, not failures)
    foreach (var err in result.Errors)
        Console.WriteLine($"[{err.Code}] {err.Message}");
}
catch (Pdf417ImplException ex)
{
    Console.WriteLine($"PDF417 error [{ex.Error}]: {ex.Message}");
}
```

**Notes**
- The verdict is independent of expiry: an authentic but expired card is still `Real`, with expiry surfaced via `Attestations.DocumentExpired`.
- `Verdict.Error` is returned for a blank / non-AAMVA payload, or when the SDK has not been initialized (`InitSdk`).
- The document-expiry attestation is evaluated only when the active profile requests the document's expiry field.
