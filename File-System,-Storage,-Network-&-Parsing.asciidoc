=== Externalizable Objects

Codename One provides the `Externalizable` interface, which is similar to the Java SE externalizable interface. 
This interface allows an object to declare itself as externalizable for serialization (so an object can be stored in a 
file/storage or sent over the network). However, due to the lack of reflection and use of obfuscation these objects 
must be registered with the `Util` class.

Codename One will probably never support the Java SE Serialization API due to the size issues and complexities 
related to obfuscation.

The major objects used by Codename One are externalizable by default:
`String`, `Vector`, `Hashtable`, `Integer`, `Double`, `Float`, `Byte`, `Short`, `Long`, `Character`, `Boolean`, `Object[]`, 
`byte[]`, `int[]`, `float[]`, `long[]`, `double[]`.

Externalizing an object such as h below should work just fine: 

[source,java]
----
Hashtable h = new Hashtable();
h.put("Hi","World");
h.put("data", new byte[] {...});
----

However, notice that some things aren’t polymorphic e.g. if I will externalize a String array I will get back an Object 
array since String arrays aren’t supported.

So implementing the `Externalizable` interface is only important when we want to store a proprietary object. In 
this case we must register the object with the `com.codename1.io.Util` class so the externalization algorithm will 
be able to recognize it by name by invoking:

[source,java]
----
Util.register("MyClass", MyClass.class);
----

A externalizable objects must have a default public constructor and must implement the following 4 methods:

[source,java]
----
   public int getVersion();
    public void externalize(DataOutputStream out) throws IOException;
    public void internalize(int version, DataInputStream in) throws IOException;
    public String getObjectId();
----

The version just returns the current version of the object allowing the algorithm to change in the future (the 
version is then passed when internalizing the object). The object id is a String uniquely representing the object; 
it usually corresponds to the class name (in the example above the Unique Name should be `MyClass`).

Developers need to write the data of the object in the externalize method using the methods in the data output 
stream and read the data of the object in the internalize method e.g.:

[source,java]
----
   public void externalize(DataOutputStream out) throws IOException {
        out.writeUTF(name);
        if(value != null) {
            out.writeBoolean(true);
            out.writeUTF(value);
        } else {
            out.writeBoolean(false);
        }
        if(domain != null) {
            out.writeBoolean(true);
            out.writeUTF(domain);
        } else {
            out.writeBoolean(false);
        }
        out.writeLong(expires);
    }

    public void internalize(int version, DataInputStream in) throws IOException {
        name = in.readUTF();
        if(in.readBoolean()) {
            value = in.readUTF();
        }
        if(in.readBoolean()) {
            domain = in.readUTF();
        }
        expires = in.readLong();
    }
----


=== Storage vs. File System

The question of storage vs. file system is often confusing for novice mobile developers.

Generally storage is where you store information that will be deleted if the application is removed. It is private to 
the application and is supported by every platform although implementations sometimes differ by a great deal 
(e.g. in J2ME/Blackberry storage is really a type of byte array store called RMS and not a file system, Codename One 
hides that fact).

A file system can span over an SD card area and has a hierarchy/rules. Not all phones support a “proper” file 
system e.g. the iPhone doesn’t work well with such stepping outside of the applications boxed area.

When in doubt we always recommend using Storage, which is simpler. 

=== Storage

Storage is accessed via the link:http://www.codenameone.com/javadoc/com/codename1/io/Storage.html[`com.codename1.io.Storage`] 
class. It is not a hierarchy and contains the ability to list/delete and write to named storage entries.

The Storage API also provides convenient methods to write objects to Storage and read them from Storage 
specifically `readObject` & `writeObject`.

Storage also offers a very simple API in the form of the Preferences class. The Preferences class allows developers 
to store simple variables, strings, numbers, booleans etc. in storage without wringing any storage code. This is a 
common usage within applications e.g. you have a server token that you need to store:

