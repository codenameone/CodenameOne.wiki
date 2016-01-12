=== SMS, Dial (Phone) & E-Mail

SMS calling and emailing seem unrelated yet they are all available in `Display` as a one line command specifically 
Display’s `sendSMS`, `sendMessage` & `dia`l all allow you to perform these common tasks usually by launching the 
native application that performs the task.

The email messaging API has an additional ability within the `Message` class in `sendMessageViaCloud`. This 
method allows you to use the Codename One cloud to send an email without end user interaction. This feature 
is available to pro users only since it makes use of the Codename One cloud:

[source,java]
----
Message m = new Message("<html><body>Check out <a href=\"http://www.codenameone.com/\">Codename One</a></body></html>");
m.setMimeType(Message.MIME_HTML);
 
// notice that we provide a plain text alternative as well in the send method
boolean success = m.sendMessageViaCloudSync("Codename One", "destination@domain.com", "Name Of User", "Message Subject", 
                            "Check out Codename One at http://www.codenameone.com/");
----

==== SMS Portability

Android, Blackberry & J2ME support sending SMS's in the background without showing the user anything. iOS & 
Windows Phone just don't have that ability, the best they can offer is to launch the native SMS app with your 
message already in that app.

The `sendSMS` API ignores that difference and simply works interactively on iOS/Windows Phone while sending 
in the background for the other platforms.

The `getSMSSupport` which will return one of the following options:

-    SMS_NOT_SUPPORTED - for desktop, tablet etc.
-    SMS_SEAMLESS - `sendSMS` will not show a UI and will just send in the background
-    SMS_INTERACTIVE - `sendSMS` will show an SMS sending UI
-    SMS_BOTH - `sendSMS` can support both seamless and interactive mode, this currently only works on Android

The `sendSMS` accepts an interactive argument: `sendSMS(String phoneNumber, String message, boolean interactive)`

The last argument will be ignored unless `SMS_BOTH` is returned from `getSMSSupport` at which point you 
would be able to choose one way or the other. The default behavior (when not using that flag) is the background 
sending which is the current behavior on Android.

=== Contacts API

The contacts API provides us with the means to query the phone’s addressbook, delete elements from it and 
create new entries into it. To get the platform specific list of contacts you can use 
`String[] contacts = ContactsManager.getAllContacts();` 

Notice that on some platforms this will prompt the user for permissions (specifically iOS) and the user might 
choose not to grant that permission. To detect whether this is the case you can invoke `isContactsPermissionGranted()` 
after invoking `getAllContacts()`. This can help you adapt your error message to the user.

Once you have a `Contact` you can use the `getContactById` method, however the default method is a bit slow 
if you want to pull a large batch of contacts. The solution for this is to only extract the data that you need via 

[source,java]
----
getContactById(String id, boolean includesFullName, 
            boolean includesPicture, boolean includesNumbers, boolean includesEmail, 
            boolean includeAddress)
----

Here you can specify true only for the attributes the at actually matter to you.

You can use `createContact(String firstName, String familyName, String officePhone, String homePhone, String cellPhone, String email)` 
to add a new contact and deleteContact(String id) to delete a contact. 

If you just want to display all contacts in a List to allow the user to pick a contact you can use the `ContactsModel` 
with a set of ID’s.

Some platforms have very efficient methods for querying all the contacts, you can discover whether a platform
can perform that efficiently thru the method `isGetAllContactsFast()`. You can then use:

[source,java]
----
Contact[] getAllContacts(boolean withNumbers, boolean includesFullName, boolean includesPicture, boolean includesNumbers, boolean includesEmail, boolean includeAddress); 
----

To retrieve all the contacts, notice that you should probably not retrieve all the data and should set some fields to
false to provide a more efficient query.

=== Localization & Internationalization (L10N & I18N)

Localization (l10n) means adapting to a locale which is more than just translating to a specific language but also to a specific language within environment e.g. `en_US != en_UK`.
Internationalization (i18n) is the process of creating one application that adapts to all locales and regional requirements.

