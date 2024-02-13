# Integration Guide for QR Payment Intent

1. [What is QR Payment Intent?](https://github.com/paycashless/qpi-integration-guides/wiki#what)
2. [Creating a QR Payment Intent](https://github.com/paycashless/qpi-integration-guides/wiki#create)
3. [Handoff method](https://github.com/paycashless/qpi-integration-guides/wiki#handoff-method)
4. [Capture method](https://github.com/paycashless/qpi-integration-guides/wiki#capture-method)

## <a name="what"></a> What is QR Payment Intent?
The QR Payment Intent is a framework that defines how issuers, acquirers, PSPs and Other financial institutions can securely communicate the intention and complete an instant payment using an encoded QR code.<br>
The journey starts from the merchant acquirer generating a QR code following the QPI framework, and displaying it to a customer. A customer can decide to scan using native camera app, or scan from within their bank application. Scanning from their native camera app displays a page for them to select their bank from a list, after a successful selection they will be redirected to their bank app (handoff).
The issuer needs to decode the QR code payload and display the merchant details and other transaction details to the customer. This can be easily achieved using the QPI libraries or following the QPI framework.<br>
After a user confirms the details and inputs an amount (if not present in the payload), the issuer then request for authorisation from the customer using existing authorisation method the customer has with the bank. Once authorised successfully you can process the funds transfer to the merchant and send a confirmation message to the PayCashless API. All transfer details are contained in the data objects.

## <a name="create"></a> Creating a PayCashless QR
To create a PayCashless QR you need to register on the PayCashless platform as a merchant acquirer and obtain a secret key, then proceed with the following steps:
1. Make a request to the create token endpoint to tokenise your QR payload
2. Use the QPI library to encode the token obtained from above request along with other required data objects 
3. Attach the encoded data objects to the `qr` search param in this url https://checkout.paycashless.com?qr={encoded_data_objects}&referer={issuer_referer_key}

## Handoff method
As an issuer, to successfully handle a QR Payment Intent handoff on your mobile app you need to register on the PayCashless platform and obtain a public key, select a URL scheme for your app eg. for a bank called "mainbanc" the scheme can be `mainbanc://`, make sure the scheme is also configured properly on your application. After a successful registration your bank will be listed on the PayCashless checkout page and your app users will be redirected whenever they want to complete a payment using a link like this:<br> 
`mainbanc://checkout.paycashless.com?qr={encoded_data_objects}&signature={signed_payload}`<br>
Whenever there is an intent handoff your code logic will need to verify the `signature` parameter from the URL using public key obtained from the PayCashless platform, if verified successfully you can then decode the `qr` parameter using one of the provided libraries.
[Learn more](https://github.com/paycashless/qpi-integration-guides/wiki/for-issuers)

## Capture method
To capture a QR Payment Intent directly from within your bank app all you need to do is to provide the functionality for customers to scan directly from with your bank app, once you scan a QR Payment Intent code it return a link you can use one of the PayCashless libraries to decode the `qr` parameter from the link and display the merchant information and other data objects to the customer.
[Learn more](https://github.com/paycashless/qpi-integration-guides/wiki/for-issuers)