[source,java]
----
Preferences.set("token", myToken);
// token will be null if it was never set
String token = Preferences.get("token", null);
----

=== File System

The file system is accessed via the link:http://www.codenameone.com/javadoc/com/codename1/io/FileSystemStorage.html[`com.codename1.io.FileSystemStorage` 
class]. It maps to the underlying OS’s file system API providing all the common operations on a file name from 
opening to renaming and deleting.

Notice that the file system API is somewhat platform specific in its behavior, all paths used the API should be 
absolute otherwise they are not guaranteed to work.

=== Cloud Storage

Notice: the cloud storage is a premium paid service. Codename One offers a free quota for all developers using 
its platform.

Cloud storage is an API that allows us to persist objects into Codename One’s cloud servers hosted by the Google 
App Engine. This guarantees high reliability and speed, it also implies some constraints.

Cloud objects are stored using a distributed object database, don’t think of them as you would of tables or typical 
SQL like storage since they are backed by Google’s big table API. Each cloud object is very much like a Map allowing 
set/get operations on properties. An object can have a type associated with it as well as a visibility scope for the world.

A simple example might be in order:

[source,java]
----
CloudObject obj = new CloudObject("MyObject",
                                      CloudObject.ACCESS_PUBLIC_READ_ONLY);
obj.setString("txt", title.getText());
obj.setIndexString(1, title.getText());
CloudStorage.getInstance().save(obj);
int result = CloudStorage.getInstance().commit();
if(result != CloudStorage.RETURN_CODE_SUCCESS) {
    Dialog.show("Cloud Error", "Error " + result, "OK", null);
}
----

As you can see, the code above creates and stores a cloud object; there are several things to notice about the example above: 

1.	Cloud object is a Codename One specific type; you cannot store arbitrary objects in the cloud.
2.	Values can be anything
3.	We can define object visibility scope
4.	There is a special index column
5.	Save doesn’t actually send data to the server
6.	Commit is synchronous which means we know whether the commit succeeded in the next line.

Lets go over this line by line:

[source,java]
----
CloudObject obj = new CloudObject("MyObject",
                                      CloudObject.ACCESS_PUBLIC_READ_ONLY);
----

Here we create a new cloud object, we give it a type (sort of like a class). Notice that properties we store into the 
object can be anything and don’t have to be identical for objects that have the same type, this is mostly for your 
convenience as developers.
Then we give the object its visibility scope, when the visibility is defined you will only be able to work with an 
object that is within your scope. Cloud objects have 5 levels of visibility:

* `ACCESS_PUBLIC` - A world visible/modifiable object!
* `ACCESS_PUBLIC_READ_ONLY` - A world visible object! Can only be modified by its creator.
* `ACCESS_APPLICATION` - An application visible/modifiable object!
* `ACCESS_APPLICATION_READ_ONLY` - An application scope readable object! Can only be modified by its creator
* `ACCESS_PRIVATE` - An object that can only be viewed or modified by its creator

When creating an object you determine its scope and once the scope is assigned it cannot be modified, you will 
need to create a new object to do so. When querying you can only query one scope (more on that later).

Application scope is determined by your application package and developer email, since these are entirely unique 
and can’t be occupied by another developer you are safe to assume that only your applications have access to that 
data. However, since this data is visible it isn’t hacker safe. Any sensitive data should be password protected.

Some of the scopes require a user identity in order to modify or access an object, a unique user is automatically 
created when logging into an application. However, you can login explicitly with a specific user by using the `CloudPersona` API. E.g.: 

[source,java]
----
CloudPersona.createFromToken(String);
----

The `creatFromToken` method initializes the persona based on a token, since this method assumes binary transfer 
of a completed token the token isn't verified in any way and the user is considered logged in. The idea here is that 
when a user logs in using some other means (e.g. Facebook), identifying information e.g. the users email can be 
used as a “token”. That way when a user logs in from another device the same token (email) would be used and he 
would have the same objects visible to him on both devices. 