Codename One supports automatic localization and seamless internationalization of an application using the Codename One design tool. Notice that although localization is performed in the design tool most features apply to hand coded applications as well. The only exception is the tool that automatically extracts localizable strings from the GUI.

image::img/developer-guide/l10nform.png[Localization form]
 
To translate an application you need to use the localization section of the Codename One Designer. This section features a handy tool to extract localization called Sync With UI, its a great tool to get you started assuming you used the GUI builder.

You can add additional languages by pressing the Add Locale button.

This generates “bundles” in the resource file which are really just key/value pairs mapping a string in one language to another language. 
You can install the bundle using code like this:

[source,java]
----
UIManager.getInstance().setBundle(res.getL10N("l10n", local));
----

Once installed a resource bundle takes over the UI and every string set to a label (and label like components) will be automatically localized based on the bundle. You can also use the localize method of UIManager to perform localization on your own.

An exception for localization is the TextField/TextArea components both of which contain user data, in those cases the text will not be localized to avoid accidental localization of user input.

You can preview localization in the theme mode within the Codename One designer by selecting advanced and picking your locale then clicking the theme again.

You can export and import resource bundles as standard Java properties files, CSV and XML. The formats are pretty standard for most localization shops, the XML format Codename One supports is the one used by Android’s string bundles which means most shops should easily localize it.

==== Localization Manager

The `LocalizationManager` class includes a multitude of features useful for common localization tasks. It allows formatting numbers/dates & time based on platform locale. It also provides a great deal of the information you need such as the language/locale information you need to pick the proper resource bundle.

==== RTL/Bidi

RTL stands for right to left, in the world of internationalization it refers to languages that are written from right to left (Arabic, Hebrew, Syriac, Thaana). 

Most western languages are written from left to right (LTR), however some languages are normally written from right to left (RTL) speakers of these languages expect the UI to flow in the opposite direction otherwise it seems weird just like reading this word would be to most English speakers: "drieW".

The problem posed by RTL languages is known as BiDi (Bi-directional) and not as RTL since the "true" problem isn't the reversal of the writing/UI but rather the mixing of RTL and LTR together. E.g. numbers are always written from left to right (just like in English) so in an RTL language the direction is from right to left and once we reach a number or English text embedded in the middle of the sentence (such as a name) the direction switches for a duration and is later restored.

The main issue in the Codename One world is in the layouts, which need to reverse on the fly. Codename One supports this via an RTL flag on all components that is derived from the global `RTL` flag in `UIManager`. 

Resource bundles can also include special case constant @rtl, which indicates if a language is written from right to left. This allows everything to automatically reverse. 

When in `RTL` mode the UI will be the exact mirror so `WEST` will become `EAST`, `RIGHT` will become `LEFT` and this would be true for paddings/margins as well. 
If you have a special case where you don’t want this behavior you will need to wrap it with an `isRTL` check.

Codename One's support for bidi includes the following components:

* *Bidi algorithm* - allows converting between logical to visual representation for rendering
* *Global RTL flag* - default flag for the entire application indicating the UI should flow from right to left
* *Individual RTL flag* - flag indicating that the specific component/container should be presented as an RTL/LTR component (e.g. for displaying English elements within a RTL UI).
* *RTL text field input*
* *RTL bitmap font rendering*

Most of Codename One's RTL support is under the hood, the `LookAndFeel` global RTL flag can be enabled using:

`UIManager.getInstance().getLookAndFeel().setRTL(true);`

(Notice that setting the RTL to true implicitly activates the bidi algorithm).

Once RTL is activated all positions in Codename One become reversed and the UI becomes a mirror of itself. E.g. A softkey placed on the left moves to the right, padding on the left becomes padding on the right, the scroll moves to the left etc.
This applies to the layout managers (except for group layout) and most components. Bidi is mostly seamless in Codename One but a developer still needs to be aware that his UI might be mirrored for these cases. 

=== Location - GPS

The location API allows us to track changes in device location or the current user position. The most basic usage 
for the API allows us to just fetch a device Location, notice that this API is blocking and can take a while to return:

