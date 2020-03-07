At the current state of development, the app is in a demo phase and shows a draft of the user interface for a GeoCalendar with a network of contacts

![](https://github.com/CremaLuca/geoCalendar/blob/demo/demo/screenshots/front%20page.PNG)

The branch hosting these features is `demo`

The app's layout is composed of a Drawer layout containing a toolbar, a drawer menu, a persistent bottom sheet and a GoogleMap fragment containing the main piece of the app: the events map.
The user can interact with the events with a single click that reveals the bottom sheet, it allows to see the event's description, to remove the said event, and trigger an action (currently not defined).

Actions currently available:
* Add/Remove a local user's event (the black custom marker)
* Interact with some fake network users' events (can be seen in casual locations of the US west coast), each user has a different colour.
* Interact with the persistent bottom sheet
* Open the device's navigation to an event's location (accessible when an event is on focus through the google button that will appear) 
* See the friends list (a list internal to the app, you can add contacts from a device's address book)

![](https://github.com/CremaLuca/geoCalendar/blob/demo/demo/screenshots/image.png)
![drawer](https://github.com/CremaLuca/geoCalendar/blob/demo/demo/screenshots/drawer.PNG)
![friends list](https://github.com/CremaLuca/geoCalendar/blob/demo/demo/screenshots/friends'%20list.PNG)
![](https://github.com/CremaLuca/geoCalendar/blob/demo/demo/screenshots/sheet.PNG)

In this phase, the application lacks:
* The network access (only some retrievers were missing, the front end was ready for it)
* A definite layout for the bottom sheet
* An event research using Google Places / event's description

To run the demo from android studio you need to define your own [google maps API key](https://developers.google.com/maps/documentation/android-sdk/get-api-key) (replace it in src/release/res/values/google_maps_api.xml) or ask for your device to gain access to our API key for development (you need to contact a developer and provide your machine's SHA-1 key)