A user doesn’t have to be a single person, it can be a corporation identity or any such group thus allowing the 
whole group to share a single token to get access to the private scope together. 

[source,java]
----
obj.setString("txt", title.getText());
----

Here we see a string being placed into the object store, you can place Strings and numbers into the object store 
but not too much data. String length is limited to 500 bytes and objects can’t be too large or you will get a server 
failure. We suggest staying well below the 100kb mark.

To store large files you will need to use the filestore API, which will be, explained below.
 
[source,java]
----
obj.setIndexString(1, title.getText());
----

Querying in an object datastore is pretty difficult, since you can define a property to be almost anything, we also 
want the queries to be REALLY fast even on stores containing more than 1 million entries. 
To accomplish both goals we created 10 index entries in the object store (from 1 to 10) into which you can put 
any arbitrary data that you can query or sort. E.g. say you have an entity such as:

[source,java]
----
CloudObject o = ...;
o.setString("firstName", first);
o.setString("surname", last);
----

And you would like to sort them in a case insensitive way based on firstName-lastName and by lastName-firstName. 
To do this you will need to create two indexes:

[source,java]
----
o.setIndexString(1, (first + " " + last).toLowerCase()); 
o.setIndexString(2, (last + " " + first).toLowerCase()); 
----

This will allow you to order your responses either based on the first or the second index. This is a bit difficult but 
it guarantees ridiculously fast queries since every query is effectively an object lookup.

[source,java]
----
CloudStorage.getInstance().save(obj);
----

The cloud storage class is the singleton that allows you to save, delete, query and refresh your objects. 

[source,java]
----
int result = CloudStorage.getInstance().commit();
----

Most modification operations aren’t sent to the server immediately, they should be committed or rolled back 
which can be done synchronously on the EDT or asynchronously. Commit returns a server response, which 
can indicate the type of failure if a failure has occurred. 

Do not mistake commit/rollback to SQL type transactions, unlike SQL part of the operation can succeed while 
another part can fail, the commit command allows you to batch several operations into a single ordered server 
request which is more performant than sending multiple small requests.

A couple of other things we should keep in mind:

* Every object has a modification date, which is tested against the server timestamp. This prevents two users/devices 
    from changing a cloud object concurrently.
* Every object has a unique ID String identifying it, you can instantly access any object via that CloudId

We can now fetch the data we committed:

[source,java]
----
CloudObject[] objects = CloudStorage.getInstance().querySorted("MyObject", 1, true, 0, 10, CloudObject.ACCESS_PUBLIC_READ_ONLY);
----

Notice that this query is synchronous (there is an asynchronous version of this query as well), its functionality is 
relatively simple though.

It searches for objects of type MyObject and returns them sorted in ascending order (the true argument) based 
on index number 1. It only returns the first 10 objects (start offset 0 and destination 10) and only searches the 
public read only scope.

Once fetched you can modify/save the objects and commit them. 

This can be further simplified by binding a user interface directly to a Cloud Object using our Cloud Bind™ feature. 
To bind a component UI tree created in the GUI builder use the following:

[source,java]
----
CloudObject objectToBind = …;
objectToBind.bindTree(form, CloudObject.BINDING_IMMEDIATE, true);
----

There are several things happening here. The UI is assumed to have names associated with the relevant 
components; these names are used as the keys for the Cloud Object’s created. The last argument indicates 
whether the UI should get the initial values for the entries from the cloud object or visa versa (true means the 
Cloud Object determines initial values).

The binding options in between has 3 different levels:
* `BINDING_DEFERRED` - Changes to the bound property won't be reflected into the bound cloud object until 
    commit binding is invoked.
* `BINDING_IMMEDIATE` - Changes to the bound property will be reflected instantly into the cloud object
* `BINDING_AUTO_SAVE` - Changes to the bound property will be reflected instantly into the cloud object and the 
    object would be saved immediately (not committed!).