[source,java]
----
Location position = LocationManager.getLocationManager().getCurrentLocationSync();
----

Notice that there is a method called `getCurrentLocation()` which will return the current state immediately and 
might not be accurate for some cases.

The `getCurrentLocationSync()` method is very good for cases where you only need to fetch a current location once and not repeatedly query location. It activates the GPS then turns it off to avoid excessive battery usage. However, if an application needs to track motion or position over time it should use the location listener API to track location as such:

[source,java]
----
public MyListener implements LocationListener {
    public void locationUpdated(Location location) {
        // update UI etc.
    }

    public void providerStateChanged(int newState) {
        // handle status changes/errors appropriately
    }
}
LocationManager.getLocationManager().setLocationListener(new MyListener());
----

IMPORTANT: in order to use location on iOS you will need to define the build argument ios.locationUsageDescription.
    This build argument should be used to describe to Apple & the users why you need to use the location 
    functionality.

=== Capture - Photos, Video, Audio

The capture API allows us to use the camera to capture photographs or the microphone to capture audio. It even includes an API for video capture.
The API itself couldn’t be simpler:

[source,java]
----
String filePath = Capture.capturePhoto();
----

Just captures and returns a path to a photo (temporary file which you should copy locally), you can either open it using the Image class or copy it using the FileSystemStorage class. Video and audio include similar API’s.

=== Gallery

The gallery API allows picking an image and/or video from the cameras gallery (camera roll). An interesting
aspect is that the image returned is usually a temporary image that should be copied locally, this is due to device
restrictions that don't allow direct modifications of the gallery. You can pick an image or video from the gallery using
code such as this: 

[source,java]
----
Display.getInstance().openGallery(new ActionListener() {
    public void actionPerformed(ActionEvent ev) {
        if(ev != null && ev.getSource() != null) {
            String filePathToGalleryImageOrVideo = (String)ev.getSource();
            ....
        }
    }
}, Display.GALLERY_ALL);
----

The last value is the type of content picked which can be one of: 
`Display.GALLERY_ALL`, `Display.GALLERY_VIDEO` or `Display.GALLERY_IMAGE`.

=== Codescan - Barcode & QR code scanner

The codescan package allows us to scan barcodes and qr codes using the device camera. Notice that on weaker devices (feature phones and Blackberry devices) this functionality is very limited and as of this writing this feature isn’t available on Windows Phone.

Using the API is quite simple, just invoke the call to scan and implement the proper callback to get the results:

[source,java]
----
if(CodeScanner.getInstance() != null) {
    final Button qrCode = new Button("Scan QR");
    cnt.addComponent(qrCode);
    qrCode.addActionListener(new ActionListener() {
        public void actionPerformed(ActionEvent evt) {
            CodeScanner.getInstance().scanQRCode(new ScanResult() {
                public void scanCompleted(String contents, String formatName, byte[] rawBytes) {
                    qrCode.setText("QR: " + contents);
                }

                public void scanCanceled() {
                }

                public void scanError(int errorCode, String message) {
                }
            });
        }
    });
    final Button barCode = new Button("Scan Barcode");
    cnt.addComponent(barCode);
    barCode.addActionListener(new ActionListener() {
        public void actionPerformed(ActionEvent evt) {
            CodeScanner.getInstance().scanBarCode(new ScanResult() {
                public void scanCompleted(String contents, String formatName, byte[] rawBytes) {
                    barCode.setText("Bar: " + contents);
                }

                public void scanCanceled() {
                }

                public void scanError(int errorCode, String message) {
                }
            });
        }
    });
}
----

=== Analytics Integration

One of the features in Codename One is builtin support for analytic instrumentation. Currently Codename One has builtin support for link:https://www.google.com/analytics/[Google Analytics], which provides reasonable enough statistics of application usage.

The infrastructure is there to support any other form of analytics solution of your own choosing.

Analytics is pretty seamless for a GUI builder application since navigation occurs via the Codename One API and can be logged without developer interaction. However, to begin the instrumentation one needs to add the line:

