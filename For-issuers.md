1. [URL scheme configuration for deep linking](#url-scheme-config)
    * [Verifiable deep links](#verifiable-deep-links)
       * [React native verifiable deep links](#react-native-verifiable)
       * [Ionic verifiable deep links](#ionic-verifiable)
       * [Kotlin verifiable deep links](#kotlin-verifiable)
       * [Swift verifiable deep links](#swift-verifiable)
    * [Non-verifiable deep links](#non-verifiable-deep-links)
       * [React native non-verifiable deep links](#react-native-non-verifiable)
       * [Ionic non-verifiable deep links](#ionic-non-verifiable)
       * [Kotlin non-verifiable deep links](#kotlin-non-verifiable)
       * [Swift non-verifiable deep links](#swift-non-verifiable)
2. [Completing the Handoff](#the-handoff)
    * [Verify signature hash](#verify-signature)
    * [Decode payload](#decode-payload)
    * [Display transaction details](#display-transaction-details)

For financial institutions acting as the consumer's primary bank, commonly referred to as issuers, facilitating the utilisation of QR Payment Intent (QPI) requires the configuration of their mobile banking application. This enables customers to seamlessly conduct QPI payments through the app using deep linking and in-app QR capture functionalities. 

# <a name="url-scheme-config"></a> URL Scheme configuration for deep linking
There are two types of deep linking the verifiable link which uses the https:// scheme then the non-verifiable one which uses a custom scheme eg. mainbanc://. As best practice it is required you implement both for enhanced security and versatility.

## <a name="verifiable-deep-links"></a> Verifiable deep links
To implement the verifiable deep link make sure you are profiled on the PayCashless platform, this will allow your app to be associated with the domain and verify your apps url intents.
To get you android app associated with the PayCashless domain you need to provide the following:

* `package_name`: the application ID declared in the `build.gradle` file 
* `sha256_certs_fingerprints`: The SHA256 fingerprints of your app’s signing certificate. You can use the following command to generate the fingerprint via the Java keytool:
```bash
keytool -list -v -keystore my-release-key.keystore
```

While for ios you only need to provide your appID which is a combination of you team ID (or Apple app prefix) and the bundle identifier eg. **3XXXXX9M83.io.mainbanc.banking** **3XXXXX9M83** is the team ID and **io.mainbanc.banking** is the bundle ID.<br>
After your app is associated with the PayCashless domain there are couple of code configuration to be done on your app code depending on the platform or framework used. We have provided guide for each platform and framework below:

### <a name="react-native-verifiable"></a> React native verifiable deep links
1. Add associated domain entitlement to your app<br>
To set up the entitlement in your app, open the target’s Signing & Capabilities tab in Xcode and add the Associated Domains capability. Use the format below

```
applinks:checkout.paycashless.io
```

2. Update Info.plist<br>
open your Info.plist and add the following configuration

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
<key>com.apple.developer.associated-domains</key>
<array>
    <string>applinks:checkout.paycashless.io</string>
</array>
```

3. Installing dependencies<br>
Install the `react-native-linking` package

```bash
npm install @react-native-community/linking
```

4. Configure **AndroidManifest.xml**<br>
Open **android/app/src/main/AndroidManifest.xml** and add the following intent filter:

```xml
<application>
  <activity android:name=”MainActivity”>
    <intent-filter android:autoVerify="true">
      <action android:name="android.intent.action.VIEW" />
      <category android:name="android.intent.category.DEFAULT" />
      <category android:name="android.intent.category.BROWSABLE" />
      <data android:scheme="https" />
      <data android:host="checkout.paycashless.io" />
    </intent-filter>
  </activity>
</application>
```

5. Handle the deep link in your code<br>
Use the `Linking` api in your react native component

```jsx
import { useEffect } from 'react';
import { Linking } from '@react-native-community/linking';

function App() {
  useEffect(() => {
    DeepLinking.addScheme('https://checkout.paycashless.io/');
    DeepLinking.addRoute('/', (response) => {
      // complete handoff here
      console.log('Received deep link:', response.url);
    });

    DeepLinking.getInitialURL().then((url) => {
      if (url) {
        // Handle the initial deep link when the app is launched
        console.log('Received initial deep link:', url);
      }
    });

    return () => {
      DeepLinking.removeRoute('/');
    };
  }, []);

  return(
    // app UI here
  );
}

export default App;
```

### <a name="ionic-verifiable"></a> Ionic verifiable deep links
1. Configure associated domains<br>
Open you **config.xml** in the root of your ionic project add the following lines within the `<widget>` element

```xml
<widget ...>
  ...
  <platform name="ios">
    <edit-config file="*-Info.plist" mode="merge" target="NSAppTransportSecurity">
      <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
      </dict>
    </edit-config>
    <config-file parent="com.apple.developer.associated-domains" target="*-Info.plist">
      <array>
        <string>applinks:checkout.paycashless.io</string>
      </array>
    </config-file>
  </platform>
  <platform name="android">
    <allow-navigation href="https://checkout.paycashless.io" />
  </platform>
</widget>
```

2. handle link navigation in your ionic app<br>
Open **src/app/services/link-handler.service.ts** and handle navigation

```ts
@Injectable({
  providedIn: 'root'
})
export class LinkHandlerService {
  constructor(private router: Router, private platform: Platform) {
    this.handleDeepLink();
  }

  private handleDeepLink() {
    this.platform.ready().then(() => {
      // Universal Links (iOS)
      if (this.platform.is('ios')) {
        (window as any).handleOpenURL = (url: string) => {
          // complete handoff here
        };
      }

      // App Links (Android)
      if (this.platform.is('android')) {
        document.addEventListener('deviceready', () => {
          (window as any).UniversalLinks.subscribe('handleOpenURL', (event: any) => {
            // complete handoff here
          });
        });
      }
    });
  }
}
```

### <a name="kotlin-verifiable"></a> Kotlin verifiable deep links<br>
1. Declare intent filters in `AndroidManifest.xml`:

```xml
<application>
  <activity android:name=”MainActivity”>
    <intent-filter android:autoVerify="true">
      <action android:name="android.intent.action.VIEW" />
      <category android:name="android.intent.category.DEFAULT" />
      <category android:name="android.intent.category.BROWSABLE" />
      <data android:scheme="https" />
      <data android:host="checkout.paycashless.io" />
    </intent-filter>
  </activity>
</application>
```

2. Handle deep links in code

```kotlin
// In your activity
class MainActivity : AppCompatActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
      setContentView(R.layout.activity_main)

      val intentData: Uri? = intent.data
      intentData?.let {
        // complete handoff here
        Log.d("DeepLink", "Received deep link: $it")
      }
  }
}
```

### <a name="swift-verifiable"></a> Swift verifiable deep links<br>
1. Add associated domain entitlement to your app<br>
To set up the entitlement in your app, open the target’s Signing & Capabilities tab in Xcode and add the Associated Domains capability. Use the format below
```
applinks:checkout.paycashless.io
```

2. Handle Deep Links in `AppDelegate.swift`:
```swift
func application(_ application: UIApplication,
    continue userActivity: NSUserActivity,
    restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool
{
    // complete handoff here
    print("URL = \(userActivity.webpageURL)")
}
```

## Non-verifiable deep links
Ensure you replace "mainbanc" with you scheme name in the examples below. It's supposed to be a sample name for a faux bank.

### <a name="react-native-non-verifiable"></a> React native non-verifiable deep links
1. Update **Info.plist** file<br>
navigate to the ios directory in your react native project and locate the Info.plist file, add the following configuration to the file

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLName</key>
    <string></string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>mainbanc</string>
    </array>
  </dict>
</array>

```

2. Installing dependencies<br>
Install the `react-native-linking` package
```bash
npm install @react-native-community/linking
```

3. Configure **AndroidManifest.xml**<br>
Open android/app/src/main/AndroidManifest.xml and add the following intent filter:
```xml
<application>
  <activity android:name=”MainActivity”>
    <intent-filter>
      <action android:name="android.intent.action.VIEW" />
      <category android:name="android.intent.category.BROWSABLE" />
      <data android:scheme="mainbanc" />
      <data android:host="checkout.paycashless.io" />
    </intent-filter>
  </activity>
</application>
```

4. Handle the deep link in your code<br>
Use the `Linking` api in your react native component

```jsx
import { useEffect } from 'react';
import { Linking } from '@react-native-community/linking';

function App() {
  useEffect(() => {
    DeepLinking.addScheme('mainbanc://');
    DeepLinking.addRoute('/', (response) => {
      // complete handoff here
      console.log('Received deep link:', response.url);
    });

    DeepLinking.getInitialURL().then((url) => {
      if (url) {
        // Handle the initial deep link when the app is launched
        console.log('Received initial deep link:', url);
      }
    });

    return () => {
      DeepLinking.removeRoute('/path');
    };
  }, []);

  return (); // UI here
}

export default App;
```

### <a name="ionic-non-verifiable"></a> Ionic non-verifiable deep links
1. Install Cordova plugins<br>
Install the Cordova plugins for handling deep linking
```bash
ionic cordova plugin add cordova-plugin-customurlscheme --variable URL_SCHEME=mainbanc
npm install @ionic-native/deeplinks
```

2. Update the cordova config<br>
open **config.xml** and add the following lines;

```xml
<platform name="android">
  <config-file parent="/manifest/application" target="AndroidManifest.xml">
    <activity android:exported="true">
      <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="mainbanc" /> <!-- Replace with your custom scheme -->
      </intent-filter>
    </activity>
  </config-file>
</platform>
<platform name="ios">
  <config-file parent="CFBundleURLTypes" target="*-Info.plist">
    <array>
      <dict>
        <key>CFBundleURLName</key>
        <string></string>
        <key>CFBundleURLSchemes</key>
        <array>
          <string>mainbanc</string> <!-- Replace with your custom scheme -->
        </array>
      </dict>
    </array>
  </config-file>
</platform>
```

3. Configure Ionic deep links <br>
Open **src/app/app.module.ts** and configure handling DeepLink

```ts
import { Deeplinks } from '@ionic-native/deeplinks/ngx';

constructor(private deeplinks: Deeplinks) {
  this.deeplinks.route({}).subscribe(match => {
    // complete handoff here
    console.log('Received deep link:', match.$link.url);
  });
}
```

### <a name="kotlin-non-verifiable"></a> Kotlin non-verifiable deep links
1. Declare intent filters in `AndroidManifest.xml`:

```xml
<application>
  <activity android:name=”MainActivity”>
    <intent-filter>
      <action android:name="android.intent.action.VIEW" />
      <category android:name="android.intent.category.BROWSABLE" />
      <data android:scheme="mainbanc" />
      <data android:host="checkout.paycashless.io" />
    </intent-filter>
  </activity>
</application>
```

2. Handle deep links in code
```kotlin
// In your activity
class MainActivity : AppCompatActivity() {
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
      setContentView(R.layout.activity_main)

      val intentData: Uri? = intent.data
      intentData?.let {
        // complete handoff here
        Log.d("DeepLink", "Received deep link: $it")
      }
  }
}
```

### <a name="swift-non-verifiable"></a> swift non-verifiable deep links
1. Register your scheme in Xcode from the Info tab of your project settings. Update the URL Types section to declare all of the URL schemes your app supports, as shown in the following illustration.
![image](https://github.com/paycashless/qpi-integration-guides/assets/70570208/709616c4-9cbb-47b4-9614-b346b8c243c4)

2. Handle Deep Links in `AppDelegate.swift`:
```swift
func application(_ application: UIApplication,
                 open url: URL,
                 options: [UIApplicationOpenURLOptionsKey : Any] = [:] ) -> Bool {
    // complete handoff here
    print("URL = \(url)")
}
```

# <a name="the-handoff"></a> Completing the Handoff
Once a customer has been successfully navigated from the PayCashless checkout to your app you'll need to complete the handoff securely using the following steps in your logic.

## <a name="verify-signature"></a> Verify signature hash
The url will always contain 2 parameters `qr` and `signature_hash` like this <br>
> mainbanc://checkout.paycashless.com?qr={...}&signature_hash={...} 


you're to verify the signature hash using the public key issued to you on the PayCashless platform. Check the code below for sample verification;

```ts
import crypto from 'crypto';
import { getParamsFromUrl } from './utils'; 

function verifySignature(url: string) {
  const publicKey = "..."; // this can be fetched from keychain or your server
  const { qr, signature } = getParamsFromUrl(url);
  const verifier = crypto.createVerify('SHA256');
  verifier.write(qr);
  verifier.end();

  const isSignatureValid = verifier.verify(publicKey, signature, 'base64');
  if (isSignatureValid) {
    console.log('Signature is valid.');
  } else {
    console.log('Signature is invalid.');
  }
}
```

## <a name="decode-payload"></a> Decode payload
If the signature is verified and valid you can proceed to decode the payload and extract the merchant details and other payment details. Check the code below;

```ts
import { QrPaymentIntent } from '@paycashless/qpi.js';
import { getParamsFromUrl } from './utils'; 

function decodePayload(url: string) {
  const { qr } = getParamsFromUrl(url);
  const qpi = new QrPaymentIntent();
  const payload = qpi.decode(qr);
  console.log(payload.merchantAccount)
}
```

## <a name="display-transaction-details"></a> Display transaction details
This is the final step before customer authorises the transaction. It is advised you do a name resolution on the merchant account number before displaying the details. Some of the required details to display are merchant name, merchant account name, amount (if present), merchant  city, currency and narration.
check the image below for design inspiration using apple pay.

<img width="312" alt="Screenshot 2023-12-16 at 19 33 59" src="https://github.com/paycashless/qpi-integration-guides/assets/70570208/a4b0eb3b-18ae-4044-b03f-cb92e352e65c">