These 3 essentially match typical UI use cases. Deferred binding is great for UI that has a “cancel” option, if the 
user presses cancel you don’t have to do anything (although you can invoke cancelBinding() to cleanup). If the 
user presses save you will need to invoke the method commitBinding() and your changes will be applied (but not 
saved or committed despite the name).

Binding immediate changes the cloud object instantly which is great for UI’s that don’t have a save option (as is 
common on mobile devices and the Mac).  The same is true for the last option only it goes further and invokes 
save for you. It still doesn’t invoke commit, which you will have to do at some point.

=== Cloud File Storage

Notice: the cloud file storage is a premium paid service. Codename One offers a free quota for all developers 
using its platform.

The cloud file storage is a complimentary service to the cloud storage API, it allows storing large files such as 
images, videos etc. It doesn’t allow file modification only upload, delete and getting a URL to the file. 

To use it with the Cloud Storage API just store the file key within a cloud object. 
The code to work with cloud files is encoded into the CloudStorage class, simply use the methods 
`uploadCloudFile`, `deleteCloudFile` or `getUrlForCloudFileId`. The upload method returns an id, which is 
improbable to guess. You can use this id to delete or to get a URL, which you can use to show the file. 

=== SQL

Most new devices contain one version of sqlite or another; sqlite is a very lightweight SQL database designed 
for embedding into devices. For portability we recommend avoiding SQL altogether since it is both fragmented 
between devices (different sqlite versions) and isn’t supported on other devices.

In general SQL seems overly complex for most embedded device programming tasks.

If you wish to use SQL and are willing to work around the limitations just use

[source,java]
----
Database db = Display.getInstance().openOrCreate(“databaseName”); 
----

Notice that db will be null if the SQL API isn’t supported on the given platform. You can invoke standard queries 
on the database and traverse it using a `Cursor` object.

=== Network Manager & Connection Request

One of the more common problems in Network programming is spawning a new thread to handle the network 
operations. In Codename One this is done seamlessly and becomes unessential 
thanks to the link:http://www.codenameone.com/javadoc/com/codename1/io/NetworkManager.html[NetworkManager class], 
which effectively alleviates the need for managing network threads.  The connection request class can be used to 
facilitate WebService requests when coupled with the JSON/XML parsing capabilities.

Currently Codename One only supports http/https connections due to limitations inherent in many devices/network 
operator backends. To open a connection one needs to use a 
link:http://www.codenameone.com/javadoc/com/codename1/io/ConnectionRequest.html[ConnectionRequest] 
object, which has some similarities to the networking mechanism in JavaScript but is obviously somewhat more 
elaborate. 

To send a get request to a URL one performs something like:

[source,java]
----
ConnectionRequest request = new ConnectionRequest();
request.setUrl(url);
request.setPost(false);
request.setContentType(contentType);
request.addRequestHeader(headerName, headerValue);
requestElement.addArgument(parameter, value);
request.addResponseListener(new ActionListener() {
    public void actionPerformed(ActionEvent ev) {
         NetworkEvent e = (NetworkEvent)ev;
         // … process the response
    }
});

// request will be handled asynchronously
NetworkManager.addToQueue(request);
----

Notice that you can also implement the same thing and much more by avoiding the response listener code and 
instead overriding the methods of the ConnectionRequest class which offers multiple points to override e.g. 

[source,java]
----
ConnectionRequest request = new ConnectionRequest() {
   protected void readResponse(InputStream input) {
        // just read from the response input stream
   }

   protected void postResponse() {
        // invoked on the EDT after processing is complete to allow the networking code
        // to update the UI
   }

   protected void buildRequestBody(OutputStream os) {
        // writes post data, by default this “just works” but if you want to write this
       // manually then override this
   }
};
----


=== Debugging Network Connections