[source,java]
----
      AnalyticsService.init(agent, domain);
----

To get the value for the agent value just create a Google Analytics account and add a domain, then copy and paste the string that looks something like UA-99999999-8 from the console to the agent string. Once this is in place you should start receiving statistic events for the application.

If your application is not a GUI builder application or you would like to send more detailed data you can use the `Analytics.visit()` method to indicate that you are entering a specific page.

In 2013 Google introduced an improved application level analytics API that is specifically built for mobile apps. However, it requires a slightly different API from the server. You can activate this specific mode by invoking `setAppsMode(true)`.

When using this mode you can also report errors and crashes to the Google analytics server using the `sendCrashReport(Throwable, String message, boolean fatal)` method.

=== Native Facebook Support

Note: If you just want something in the form of a "share button" you should use the builtin share button, which 
uses native sharing on both iOS and Android.

Codename One supports facebook Oauth2 login and facebook single sign on for iOS and Android <br/>

To get started first you will need to create a facebook app on the facebook developer portal
at https://developers.facebook.com/apps/

Your facebook app should have 3 platforms added on the Settings tab: Website, iOS and Android.
                
Android Settings:

* Enter app package name in the "Google Play Package Name".
* Enter the CN1 activity name in the class name, which is: full class name + "Stub" e.g. if your app name is MyApplication use MyApplicationStub.
* Enter your app key hash: use your app release certificate and do the following in your command tool:
[source,bash]
----
keytool -exportcert -alias (your_keystore_alias) -keystore (path_to_your_keystore) | openssl sha1 -binary | openssl base64
----
* This will print out the key hash of your app, copy it and place it in the facebook settings for android.
                
iOS Settings:
* Enter app package name in the "Bundle ID".
* Enter the iPhone Store ID, once you know it.

The settings page should look like this:

image::img/developer-guide/facebook_settings.png[Facebook Settings]

In your CodenameOne app do the following:

Add facebook.appId build hint to your project properties and in your code do the following:

[source,java]
----
//use your own facebook app identifiers here   
//These are used for the Oauth2 web login process on the Simulator.
String clientId = "1171134366245722";
String redirectURI = "http://www.codenameone.com/";
String clientSecret = "XXXXXXXXXXXXXXXXXXXXXXXXXX";
Login fb = FacebookConnect.getInstance();
fb.setClientId(clientId);
fb.setRedirectURI(redirectURI);
fb.setClientSecret(clientSecret);
//Sets a LoginCallback listener
fb.setCallback(...);
//trigger the login if not already logged in
if(!fb.isUserLoggedIn()){
    fb.doLogin();
}else{
    //get the token and now you can query the facebook API
    String token = fb.getAccessToken().getToken();
    ...
}
----

=== Google Login

To get started first you will need to create a google project on the google console https://console.developers.google.com/

Your google project should have 3 client ID's configured for web application, iOS application and Android applications


* Follow this guide https://developers.google.com/+/web/signin/ to create a web application
* Follow this guide (only the first step from the guide) https://developers.google.com/+/mobile/android/getting-started for the Android integration
* Follow this guide (only the first step from the guide) https://developers.google.com/+/mobile/ios/getting-started for the iOS integration

The settings page should look like this:

image::img/developer-guide/google_settings.png[Google Settings]

In your CodenameOne app do the following:

Add `android.includeGPlayServices=true` build hint to your project properties and in your code do the following:
            
[source,java]
----
String clientId = "839004709667-n9el6dup3gono67vhi5nd0dm89vplrka.apps.googleusercontent.com";
String redirectURI = "https://www.codenameone.com/oauth2callback";
String clientSecret = "XXXXXXXXXXXXXXXXXXXXXXXXX";
Login gc = GoogleConnect.getInstance();
gc.setClientId(clientId);
gc.setRedirectURI(redirectURI);
gc.setClientSecret(clientSecret);
gc.setCallback(...);
if(!gc.isUserLoggedIn()){
    gc.doLogin();
}else{
    //get the token and now you can query the gplus API
    String token = gc.getAccessToken().getToken();
    ...
}
----

