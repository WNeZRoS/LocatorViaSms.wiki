### Main function.
Main function of Locator via SMS is handle messages specified in app from phones specified in app to determine phone location and send it back by SMS. 

### Receive SMS. 
This required for main function. Locator via SMS not logs or sends received messages.

### Send SMS.
This required for main function. Locator via SMS sends only messages as answer for location request. Your mobile operator can charge for sending SMS.

### Access Location.
This required for main function. Locator via SMS can receive location based on network and GPS signals. This location sends in answer SMS to requester.

### Access WI-FI State.
Also, a location can be determined without turning on a location service. In this case app collects information about mobile network and wifi access points around phone, encodes it in simple way and sends as SMS answer. Received device must have internet connection to decode this message. After receive this answer you must have internet connection to decode this message.

### Read Contacts.
To provide better setup experience Locator via SMS can read contacts. This information used only in settings.