image::img/developer-guide/debug-network-conn.png[Debugging Network Connections]

Codename One includes a Network Monitor tool which you can access via the file menu of the simulator, this tool reflects all the requests made through the connection requests and echos them all. Allowing you to track issues in your code/web service and see everything “going through the wire”. 

This is a remarkably useful tool for optimizing and for figuring out what exactly is happening with your server connection logic.

==== Simpler Downloads

A very common task is file download to storage or filesystem. 

The `Util` class has simple utility methods: 

`downloadUrlToFileSystemInBackground`, `downloadUrlToStorageInBackground,` `downloadUrlToFile` & `downloadUrlToStorage`.

These all delegate to a feature in `ConnectionRequest`:  

`ConnectionRequest.setDestinationStorage(fileName)`/`ConnectionRequest.setDestinationFile(fileName)`;

Both of which simplifies the whole process of downloading a file. 

=== Webservice Wizard

The Webservice Wizard can be invoked directly from the plugin. It generates stubs for the client side that allow
performing simple method invocations on the server. It also generates a servlet that can be installed on any
servlet container to intercept client side calls.

There are limits to the types of values that can be passed via the webservice wizard protocol but it is highly efficient
since it is a binary protocol and very extensible thru object externalization. All methods are provided both as 
asynchronous and synchronous calls for the convenience of the developer.

=== Network Services

Codename One ships with a few default bindings for common network services, e.g. for downloading, caching 
images locally, RSS etc. You can find out more about these services in 
the link:http://www.codenameone.com/javadoc/com/codename1/io/services/package-summary.html[services package]. 

Of note is the MultiPartRequest, which allows submitting large blocks of data to a server without the limitations of typical requests. It includes special API’s to add files thus allows upload of images, video etc. Notice that the server to which the upload request submits data needs to be able to process a multipart request, which is a special mime request.

=== UI Bindings & Utilities

Codename One provides several tools to simplify the path between networking/IO & GUI. A common task of showing a wait dialog or progress indication while fetching network data can be simplified by using the `InfiniteProgress` class e.g.:

[source,java]
----
InfiniteProgress ip = new InfiniteProgress();
Dialog dlg = ip.showInifiniteBlocking();
request.setDisposeOnCompletion(dlg);
----

The process of showing a progress bar for a long IO operation such as downloading is automatically mapped to the IO stream in Codename One using the `SliderBridge` class.

=== Logging & Crash Protection

Codename One includes a Log API that allows developers to just invoke `Log.p(String)` or `Log.e(Throwable)` to log information to storage.

As part of the premium cloud features it is possible to invoke Log.sendLog() in order to email a log directly to the developer account. Codename One can do that seamlessly based on changes printed into the log or based on exceptions that are uncaught or logged e.g.:

[source,java]
----
Log.setReportingLevel(Log.REPORTING_DEBUG);
DefaultCrashReporter.init(true, 2);
----

This code will send a log every 2 minutes to your email if anything was changed. You can place it within the init(Object) method of your application.

For a production application you can use `Log.REPORTING_PRODUCTION` which will only email the log on exception.

Codename One also supports a `crash_protection: true` build parameter. However, this argument causes significant performance overhead at the moment and is only recommended during development time. It allows developers to receive a stack trace for crashes and in logging. However, the stack traces are only limited to the Codename One and developer classes and don’t apply to operating system classes.
 
=== Parsing: JSON, XML & CSV
Codename One has several built in parsers for JSON, XML & CSV formats which you can use to parse data from the Internet or data that is shipping with your product. E.g. use the CSV data to setup default values for your application.

The parsers are all geared towards simplicity and small size; they don't validate and will fail in odd ways when faced with broken data.

CSV is probably the easiest to use, the "Comma Separated Values" format is just a list of values separated by commas (or some other character) with new lines to indicate another row in the table. These usually map well to an Excel spreadsheet or database table.