NOTICE: The clientid/secret etc. are only relevant for the simulator and should be taken from the web app. The native login automatically connects to the right app.

==== Facebook Publish Permissions

In order to post something to Facebook you need to request a write permission, you can only do write operations
within the callback which is invoked when the user approves the permission.

You can prompt the user for publish permissions by using this code on a logged in `FacebookConnect`:

[source,java]
----
FacebookConnect.getInstance()askPublishPermissions(new LoginCallback() {
    public void loginSuccessful() {
         // do something...
    }
    public void loginFailed(String errorMessage) {
        // show error or just ignore
    }
});
----

=== Facebook Support (legacy)

This section covers support for Facebook that at the time of this writing works on all platforms, 
however this support is being deprecated partially by Facebook. Currently the old method will still work but 
developers are expected to migrate to the native login over time.

image::img/developer-guide/facebook-support.png[Facebook]

Facebook uses the link:http://developers.facebook.com/docs/reference/api/[Graph API].footnote:[See http://developers.facebook.com/docs/reference/api/] , which is a JSON based web protocol that allows developers to traverse the information within facebook and update it. To work with Facebook you need to read about the process of creating a facebook application. A Facebook application identifies your application to Facebook and allows them to associate invocations/changes made by your application with you.

The main issue with Facebook is the authentication process which requires the OAuth standard to validate against the website. OAuth forces the user to login to the website and approve the permissions requested by the application, once these credentials are given in the web browser the application is given a token which it can use for all its calls. This token can be reused between invocations so the user doesn’t need to re-enter his password. However, the token needs to be revalidated in case the user is logged out or changed his settings.

The main class of interest is FaceBookAccess with which we obtain the token, notice that in the following code you should probably update all the strings to match your actual needs: 

[source,java]
----

       FaceBookAccess.setClientId("132970916828080");
        FaceBookAccess.setClientSecret("6aaf4c8ea791f08ea15735eb647becfe");
        FaceBookAccess.setRedirectURI("http://www.codenameone.com/");
        FaceBookAccess.setPermissions(new String[]{"user_location", "user_photos", "friends_photos", "publish_stream", "read_stream", "user_relationships", "user_birthday",
                    "friends_birthday", "friends_relationships", "read_mailbox", "user_events", "friends_events", "user_about_me"});
        FaceBookAccess.getInstance().showAuthentication(new ActionListener() {

            public void actionPerformed(ActionEvent evt) {
                if (evt.getSource() instanceof String) {
                    String token = (String) evt.getSource();
                    String expires = Oauth2.getExpires();
                    System.out.println("recived a token " + token + " which expires on " + expires);
                    Storage.getInstance().writeObject("autheniticated", "true");
                    if(main != null){
                        main.showBack();
                    }
                } else {
                    Exception err = (Exception) evt.getSource();
                    err.printStackTrace();
                    Dialog.show("Error", "An error occurred while logging in: " + err, "OK", null);
                }
            }
        });
----

You can then get access to the wall by doing something like:

[source,java]
----
FaceBookAccess.getInstance().getWallFeed("me", (DefaultListModel) wall.getModel(), null);
----

=== Lead Component

Codename One has two basic ways to create new components:

1. Subclass a component override paint, implement key handling etc.

2. Composite multiple components into a new component, usually by subclassing a container.

Components such as `Tabs` which make a lot of sense as a Container since they contain other components. However, 
components like `MultiButton`, `SpanButton` & `SpanLabel` don't necessarily seem like the right candidate for 
that but they are...

Using a `Container` provides us a lot of flexibility in terms of layout & functionality for a specific component. `MultiButton` 
is a great example of that. Its a `Container` internally that is composed of 5 labels and a `Button` (that might be replaced 
with a check box or radio button).

Codename One makes the `MultiButton` "feel" like a single button thru the use of `setLeadComponent()` which 
turns the button (or radio/checkbox) into the "leader" of the component.

