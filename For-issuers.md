For financial institutions acting as the consumer's primary bank, commonly referred to as issuers, facilitating the utilisation of QR Payment Intent (QPI) requires the configuration of their mobile banking application. This enables customers to seamlessly conduct QPI payments through the app using deep linking and in-app QR capture functionalities. 

# URL Scheme configuration for deep linking
There are two types of deep linking the browsable link which uses http:// and https:// schemes then the non-browsable one which uses a custom scheme eg. mainbanc://. As best practice it is required you implement both for enhanced security and versatility.

## Browsable deep links
To implement the browsable deep link make sure you are profiled on the PayCashless platform, this will allow your app to be associated with the domain and verify your apps url intents.
To get you android app associated with the PayCashless domain you need to provide the following:

* `package_name`: the application ID declared in the `build.gradle` file 
* `sha256_certs_fingerprints`: The SHA256 fingerprints of your app’s signing certificate. You can use the following command to generate the fingerprint via the Java keytool:
```bash
keytool -list -v -keystore my-release-key.keystore
```

While for ios you only need to provide your appID which is a combination of you team ID (or Apple app prefix) and the bundle identifier eg. `3XXXXX9M83.io.mainbanc.banking` 3XXXXX9M83 is the team ID and io.mainbanc.banking is the bundle ID.<br>
After your app is associated with the PayCashless domain there are couple of code configuration to be done on your app code depending on the platform or framework used. We have provided guide for each platform and framework below:

### React native
1. Installing dependencies<
Install the `react-native-linking` package
```bash
npm install @react-native-community/linking
```

2. Configure AndroidManifest.xml
Open android/app/src/main/AndroidManifest.xml and add the following intent filter:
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

3. Handle the deep link in your code
Use the `Linking` api in your react native component
```jsx
import { useEffect } from 'react';
import { Linking } from '@react-native-community/linking';

function DeepLinkHandler() {
  useEffect(() => {
    const handleDeepLink = async (event) => {
      // complete handoff process here
      console.log('Received deep link:', event.url);
    };

    Linking.addEventListener('url', handleDeepLink);

    return () => {
      Linking.removeEventListener('url', handleDeepLink);
    };
  }, []);

  return null;
}

export default DeepLinkHandler;
```

# Completing the Handoff
## Verify signature hash
## Decode payload
## Display transaction details