To parse a CSV just use the CSVParser class as such:

[source,java]
----
CSVParser parser = new CSVParser();
String[][] data = parser.read(stream);
----

The data array will contain a two dimensional array of the CSV data. You can change the delimiter character by using the CSVParser constructor that accepts a character.


The JSON "Java Script Object Notation" format is popular on the web for passing values to/from webservices since it works so well with JavaScript. Parsing JSON is just as easy but has two different variations. You can use the JSONParser class to build a tree of the JSON data as such:

[source,java]
----
JSONParser parser = new JSONParser();
Hashtable response = parser.parse(reader);
----

The response is a `Hashtable` containing a nested hierarchy of Vectors, Strings and numbers to represent the content of the submitted JSON. To extract the data from a specific path just iterate the Hashtable keys and recurs into it. Notice that there is a webservices demo as part of the kitchen sink showing the returned data as a Tree structure.

An alternative approach is to use the static data parse() method of the `JSONParser` class and implement a callback parser e.g.:

`JSONParser.parse(reader, callback);`

Notice that a static version of the method is used! The callback object is an instance of the `JSONParseCallback` interface, which includes multiple methods. These methods are invoked by the parser to indicate internal parser states, this is similar to the way traditional XML SAX event parsers work.

Advanced readers might want to dig deeper into the processing language contributed by Eric Coolman, which allows for xpath like expressions when parsing JSON & XML. Read about it 
in link:http://gadgets.coolman.ca/new-feature-introduction-expression-language-for-json-and-xml/[Eric's blog].

Last but not least is the XML parser, to use it just create an instance of the XMLParser class and invoke parse:

[source,java]
----
XMLParser parser = new XMLParser();
Element elem = parser.parse(reader);
----

The element contains children and attributes and represents a tag element within the XML document or even the document itself. You can iterate over the XML tree to extract the data from within the XML file.

On the opposite side of the XMLParser we also have the XMLWriter class which can generate XML from the Element hierarachy thus allowing a developer to mutate (modify) the elements and save them to a writer stream.

=== Cached Data Service

The `CachedDataService` pretty useful, say you have an image stored locally as image X. Normally the `ImageDownloadService` will never check for update if it has a local cache of the image. This isn't a bad thing, its pretty efficient.

However, it might be important to update the image if it changed but you don't want to fetch the whole thing...

The cached data service will fetch data if it isn't cached locally and cache it. When you "refresh" it will send a special HTTP request that will only send back the data if it has been updated since the last refresh:

[source,java]
----
CachedDataService.register();
CachedData d = (CachedData)Storage.getInstance().readObject("LocallyCachedData");
 
if(d == null) {
  d = new CachedData();
  d.setUrl("http://....");
}
// check if there is a new version of this on the server
CachedDataService.updateData(d, new ActionListener() {
    public void actionPerformed(ActionEvent ev) {
        // invoked when/if the data arrives, we now have a fresh cache 
        Storage.getInstance().writeObject("LocallyCachedData", d);
    }
});
----

=== GZIP

Gzip is a very common compression format based on the lz algorithm, it’s used by web servers around the world to compress data.
 
Codename One supports `GZipInputStream` and `GZipOutputStream`, which allow you to compress data seamlessly into a stream and extract compressed data from a stream. This is very useful and can be apprlied to every arbitrary stream.

Codename One also features a `GZConnectionRequest`, which will automatically unzip an HTTP response if it is indeed gzipped. Notice that some devices (iOS) always request gzip’ed data and always decompress it for us, however in the case of iOS it doesn’t remove the gziped header. The `GZConnectionRequest` is aware of such behaviors so its better to use that when connecting to the network (if applicable).

By default `GZConnectionRequest` doesn't request gzipped data (only unzips it when its received) but its pretty easy to do so just add the HTTP header `Accept-Encoding: gzip` e.g.:

[source,java]
----
GZConnectionRequest con = new GZConnectionRequest();
con.addRequestHeader("Accept-Encoding", "gzip");
----

Do the rest as usual and you should have smaller responses by potential.

This capability isn’t in the global ConnectionRequest since it will increase the size of the distribution to everyone. If you do not need the gzip functionality the obfuscator will just strip it out during the compile process. 

=== Sockets

At this moment Codename One only supports TCP sockets. Server socket (listen/accept) is only on Android and the simulator
but not on iOS. You can check if Sockets are supported using the `Socket.isSupported()` and whether server sockets 
are supported using `Socket. isServerSocketSupported()`.

To use sockets you can use the `Socket.connect(String host, int port, SocketConnection eventCallback)` method. 

To listen on sockets you can use the `Socket.listen(int port, Class scClass)` method which will instantiate a 
`SocketConnection` instance (scClass is expected to be a subclass of `SocketConnection`) for every incoming 
connection.

This simple example allows you to create a server and a client assuming the device supports both:

[source,java]
----
public class MyApplication { 
    private Form current;
 
    public void init(Object context) {
        try {
            Resources theme = Resources.openLayered("/theme");
            UIManager.getInstance().setThemeProps(theme.getTheme(theme.getThemeResourceNames()[0]));
        } catch(IOException e){
            e.printStackTrace();
        }
    }
    
    public void start() {
        if(current != null){
            current.show();
            return;
        }
        final Form soc = new Form("Socket Test");
        Button btn = new Button("Create Server");
        Button connect = new Button("Connect");
        final TextField host = new TextField("127.0.0.1");
        btn.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent evt) {
                soc.addComponent(new Label("Listening: " + Socket.getIP()));
                soc.revalidate();
                Socket.listen(5557, SocketListenerCallback.class);
            }
        });
        connect.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent evt) {
                Socket.connect(host.getText(), 5557, new SocketConnection() {
                    @Override
                    public void connectionError(int errorCode, String message) {
                        System.out.println("Error");
                    }
 
                    @Override
                    public void connectionEstablished(InputStream is, OutputStream os) {
                        try {
                            int counter = 1;
                            while(isConnected()) {
                                os.write(("Hi: " + counter).getBytes());
                                counter++;
                                Thread.sleep(2000);
                            }
                        } catch(Exception err) {
                            err.printStackTrace();
                        }
                    }
                });
            }
        });
        soc.setLayout(new BoxLayout(BoxLayout.Y_AXIS));
        soc.addComponent(btn);
        soc.addComponent(connect);
        soc.addComponent(host);
        soc.show();
    }
 
    public static class SocketListenerCallback extends SocketConnection {
        private Label connectionLabel;
 
        @Override
        public void connectionError(int errorCode, String message) {
            System.out.println("Error");
        }
 
        private void updateLabel(final String t) {
            Display.getInstance().callSerially(new Runnable() {
                public void run() {
                    if(connectionLabel == null) {
                        connectionLabel = new Label(t);
                        Display.getInstance().getCurrent().addComponent(connectionLabel);
                    } else {
                        connectionLabel.setText(t);
                    }
                    Display.getInstance().getCurrent().revalidate();
                }
            });                        
        }
 
        @Override
        public void connectionEstablished(InputStream is, OutputStream os) {
            try {
                byte[] buffer = new byte[8192];
                while(isConnected()) {
                    int pending = is.available();
                    if(pending > 0) {
                        int size = is.read(buffer, 0, 8192);
                        if(size == -1) {
                            return;
                        }
                        if(size > 0) {
                            updateLabel(new String(buffer, 0, size));
                        }
                    } else {
                        Thread.sleep(50);
                    }
                }
            } catch(Exception err) {
                err.printStackTrace();
            }
        }        
    }
    
    public void stop() {
        current = Display.getInstance().getCurrent();
    }
    
    public void destroy() {
    } 
}
----