When a `Container` hierarchy is placed under a leader all events within the hierarchy are sent to the leader, so if 
a label within the lead component receives a pointer pressed event this event will really be sent to the leader. 
E.g. in the case of the multi button the button will receive that event and send the action performed event, change 
the state etc.

The leader also determines the style state, so all the elements being lead are in the same state. E.g. if the the 
button is pressed all elements will display their pressed states, notice that they will do so with their own styles but 
they will each pick the pressed version of that style so a `Label` UIID within a lead component in the pressed state 
would return the Pressed state for a `Label` not for the `Button`.

This is very convenient when you need to construct more elaborate UI's and the cool thing about it is that you 
can do this entirely in the designer which allows assembling containers and defining the lead component inside 
the hierarchy.

E.g. the `SpanButton` class is very similar to this code:

[source,java]
----
public class SpanButton extends Container {
    private Button actualButton;
    private TextArea text;
    
    public SpanButton(String txt) {
        setUIID("Button");
        setLayout(new BorderLayout());
        text = new TextArea(getUIManager().localize(txt, txt));
        text.setUIID("Button");
        text.setEditable(false);
        text.setFocusable(false);
        actualButton = new Button();
        addComponent(BorderLayout.WEST, actualButton);
        addComponent(BorderLayout.CENTER, text);
        setLeadComponent(actualButton);
    }
    
    
    public void setText(String t) {
        text.setText(getUIManager().localize(t, t));
    }

    public void setIcon(Image i) {
        actualButton.setIcon(i);
    }
    
    public String getText() {
        return text.getText();
    }
    
    public Image getIcon() {
        return actualButton.getIcon();
    }
    
    public void addActionListener(ActionListener l) {
        actualButton.addActionListener(l);
    }

    public void removeActionListener(ActionListener l) {
        actualButton.removeActionListener(l);
    }
    
}
----

=== SideMenuBar - Hamburger Sidemenu

The Hambuger sidemenu is the menu style popularized by the Facebook app, its called a Hamburger because of the 3-line icon on the top left resembling a hamburger patty between two buns (get it: its a side menu...)!
To enable the side menu set the command behavior to side menu and it just works. You can do this by setting the `commandBehavior` theme constant in the Codename One designer to "Side" or via the `setCommandBehavior` method in `Display`. You will also need to invoke:

Then just add commands and watch them make their way into the side menu allowing you to build any sort of navigation you desire.

The side menu goes much deeper than that, e.g. the ability to place a side menu on the right, top or on both sides of the title (as in the facebook app). You can accomplish this by using code such as `cmd.putClientProperty(SideMenuBar.COMMAND_PLACEMENT_KEY, SideMenuBar.COMMAND_PLACEMENT_VALUE_RIGHT);`

Or as you might see in this more detailed example where you can just swap menu placements on the fly:

[source,java]
----
public class MyApplication {
 
    private Form current;
    private enum SideMenuMode { 
        SIDE, RIGHT_SIDE {
            public String getCommandHint() {
                return SideMenuBar.COMMAND_PLACEMENT_VALUE_RIGHT;
            }
        }, BOTH_SIDES {
            boolean b;
            public String getCommandHint() {
                b = !b;
                if(b) {
                    return null;
                }
                return SideMenuBar.COMMAND_PLACEMENT_VALUE_RIGHT;
            }
        }, TOP {
            public String getCommandHint() {
                return SideMenuBar.COMMAND_PLACEMENT_VALUE_TOP;
            }
        };
        
        public String getCommandHint() {
            return null;
        }
        public void updateCommand(Command c) {
            String h = getCommandHint();
            if(h == null) {
                return;
            }
            c.putClientProperty(SideMenuBar.COMMAND_PLACEMENT_KEY, h);
        }
    };
 
    SideMenuMode mode = SideMenuMode.SIDE;
    
