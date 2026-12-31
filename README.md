# AI Health Predictor

## Phone verification setup

Sign-up now sends an SMS verification code using Firebase Phone Authentication. Configure the Firebase web app settings near the top of `script.js` (`apiKey`, `authDomain`, `projectId`, and `appId`) before using the flow; do not put service-account credentials in this frontend.

In Firebase Console, enable **Authentication → Phone**, add the site’s domain under authorized domains, and configure the project’s SMS settings. The signup form accepts 10-digit Indian mobile numbers and sends the code to `+91` numbers. Serve the app from localhost or HTTPS; opening `index.html` as a `file://` URL is not supported for Firebase phone auth because reCAPTCHA and authorized-domain checks require a web origin.

Sign-in continues to use the existing password flow; OTP is required to verify a phone number when creating a new account.

Open `index.html` from a local web server or the deployed HTTPS site.

