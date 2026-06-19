# TreeHouse Twilio Approval Case

## Status

Successful application reference.

## Project Summary

TreeHouse App is a family photo sharing mobile application. The campaign is used exclusively to send one-time passcode SMS messages during account registration to verify a user's phone number.

## Campaign Description

TreeHouse App is a family photo sharing mobile application. This campaign is used exclusively to send one-time passcode (OTP) SMS messages during account registration to verify a user's phone number. Each OTP is dispatched only after the user has provided two distinct affirmative consents in the app:

1. The user ticks an SMS consent checkbox on the sign-up screen, which gates the Continue button.
2. The user ticks a second SMS consent checkbox on the Phone Verification screen, which gates the "Send verification code" button.

Exactly one SMS is sent per sign-up request. No marketing or promotional messages are sent.

## End-User Opt-In Flow

Users opt in inside the TreeHouse mobile app during account sign-up, with two distinct affirmative consents required before any SMS is sent.

1. On the sign-up screen, an unchecked checkbox below the phone number field reads:

   > By continuing, I agree to receive a one-time verification code via SMS from TreeHouse App, LLC at the phone number provided. Message and data rates may apply. Message frequency is one SMS per sign-up request. Reply STOP to opt out, HELP for help.

   This text links to the SMS Terms and SMS Privacy Policy. The Continue button is disabled by default and is only enabled after the user manually ticks this checkbox.

2. On the Phone Verification screen, immediately before any SMS is dispatched, a dedicated SMS Consent bottom sheet appears with a second checkbox:

   > I agree to receive a one-time SMS verification code from TreeHouse.

   The "Send verification code" button on this sheet is disabled by default and is only enabled after the user manually ticks this second checkbox. Only when the user taps the active "Send verification code" button is a single OTP SMS dispatched via Twilio.

Neither checkbox is pre-checked. Exactly one SMS is sent per sign-up request. No marketing or promotional messages are ever sent.

## Public Evidence

- Annotated screenshots of all seven steps of this flow, captured from a real iPhone device: <https://treehousefamilyapp.com/sms-cta-evidence.pdf>
- SMS Privacy Policy: <https://treehousefamilyapp.com/sms-privacy-policy>
- SMS Terms and Conditions: <https://treehousefamilyapp.com/sms-terms-and-conditions>
- Video recording: <https://drive.google.com/file/d/1Fl7HsqX5pWKYqHQUfjKo_CPRJymQCWdX/view>

## Campaign Details

| Field | Answer |
| --- | --- |
| Campaign terms and conditions | <https://treehousefamilyapp.com/sms-terms-and-conditions> |
| Campaign privacy policy | <https://treehousefamilyapp.com/sms-privacy-policy> |
| Messages contain phone numbers | No |
| Messages contain embedded links | No |
| Messages contain content related to direct lending or other loan arrangement | No |
| Messages contain age-gated content as defined by carrier and CTIA guidelines | No |

## Sample Messages

1. TreeHouse App: Your verification code is 84729. Code expires in 10 minutes. Do not share it. Reply STOP to opt out, HELP for help. Msg&data rates may apply.
2. TreeHouse App: Your sign-up verification code is 56382. Expires in 10 min. Do not share. Reply STOP to opt out, HELP for help. Msg&data rates may apply.
3. TreeHouse App: Use code 12938 to verify your phone number. Expires in 10 min. Reply STOP to opt out, HELP for help. Msg&data rates may apply.
4. TreeHouse App: Your one-time code is 74182. Expires in 10 minutes. Do not share with anyone. Reply STOP to opt out, HELP for help. Msg&data rates may apply.
5. TreeHouse App: Welcome! Your verification code is 36017. Expires in 10 min. Reply STOP to opt out, HELP for help. Msg&data rates may apply.

## Opt-In, Opt-Out, And Help

| Field | Value |
| --- | --- |
| Opt-in message | You are now opted in. Please message 'stop' to end subscription |
| Opt-in keywords | SUBSCRIBE, START |
| Opt-out message | You have successfully been unsubscribed. You will not receive any more messages from this number. Reply START to resubscribe. |
| Opt-out keywords | OPTOUT, CANCEL, END, QUIT, UNSUBSCRIBE, REVOKE, STOP, STOPALL |
| Help message | Reply STOP to unsubscribe. Msg&Data Rates May Apply. |
| Help keywords | HELP, INFO |

## Reusable Lessons

- The opt-in explanation is strongest when it names the exact screen, checkbox state, button behavior, and message trigger.
- Public screenshots and video evidence should show the full user flow, not just the final consent screen.
- OTP campaigns should be explicit that they are transactional only and do not include marketing.
- Sample messages should include brand name, verification code, expiration, STOP, HELP, and message/data rate language.
- Claims about frequency should be concrete, for example: one SMS per sign-up request.