    public void init(Object context) {
        try{
            Resources theme = Resources.openLayered("/theme");
            UIManager.getInstance().setThemeProps(theme.getTheme(theme.getThemeResourceNames()[0]));
            UIManager.getInstance().getLookAndFeel().setMenuBarClass(SideMenuBar.class);
            Display.getInstance().setCommandBehavior(Display.COMMAND_BEHAVIOR_SIDE_NAVIGATION);
       }catch(IOException e){
            e.printStackTrace();
        }
    }
    
    public void start() {
        if(current != null){
            current.show();
            return;
        }
        newHiForm("Clean");
    }
 
    void newHiForm(String title) {
        Form hi = new Form(title);
        hi.setName(title);
        buildSideMenu(hi);
        hi.show();
    }
    
    void buildSideMenu(Form hi) {
        Command changeToSideMenuLeft = new Command("Left Menu") {
            public void actionPerformed(ActionEvent ev) {
                mode = SideMenuMode.SIDE;
                newHiForm("Left");
            }
        };
        Command changeToSideMenuRight = new Command("Right Menu") {
            public void actionPerformed(ActionEvent ev) {
                mode = SideMenuMode.RIGHT_SIDE;
                newHiForm("Right");
            }
        };
        Command changeToSideMenuBoth = new Command("Both Menu") {
            public void actionPerformed(ActionEvent ev) {
                mode = SideMenuMode.BOTH_SIDES;
                newHiForm("Both");
            }
        };
        Command changeToSideMenuTop = new Command("Top Menu") {
            public void actionPerformed(ActionEvent ev) {
                mode = SideMenuMode.TOP;
                newHiForm("Top");
            }
        };
        
        Command dummy = new Command("Dummy 1");
        Command dummy2 = new Command("Dummy 2");
        
        mode.updateCommand(dummy);
        hi.addCommand(dummy);
        mode.updateCommand(dummy2);
        hi.addCommand(dummy2);
        mode.updateCommand(changeToSideMenuLeft);
        hi.addCommand(changeToSideMenuLeft);
        mode.updateCommand(changeToSideMenuRight);
        hi.addCommand(changeToSideMenuRight);
        mode.updateCommand(changeToSideMenuBoth);
        hi.addCommand(changeToSideMenuBoth);
        mode.updateCommand(changeToSideMenuTop);
        hi.addCommand(changeToSideMenuTop);
    }
    
    public void stop() {
        current = Display.getInstance().getCurrent();
    }
    
    public void destroy() {
    } 
}
----

One of the nice things about the side menu bar is that you can add just about anything into the side menu bar by using the `SideComponent` property e.g.:

[source,java]
----
Component customCmp = ...;
Command cmd = ...;
cmd.putClientProperty("SideComponent", customCmp);
----

This is remarkably useful but its also somewhat problematic for some developers, the `SideMenuBar` is pretty complex so if we just set a button to the custom component and invoke showForm() we will not have any transition out of the side menu bar. Thankfully we added several options to solve these issues.
The first is actionable which you enable by just turning it on as such: 

[source,java]
----
cmd.putClientProperty("Actionable", Boolean.TRUE);
----

This effectively means that the custom component will look exactly the same, but when it's touched/clicked it will act like any other command on the list. This uses a lead component trick to make the hierarchy (or component) in customCmp act as a single action.

There are several additional options that allow you to just bind action events and then "manage" the SideMenuBar e.g.:

* `SideMenuBar.isShowing()` - useful for writing generic code that might occur when the SideMenuBar is on the form.
* `SideMenuBar.closeCurrentMenu()` - allows you to close the menu, this is useful if you are not navigating to another form.
* `SideMenuBar.closeCurrentMenu(Runnable)` - just like closeCurrentMenu() however it will invoke the run() method when complete. This allows you to navigate to another form after the menu close animation completed.

The `TitleCommand` property allows you to flag a command as something you would want to see in the right hand title area and not within the `SideMenu` area. Just place it into a component using `cmd.putClientProperty("TitleCommand", Boolean.TRUE);`

Last but not least we also have some helpful theme constants within the side menu bar that you might not be familiar with:

* `sideMenuImage` - pretty obvious, this is the hamburger image we use to open the menu.
* `sideMenuPressImage` - this is the pressed version of the image above. Its optional and the sideMenuImage will be used by default.
* `rightSideMenuImage/rightSideMenuPressImage` - identical to the sideMenuImage/sideMenuPressImage only specific to the right side navigation.
* `sideMenuFoldedSwipeBool` - by default a swipe will open the side menu. You can disable that functionality by setting this theme constant to false.
* `hideBackCommandBool` - often comes up in discussion, allows hiding the back command from the side menu so it only appears in the hardware button/iOS navigation.
* `hideLeftSideMenuBool` - allows hiding the left hand menu which is useful for a case of top or right based side menu.
* `sideMenuShadowImage` - image that represents the drop shadow drawn on the side of the menu.
* `sideMenuTensileDragBool` - allows disabling the tensile draw within the side menu command area

=== Pull To Refresh

Pull to refresh is the common UI paradigm that Twitter popularized where the user can pull down the form/container to receive an update. Adding this to Codename One couldn’t be simpler! Just invoke `addPullToRefresh(Runnable)` on a scrollable container (or form) and the runnable method will be invoked when the refresh operation occurs. 

=== Infinite Scroll Adapter

Pull to refresh is only half the story although it is a really nice feature useful for pulling new updates. Codename One has the ability to have infinite (or really large lists) but making a container with arbitrary components grow infinitely is normally a bit of a hassle.

image::img/developer-guide/infinite-scroll.png[Infinite Scroll Adapter]

In some of the newer web UI's such as Tumblr and Twitter the data is fetched dynamically when you reach a fixed location in the form, this is a simpler approach than the one demonstrated by the list model but in some regards its more practical. A user can't just start jumping around and fetching the entire list, this works better with most REST API's and is pretty powerful on its own.

For this purpose we created the `InfiniteScrollAdapter`, which is a really simple class that binds to a container and gives you the ability to add components to it. The API is remarkably simple you just invoke the static method `InfiniteScrollAdapter.createInfiniteScroll()` with an empty container then wait for it to invoke the runnable you submit to it.
The `Runnable` will be invoked on the EDT so be sure not to block it (unless you use an AndWait or `invokeAndBlock` method), in it you can fetch data and once you are done add any set of components you like using the `addMoreComponents()` method. Notice that you shouldn't just add/remove components on your own since this will mess up the container.

Here is a simple example that adds buttons and sleeps to simulated slow network activity:

[source,java]
----
final Form test = new Form("Infinite");
 
test.setLayout(new BoxLayout(BoxLayout.Y_AXIS));
InfiniteScrollAdapter.createInfiniteScroll(test.getContentPane(), new Runnable() {
    private int counter = 1;
    public void run() {
        // simulate network latency
        Display.getInstance().invokeAndBlock(new Runnable() {
            public void run() {
                try {
                    Thread.sleep(2000);
                } catch(InterruptedException e) {}
            }
        });
 
        Component[] buttons = new Component[20];
        for(int iter = 0 ; iter < buttons.length ; iter++) {
            buttons[iter] = new Button("Button: " + counter);
            counter++;
        }
        InfiniteScrollAdapter.addMoreComponents(test.getContentPane(), buttons, true);
    }
});
test.show();
----

=== Running 3rd Party Apps Using Display's execute

The `Display` class's `execute` method allows us to invoke a URL which is bound to a particular application, this 
works rather well assuming the application is installed.  E.g. link:http://wiki.akosma.com/IPhone_URL_Schemes[this list]
contains a set of valid URL's that can be used on iOS to run common applications and use builtin functionality.

Some URL's might not be supported if an app isn't installed, on Android there isn't much that can be done but 
iOS has a canOpenURL method for Objective-C functionality. 
On iOS you can use the `Display.canExecute()` method which returns a `Boolean` instead of a `boolean` which 
allows us to support 3 result states:

1. Boolean.TRUE - the URL can be executed.

2. Boolean.FALSE - the URL can be executed.

3. null - we have no idea whether this will work on this platform.

