NOTICE: Drawing is considered a low level API that might introduce some platform fragmentation.

=== Basics - Where & How Do I Draw Manually?

link:http://www.codenameone.com/javadoc/com/codename1/ui/Graphics.html[The Graphics class] is responsible 
for drawing basics, shapes, images and text, it is never instantiated by the developer and is always passed on by the 
Codename One API. 

You can gain access to a link:http://www.codenameone.com/javadoc/com/codename1/ui/Graphics.html[Graphics] 
object by doing one of the following:

* *Derive Component or a subclass of link:http://www.codenameone.com/javadoc/com/codename1/ui/Component.html[Component]* - 
within Component there are several methods that allow developers to modify the drawing behavior, notice that Form 
is a subclass of component and thus features all of these methods. These can be overridden to change the way the 
component is drawn:
** `paint(Graphics)` - invoked to draw the component, this can be overridden to draw the component from scratch.
** `paintBackground(Graphics)`/`paintBackgrounds(Graphics)` - these allow overriding the way the component background is painted although you would probably be better off implementing a painter (see below).
** `paintBorder(Graphics)` - allows overriding the process of drawing a border, notice that border drawing might differ based on the style of the component.
** `paintComponent(Graphics)` - allows painting only the components contents while leaving the default paint behavior to the style.
** `paintScrollbars(Graphics)`,`paintScrollbarX(Graphics)`,`paintScrollbarY(Graphics)` allows overriding the behavior of scrollbar painting.
* *Implement the painter interface*, this interface can be used as a `GlassPane` or a background painter.
+
The painter interface is a simple interface that includes 1 paint method, this is a useful way to allow developers to perform custom painting without subclassing `Component`. Painters can be chained together to create elaborate paint behavior by using the `PainterChain` class.
+
** *Glass pane* - a glass pane allows developers to paint on top of the form painting. This allows an overlay effect on top of a form.
+
For a novice it might seem that a glass pane is similar to overriding the Form’s paint method and drawing after `super.paint(g)` completed. This isn’t the case. 
When a component repaints (by invoking the `repaint()` method) only that component is drawn and `Form`’s `paint()` method wouldn’t be invoked. However, the glass pane painter is invoked for such cases and would work exactly as expected.
+
`Container` has a glass pane method called `paintGlass(Graphics)`, which can be overridden to provide a similar effect on a Container level. This is especially useful for complex containers such as Table which draws its lines using such a methodology.
+
** *Background painter* - the background painter is installed via the style, by default Codename installs a custom background painter of its own. Installing a custom painter allows a developer to completely define how the background of the component is drawn.

A paint method can be implemented by deriving a `Form` as such:

[source,java]
----
public MyForm {
  public void paint(Graphics g) {
       // red color
       g.setColor(0xff0000);

       // paint the screen in red
       g.fillRect(getX(), getY(), getWidth(), getHeight());

       // draw hi world in white text at the top left corner of the screen
       g.setColor(0xffffff);
       g.drawString(“Hi World”, getX(), getY());
  }
}
----

=== Images

Codename One has quite a few image types: loaded, RGB (builtin), RGB (Codename One), Mutable, 
`EncodedImage`,SVG, Multi-Image & Timeline. There are also `FileEncodedImage`, `FileEncodedImageAsync`, 
`StorageEncodedImage`/Async that will be covered in the IO section.

Here are the pros/cons and logic behind every image type and how it’s created:

* *Loaded Image* - this is the basic image you get when loading an image from the jar or network using 
`Image.createImage(String)`/`Image.createImage(InputStream)`/`Image.createImage(byte[], int, int)`.
+
In some platforms (e.g. MIDP) calling `getGraphics()` on an image like this will throw an exception (its immutable 
in MIDP terms), this is true for almost all other images as well.  This restriction might not apply for all platforms.
+
The image is encoded based on device logic and should be reasonably efficient.
+
* *RGB Image* (internal) - close cousin of the loaded image. This image is created using the method 
    `Image.createImage(int[], int, int)` and receives ARGB data forming the image. It is usually (although not always) 
    a high color image. Its more efficient than the Codename One RGB image but can't be modified, at least not 
    on the pixel level.
* *RGBImage (Codename One)* - constructed via the `RGBImage` constructors this image is effectively an 
    ARGB array that can be drawn by Codename One. On many platforms this is quite inefficient but for some 
    pixel level manipulations there is just no other way.
* *EncodedImage* - created via the encoded image static methods, the encoded image is effectively a loaded 
    image that is "hidden". When creating an encoded image only the PNG (or jpeg etc.) is loaded to an array in 
    RAM. Normally such images are very small relatively so they can be kept in memory without much effect. 
    When image information is needed (e.g. pixels, dimension etc.) the image is decoded into RAM and kept in a 
    weak/sort reference.
+
This allows the image to be cached for performance and allows the garbage collector to reclaim it when the 
memory becomes scarce. 
+
Encoded image is not final and can be derived to produce complex image fetching strategies such as lazily 
loading an image from the filesystem (read more about it in the IO section).
* *SVG* - SVG's can be loaded directly via Image.createSVG() if Image.isSVGSupported() returns true. When 
    adding SVG's via the Codename One Designer fallback images are produced for devices that do not support 
    SVG. The fallback images are effectively multi-images.
* *Multi-Image* - The multi-image is seamless to developers it is strictly a design time feature, during runtime 
    an EncodedImage is returned whenever a multi-image is used. In the Codename One Designer one can add 
    several images based on the DPI of the device (one of several predefined ranges). When loading the resource 
    file irrelevant images are skipped thus saving the additional memory.
+
Multi-images are ideal for icons or small artifacts that are hard to scale properly. They are not meant to replace 
things such as 9-image borders etc. since adapting them to every resolution or to device rotation isn't practical.
+
9-image borders use multi-images by default internally to keep their appearance more refined on the different DPI’s.
* *FontImage* - font image's allow using an icon font as if it was an image. You can specify the character, color and
size and then treat the `FontImage` as if its a regular image. The huge benefits are that the font image can adapt
to platform conventions in terms of color and easily scale to adapt to DPI.
* *Timeline* - Timeline's allow rudimentary animation and enable GIF importing using the Codename One Designer. 
    Effectively a timeline is a set of images that can be moved rotated, scaled & blended to provide interesting 
    animation effects. It can be created manually using the Timeline class.

All image types are mostly seamless to use and will just work with `drawImage` and various image related image 
API's for the most part with caveats on performance etc. For animation images the code must invoke images 
`animate()` method  (this is done automatically by Codename One when placing the image as a background or 
as an icon! You only need to do it if you invoke `drawImage` in code rather than use a builtin component).

All images might also be animated in theory e.g. my link:http://codenameone.blogspot.com/2010/05/animated-gifs-everywhere.html[gif implementation] 
returned animated gifs from the standard Loaded Image methods and this worked pretty seamlessly (since 
Icons's and backgrounds just work). To find out if an image is animated you need to use the `isAnimation()` 
method, currently SVG images are animated in MIDP but most of our ports don't support GIF animations by 
default (although it should be easy to add to some of them).

Performance and memory wise you should read the above carefully and be aware of the image types you use. 
The Codename One designer tries to conserve memory and be "clever" by using only encoded images, while 
these are great for low memory they are not as efficient as loaded images in terms of speed. Also when scaled 
these images have much larger overhead since they need to be converted to RGB, scaled and then a new 
image is created. Keeping all these things in mind when optimizing a specific UI is very important.

==== Understanding Encoded Images & Image Locking

To understand locking we first need to understand `EncodedImage`. `EncodedImage` stores the data of the 
image in RAM (png or JPEG data), which is normally pretty small, unlike the full-decoded image, which can 
take up to width X height X 4. When a user tries to draw an encoded image we check a `WeakReference` cache 
and if the image is cached then we show it otherwise we load the image, cache it then draw.

Naturally loading the image is more expensive so we want the images that are on the current form to remain in 
cache (otherwise GC will thrash a lot). That's where lock() kicks in, when `lock()` is active we keep a hard reference 
to the actual native image so it won't get GC'd. This REALLY improves performance! 
Internally we invoke this automatically for bg images, icons etc. which results in a huge performance boost. This 
makes sense since these images are currently showing so they will be in RAM anyway. However, if you use a 
complex renderer or custom drawing UI you should `lock()` your images where possible!

To verify that locking might be a problem you can launch the performance monitor tool, if you get log messages 
that indicate that an unlocked image was drawn you might have a problem.

==== Image Masking

Image masking allows us to manipulate images by changing the opacity of an image according to a mask image.
The mask image can be hardcoded or generated dynamically, it is then converted to a Mask object that can be 
applied to any image. Notice that the masking process is computationally intensive, it should be done once
and cached/saved.

The code below can convert an image to be rounded:

[source,java]
----
// its important the mask and the source image are of the same size
Image roundMask = Image.createImage(capturedImage.getWidth(), capturedImage.getHeight(), 0xff000000);

// we fill a white circle on a black background which will allow us to filter out the background and leave the circle
Graphics gr = roundMask.getGraphics();
gr.setColor(0xffffff);
gr.fillArc(0, 0, width, width, 0, 360);
Object mask = roundMask.createMask();

// captured image is now a rounded image
capturedImage = capturedImage.applyMask(mask);
----

==== URLImage

URLImage is an image created with a URL, it implicitly downloads and adapts the image in the given URL while 
caching it locally. The typical adapt process scales the image or crops it to fit into the same size which is a 
hard restriction because of the way URLImage is implemented.

The simple use case is pretty trivial:

[source,java]
----
Image i = URLImage.createToStorage(placeholder, "fileNameInStorage", "http://xxx/myurl.jpg", URLImage.RESIZE_SCALE);
----

Alternatively you can use the similar `URLImage.createToFileSystem` method instead of the Storage version.

This image can now be used anywhere a regular image will appear, it will initially show the placeholder image 
and then seamlessly replace it with the file after it was downloaded and stored. Notice that if you make changes
to the image itself (e.g. the `scaled` method) it will generate a new image which won't be able to fetch the actual 
image.

NOTICE: Since ImageIO is used to perform the operations of the adapter interface its required that ImageIO will work. 
It is currently working in JavaSE, Android, iOS & Windows Phone. It doesn't work on J2ME/Blackberry devices so if you 
pass an adapter instance on those platforms it will probably fail to perform its task.

If the file in the URL contains an image that is too big it will scale it to match the size of the placeholder precisely!
There is also  an option to fail if the sizes don't match. Notice that the image that will be saved is the scaled 
image, this means you will have very little overhead in downloading images that are the wrong size although you 
will get some artifacts.

The last argument is really quite powerful, its an interface called `URLImage.ImageAdapter` and you can implement 
it to adapt the downloaded image in any way you like. E.g. you can use an image mask to automatically create a 
rounded version of the downloaded image or to scale based on aspect ratio. We will probably add some tools to 
implement such functionality based on user demand.

To do this you can just override:

[source,java]
----
public EncodedImage adaptImage(EncodedImage downloadedImage, Image placeholderImage) 
----

In the adapter interface and just return the processed encoded image. If you do heavy processing (e.g. rounded edge images) 
you would need to convert the processed image back to an encoded image so it can be saved. You would then 
also want to indicate that this operation should run asynchronously via the appropriate method in the class.

If you need to download the file instantly and not wait for the image to appear before download initiates you can 
explicitly invoke the fetch() method which will asynchronously fetch the image from the network.

==== URLImage In Lists

The biggest problem with image download service is with lists. We decided to attack this issue at the core by 
integrating `URLImage` support directly into `GenericListCellRenderer` which means it will work with `MultiList`, 
`List` & `ContainerList`. To use this support just define the name of the component (name not UIID) to end with 
`_URLImage` and give it an icon to use as the placeholder. This is easy to do in the multilist by changing the 
name of icon to `icon_URLImage` then using this in the data:

[source,java]
----
map.put("icon_URLImage", urlToActualImage); 
----

Make sure you also set a "real" icon to the entry in the GUI builder or in handcoded applications. This is important 
since the icon will be implicitly extracted and used as the placeholder value. Everything else should be handled 
automatically. You can use `setDefaultAdapter` & `setAdapter` on the generic list cell renderer to install adapters 
for the images. The default is a scale adapter although we might change that to scale fill in the future. 

=== Glass Pane

The `GlassPane `in Codename One is inspired by the Swing `GlassPane` & layered pane with quite a few twists. 
We tried to imagine how Swing developers would have implemented the glass pane knowing what they do now 
about painters and Swings learning curve. But I'm getting ahead of myself, what is the glass pane?

A typical Codename One application is essentially composed of 3 layers (this is a gross simplification though), 
the bg painters are responsible for drawing the background of all components including the main form. The 
component draws its own content (which might overrule the painter) and the glass pane paints last...

Essentially the glass pane is a painter that allows us to draw an overlay on top of the Codename One application. 
Initially we didn't think we need a glass pane, we used to suggest that people should override the form's paint() 
method to reach the same result. Feel free to try and guess why this failed before reading the explanation in the 
next paragraph.

Overriding the paint method of a form worked initially, when you enter a form this behaves just as you would 
expect. However, when modifying an element within the form only that element gets repainted not the entire 
form! So if I had a form with a Button and text drawn on top using the Form's paint method it would get erased 
whenever the button got focus.

That's good for the forms paint method, calling the forms paint method would be REALLY expensive for every 
little thing that occurs in Codename One. However, we do want overlays for some things and we don't need to 
repaint every component in the screen to get them. The glass pane is called whenever a component gets painted, 
it only paints within the clipping region of the component hence it won't break the rest of the glass pane.

The painter chain is a tool that allows us to chain several painters together to perform different logistical tasks 
such as a validation painter coupled with a fade out painter. The sample below shows a crude validation panel 
that allows us to draw error icons next to components while exceeding their physical bounds as is common in 
many user interfaces

[source,java]
----
public class ValidationPane implements Painter {
 private Vector components = new Vector();
 private static Image error;
 public ValidationPane(Form parentForm) {
     try {
         if(error == null) {
             error = Image.createImage("/error.png");
         }
     } catch (IOException ex) {
         ex.printStackTrace();
     }
PainterChain.installGlassPane(parentForm, this);
 }

 public void paint(Graphics g, Rectangle rect) {
     for(int iter = 0 ; iter < components.size() ; iter++) {
         Component c = (Component) components.elementAt(iter);
         if(c == null) {
             components.removeElementAt(iter);
             continue;
         }
         Object p = c.getClientProperty(VALIDATION_PROP);
         int x = c.getAbsoluteX();
         int y = c.getAbsoluteY();
         x -= error.getWidth() / 2;
         y += c.getHeight() - error.getHeight() / 2;             
         g.drawImage(error, x, y);
     }
 }

 public void addInvalid(Component c) {
     components.addElement(c);
 }

 public void removeInvalid(Component c) {
     components.removeElement(c);
 } 
}
----

=== Shapes & Transforms

The graphics API provides a high performance shape API that allows drawing arbitrary shapes by defining 
paths and curves and caching the shape drawn in the GPU.

=== Device Support

[cols="7*"]
|===
|API
|Simulator
|Android
|iOS 
|JME
|Windows Phone
|BlackBerry 

| Shapes 
| Yes 
| Yes 
| Yes 
| - 
| - 
| - 

| 2D Transforms 
| Yes 
| Yes 
| Yes 
| - 
| - 
| - 

| 3D Transforms 
| - 
| Yes 
| Yes 
| - 
| - 
| -
|===

=== A 2D Drawing App

We can demonstrate shape drawing with a simple example of a drawing app, that allows the user to tap the screen to draw a contour picture.  
The app works by simply keeping a link:http://www.codenameone.com/javadoc/com/codename1/ui/geom/GeneralPath.html[GeneralPath] 
in memory, and continually adding points as bezier curves.  Whenever a point is added, the path is redrawn to the screen.

The center of the app is the `DrawingCanvas` class, which extends link:http://www.codenameone.com/javadoc/com/codename1/ui/Component.html[Component].  

[source,java]
----
public class DrawingCanvas extends Component {
    GeneralPath p = new GeneralPath();
    int strokeColor = 0x0000ff;
    int strokeWidth = 10;

    public void addPoint(float x, float y){
        // To be written
    }
    
    @Override
    protected void paintBackground(Graphics g) {
        super.paintBackground(g);
            Stroke stroke = new Stroke(
                strokeWidth, 
                Stroke.CAP_BUTT, 
                Stroke.JOIN_ROUND, 1f
            );
            g.setColor(strokeColor);
            
            // Draw the shape
            g.drawShape(p, stroke);
        
    }

    @Override
    public void pointerPressed(int x, int y) {
        addPoint(x-getParent().getAbsoluteX(), y-getParent().getAbsoluteY());
    }
}
----

Conceptually this is very basic component.  We will be overriding the 
link:http://www.codenameone.com/javadoc/com/codename1/ui/Component.html#paintBackground(com.codename1.ui.Graphics)[`paintBackground()`] 
method to draw the path.  We keep a reference to a link:http://www.codenameone.com/javadoc/com/codename1/ui/geom/GeneralPath.html[`GeneralPath`] 
object (which is the concrete implementation of the `Shape` interface in Codename One) to store each successive 
point in the drawing.  We also parametrize the stroke width and color.

The implementation of the `paintBackground()` method (shown above) should be fairly straight forward.  It creates 
a stroke of the appropriate width, and sets the color on the graphics context.  Then it calls `drawShape()` to render the path of points.


==== Implementing `addPoint()`

The addPoint method is designed to allow us to add points to the drawing.  A simple implementation that uses 
straight lines rather than curves might look like this:

[source,java]
----
private float lastX = -1;
private float lastY = -1;

public void addPoint(float x, float y) {
    if (lastX == -1) {
        // this is the first point... don't draw a line yet
        p.moveTo(x, y);
    } else {
        p.lineTo(x, y);
    }
    lastX = x;
    lastY = y;

    repaint();
}
----

We introduced a couple house-keeping member vars (`lastX` and `lastY`) to store the last point that was added 
so that we know whether this is the first tap or a subsequent tap.  The first tap triggers a `moveTo()` call, whereas 
subsequent taps trigger `lineTo()` calls, which draw lines from the last point to the current point.

A drawing might look like this:

image::img/developer-guide/:lineto-example.png[]

==== Using Bezier Curves

Our previous implementation of addPoint() used lines for each segment of the drawing.  Let's make an adjustment 
to allow for smoother edges by using quadratic curves instead of lines.

Codename One's GeneralPath class includes two methods for drawing curves:

1. link:http://www.codenameone.com/javadoc/com/codename1/ui/geom/GeneralPath.html#quadTo(float,%20float,%20float,%20float)[`quadTo()`] : 
        Appends a quadratic bezier curve.  It takes 2 points: a control point, and an end point. 
2. link:http://www.codenameone.com/javadoc/com/codename1/ui/geom/GeneralPath.html#curveTo(float,%20float,%20float,%20float,%20float,%20float)[`curveTo()`] : 
        Appends a cubic bezier curve, taking 3 points:  2 control points, and an end point.

See the link:http://www.codenameone.com/javadoc/com/codename1/ui/geom/GeneralPath.html[General Path javadocs] for the full API.

We will make use of the link:http://www.codenameone.com/javadoc/com/codename1/ui/geom/GeneralPath.html#quadTo(float,%20float,%20float,%20float)[`quadTo()`] 
method to append curves to the drawing as follows:

[source,java]
----
private boolean odd=true;
public void addPoint(float x, float y){
    if ( lastX == -1 ){
        p.moveTo(x, y);
        
    } else {
        float controlX = odd ? lastX : x;
        float controlY = odd ? y : lastY;
        p.quadTo(controlX, controlY, x, y);
    }
    odd = !odd;
    lastX = x;
    lastY = y;
    repaint();
}
----

This change should be fairly straight forward except, perhaps, the business with the `odd` variable.  Since 
quadratic curves require two points (in addition to the implied starting point), we can't simply take the last tap 
point and the current tap point.  We need a point between them to act as a control point.  This is where we get 
the curve from.   The control point works by exerting a sort of "gravity" on the line segment, to pull the line towards 
it.  This results in the line being curved.  I use the `odd` marker to alternate the control point between positions 
above the line and below the line.

A drawing from the resulting app looks like:

image::img/developer-guide/quadto-example.png[]


==== Detecting Platform Support

The `DrawingCanvas` example is a bit naive in that it assumes that the device supports the shape API.  If I were 
to run this code on a device that doesn't support the Shape API, it would just draw a blank canvas where I 
expected my shape to be drawn.  You can fall back gracefully if you make use of the 
link:http://www.codenameone.com/javadoc/com/codename1/ui/Graphics.html#isShapeSupported()[`Graphics.isShapeSupported()`] method.  E.g.

[source,java]
----
@Override
protected void paintBackground(Graphics g) {
    super.paintBackground(g);
    if ( g.isShapeSupported() ){
       // do my shape drawing code here
    } else {
        // draw an alternate representation for device
        // that doesn't support shapes.
        // E.g. you could defer to the Pisces
        // library in this case
    }
    
}
----

=== Transforms

The `Graphics` class has included limited support for 2D transformations for some time now including scaling, rotation, and translation:

* `scale(x,y)` : Scales drawing operations by a factor in each direction.
* `translate(x,y)` : Translates drawing operations by an offset in each direction.
* `rotate(angle)` : Rotates about the origin.
* `rotate(angle, px, py)` : Rotates about a pivot point.

NOTE: `scale()` and `rotate()` methods are only available on platforms that support Affine transforms.  See table X for a compatibility list.

==== Device Support

As of this writing, not all devices support transforms (i.e. `scale()` and `rotate()`).  The following is a list of platforms 
and their respective levels of support.

[cols="2*"]
|===
|Platform
|Affine Supported

| Simulator
| Yes

| iOS
| Yes

| Android
| Yes

| J2ME
| No

| BlackBerry (4.2 & 5)
| No

| Windows Phone
| No
|===


You can check if a particular `Graphics` context supports rotation and scaling using the `isAffineSupported()` method.

e.g.

[source,java]
----
public void paint(Graphics g){
    if ( g.isAffineSupported() ){
        // Do something that requires rotation and scaling

    } else {
        // Fallback behaviour here
    }
}
----

=== Example: Drawing an Analog Clock

In the following sections, I will implement an analog clock component.  This will demonstrate three key concepts 
in Codename One's graphics:

1. Using the `GeneralPath` class for drawing arbitrary shapes.
2. Using `Graphics.translate()` to translate our drawing position by an offset.
3. Using `Graphics.rotate()` to rotate our drawing position.

There are three separate things that need to be drawn in a clock:

1. **The tick marks**.  E.g. most clocks will have a tick mark for each second, larger tick marks for each hour, and 
sometimes even larger tick marks for each quarter hour.
2. **The numbers**.  We will draw the clock numbers (1 through 12) in the appropriate positions.
3. **The hands**. We will draw the clock hands to point at the appropriate points to display the current time.

==== The AnalogClock Component

Our clock will extend the `Component` class, and override the `paintBackground()` method to draw the clock as follows:

[source,java]
----
public class AnalogClock extends Component {
    Date currentTime = new Date();
    
    @Override
    public void paintBackground(Graphics g) {
        // Draw the clock in this method
    }
}
----

==== Setting up the Parameters

Before we actually draw anything, let's take a moment to figure out what values we need to know in order to 
draw an effective clock.  Minimally, we need two values:

1. The center point of the clock.
2. The radius of the clock.

In addition, I am adding the following parameters to to help customize how the clock is rendered:

1. *The padding* (i.e. the space between the edge of the component and the edge of the clock circle.
2. *The tick lengths*.  I will be using 3 different lengths of tick marks on this clock. The longest ticks will be 
    displayed at quarter points (i.e. 12, 3, 6, and 9).  Slightly shorter ticks will be displayed at the five-minute marks 
    (i.e. where the numbers appear), and the remaining marks (corresponding with seconds) will be quite short.


[source,java]
----
// Hard code the padding at 10 pixels for now
double padding = 10;

// Clock radius
double r = Math.min(getWidth(), getHeight())/2-padding;

// Center point.
double cX = getX()+getWidth()/2;
double cY = getY()+getHeight()/2;

//Tick Styles
int tickLen = 10;  // short tick
int medTickLen = 30;  // at 5-minute intervals
int longTickLen = 50; // at the quarters
int tickColor = 0xCCCCCC;
Stroke tickStroke = new Stroke(2f, Stroke.CAP_BUTT, Stroke.JOIN_ROUND, 1f);
----

==== Drawing the Tick Marks

For the tick marks, we will use a single `GeneralPath` object, making use of the `moveTo()` and `lineTo()` methods 
to draw each individual tick.

[source,java]
----
// Draw a tick for each "second" (1 through 60)
for ( int i=1; i<= 60; i++){
    // default tick length is short
    int len = tickLen;
    if ( i % 15 == 0 ){
        // Longest tick on quarters (every 15 ticks)
        len = longTickLen;
    } else if ( i % 5 == 0 ){
        // Medium ticks on the '5's (every 5 ticks)
        len = medTickLen;
    }
    
    double di = (double)i; // tick num as double for easier math
    
    // Get the angle from 12 O'Clock to this tick (radians)
    double angleFrom12 = di/60.0*2.0*Math.PI;
    
    // Get the angle from 3 O'Clock to this tick
        // Note: 3 O'Clock corresponds with zero angle in unit circle
        // Makes it easier to do the math.
    double angleFrom3 = Math.PI/2.0-angleFrom12;
    
    // Move to the outer edge of the circle at correct position
    // for this tick.
    ticksPath.moveTo(
            (float)(cX+Math.cos(angleFrom3)*r),
            (float)(cY-Math.sin(angleFrom3)*r)
    );
    
    // Draw line inward along radius for length of tick mark
    ticksPath.lineTo(
            (float)(cX+Math.cos(angleFrom3)*(r-len)),
            (float)(cY-Math.sin(angleFrom3)*(r-len))
    );
}

// Draw the full shape onto the graphics context.
g.setColor(tickColor);
g.drawShape(ticksPath, tickStroke);
----

TIP: This example uses a little bit of trigonometry to calculate the `(x,y)` coordinates of the tick marks based on 
the angle and the radius.  If math isn't your thing, don't worry.  This example just makes use of the identities: `x=r*cosθ` and `y=r*sinθ`.

At this point our clock should include a series of tick marks orbiting a blank center as shown below:

image::img/developer-guide/tick_marks.png[]

==== Drawing the Numbers

The `Graphics.drawString(str, x, y)` method allows you to draw text at any point of a component.  The tricky part 
here is calculating the correct `x` and `y` values for each string so that the number appears in the correct location.

For the purposes of this tutorial, we will use the following strategy.  For each number (1 through 12):

1.  Use the `Graphics.translate(x,y)` method to apply a translation from the clock's center point to the point where the number should appear.
2. Draw number (using `drawString()`) at the clock's center.  It should be rendered at the correct point due to our translation.
3. Invert the translation performed in step 1.

[source,java]
----
for ( int i=1; i<=12; i++){
    // Calculate the string width and height so we can center it properly
    String numStr = ""+i;
    int charWidth = g.getFont().stringWidth(numStr);
    int charHeight = g.getFont().getHeight();
    
    double di = (double)i;  // number as double for easier math
    
    // Calculate the position along the edge of the clock where the number should
    // be drawn
     // Get the angle from 12 O'Clock to this tick (radians)
    double angleFrom12 = di/12.0*2.0*Math.PI;
    
    // Get the angle from 3 O'Clock to this tick
        // Note: 3 O'Clock corresponds with zero angle in unit circle
        // Makes it easier to do the math.
    double angleFrom3 = Math.PI/2.0-angleFrom12;
    
    // Get diff between number position and clock center
    int tx = (int)(Math.cos(angleFrom3)*(r-longTickLen));
    int ty = (int)(-Math.sin(angleFrom3)*(r-longTickLen));
    
    // For 6 and 12 we will shift number slightly so they are more even
    if ( i == 6 ){
        ty -= charHeight/2;
    } else if ( i == 12 ){
        ty += charHeight/2;
    }
    
    // Translate the graphics context by delta between clock center and
    // number position
    g.translate(
            tx,
            ty
    );
    
    
    // Draw number at clock center.
    g.drawString(numStr, (int)cX-charWidth/2, (int)cY-charHeight/2);
    
    // Undo translation
    g.translate(-tx, -ty);
    
}
----

NOTE: This example is, admittedly, a little contrived to allow for a demonstration of the `Graphics.translate()` method.  
We could have just as easily passed the exact location of the number to `drawString()` rather than draw at the clock 
center and translate to the correct location.


Now, we should have a clock with tick marks _and_ numbers as shown below:

image::img/developer-guide/numbers.png[]


==== Drawing the Hands

The clock will include three hands:  Hour, Minute, and Second.  We will use a separate `GeneralPath` object 
for each hand.  For the positioning/angle of each, I will employ the following strategy:

1. Draw the hand at the clock center pointing toward `12` (straight up).
2. Translate the hand slightly down so that it overlaps the center.
3. Rotate the hand at the appropriate angle for the current time, using the clock center as a pivot point.

*Drawing the Second Hand*:

For the "second" hand, we will just use a simple line from the clock center to the inside edge of the medium tick 
mark at the 12 o'clock position.

[source,java]
----
GeneralPath secondHand = new GeneralPath();
secondHand.moveTo((float)cX, (float)cY);
secondHand.lineTo((float)cX, (float)(cY-(r-medTickLen)));
----

And we will translate it down slightly so that it overlaps the center.  This translation will be performed on the 
`GeneralPath` object directly rather than through the Graphics context:

[source,java]
----
Shape translatedSecondHand = secondHand.createTransformedShape(
    Transform.makeTranslation(0f, 5)
);
----

*Rotating the Second Hand:*:

The rotation of the second hand will be performed in the Graphics context via the `rotate(angle, px, py)` method.  
This requires us to calculate the angle.  The `px` and `py` arguments constitute the pivot point of the rotation, 
which, in our case will be the clock center.

WARNING: The rotation pivot point is expected to be in absolute screen coordinates rather than relative 
coordinates of the component.  Therefore we need to get the absolute clock center position in order to perform the rotation.

[source,java]
----
// Calculate the angle of the second hand
Calendar calendar = Calendar.getInstance(TimeZone.getDefault());
double second = (double)(calendar.get(Calendar.SECOND));
double secondAngle = second/60.0*2.0*Math.PI;

// Get absolute center position of the clock
double absCX = getAbsoluteX()+cX-getX();
double absCY = getAbsoluteY()+cY-getY();

g.rotate((float)secondAngle, (int)absCX, (int)absCY);
g.setColor(0xff0000);
g.drawShape(
        translatedSecondHand, 
        new Stroke(2f, Stroke.CAP_BUTT, Stroke.JOIN_BEVEL, 1f)
);
g.resetAffine();
----

NOTE: Remember to call `resetAffine()` after you're done with the rotation, or you will see some unexpected 
results on your form.

*Drawing the Minute And Hour Hands*:

The mechanism for drawing the hour and minute hands is largely the same as for the minute hand.  There are a 
couple of added complexities though:

1. We'll make these hands trapezoidal, and almost triangular rather than just using a simple line.  Therefore the 
`GeneralPath` construction will be slightly more complex.
2. Calculation of the angles will be slightly more complex because they need to take into account multiple 
parameters.  E.g. The hour hand angle is informed by both the hour of the day and the minute of the hour.

The remaining drawing code is as follows:

[source,java]
----
// Draw the minute hand
GeneralPath minuteHand = new GeneralPath();
minuteHand.moveTo((float)cX, (float)cY);
minuteHand.lineTo((float)cX+6, (float)cY);
minuteHand.lineTo((float)cX+2, (float)(cY-(r-tickLen)));
minuteHand.lineTo((float)cX-2, (float)(cY-(r-tickLen)));
minuteHand.lineTo((float)cX-6, (float)cY);
minuteHand.closePath();

// Translate the minute hand slightly down so it overlaps the center
Shape translatedMinuteHand = minuteHand.createTransformedShape(
    Transform.makeTranslation(0f, 5)
);

double minute = (double)(calendar.get(Calendar.MINUTE)) + 
        (double)(calendar.get(Calendar.SECOND))/60.0;

double minuteAngle = minute/60.0*2.0*Math.PI;

// Rotate and draw the minute hand
g.rotate((float)minuteAngle, (int)absCX, (int)absCY);
g.setColor(0x000000);
g.fillShape(translatedMinuteHand);
g.resetAffine();


// Draw the hour hand
GeneralPath hourHand = new GeneralPath();
hourHand.moveTo((float)cX, (float)cY);
hourHand.lineTo((float)cX+4, (float)cY);
hourHand.lineTo((float)cX+1, (float)(cY-(r-longTickLen)*0.75));
hourHand.lineTo((float)cX-1, (float)(cY-(r-longTickLen)*0.75));
hourHand.lineTo((float)cX-4, (float)cY);
hourHand.closePath();

Shape translatedHourHand = hourHand.createTransformedShape(
    Transform.makeTranslation(0f, 5)
);

//Calendar cal = Calendar.getInstance().get
double hour = (double)(calendar.get(Calendar.HOUR_OF_DAY)%12) + 
        (double)(calendar.get(Calendar.MINUTE))/60.0;

double angle = hour/12.0*2.0*Math.PI;
g.rotate((float)angle, (int)absCX, (int)absCY);
g.setColor(0x000000);
g.fillShape(translatedHourHand);
g.resetAffine();
----


==== The Final Result

At this point, we have a complete clock as shown below:

image::img/developer-guide/final.png[]

==== Animating the Clock

The current clock component is cool, but it is static.  It just displays the time at the point the clock was created.  
We discussed low level animations in the animation section of the guide, here we will show a somewhat more elaborate
example.

In order to animate our clock so that it updates once per second, we only need to do two things:

1. Implement the `animate()` method to indicate when the clock needs to be updated/re-drawn.
2. Register the component with the form so that it will receive animation "pulses".

The `animate()` method in the `AnalogClock` class:

[source,java]
----
Date currentTime = new Date();
long lastRenderedTime = 0;

@Override
public boolean animate() {
    if ( System.currentTimeMillis()/1000 != lastRenderedTime/1000){
        currentTime.setTime(System.currentTimeMillis());
        return true;
    }
    return false;
}
----

This method will be invoked on each "pulse" of the EDT. It checks the last time the clock was rendered and returns 
`true` only if the clock hasn't been rendered in the current "time second" interval.  Otherwise it returns false.  This 
ensures that the clock will only be redrawn when the time changes.  

=== Starting and Stopping the Animation

Animations can be started and stopped via the `Form.registerAnimated(component)` and 
`Form.deregisterAnimated(component)` methods.  We chose to encapsulate these calls in `start()` and `stop()` 
methods in the component as follows:

[source,java]
----
public void start(){
    getComponentForm().registerAnimated(this);
}

public void stop(){
    getComponentForm().deregisterAnimated(this);
}
----

So the code to instantiate the clock, and start the animation would be something like:

[source,java]
----
AnalogClock clock = new AnalogClock();
parent.addComponent(clock);
clock.start();
----

=== The Coordinate System

The Codename One coordinate system follows the example of Swing (and many other - but not all- graphics 
libraries) and places the origin in the upper left corner of the screen.  X-values grow to the right, and Y-values 
grow downward as illustrated below:

image::img/developer-guide/coordinate_system.gif[]

Therefore the screen origin is at the top left corner of the screen.  Given this information, consider the method 
call on the `Graphics` context `g`:

[source,java]
----
g.drawRect(10,10, 100, 100);
----

Where would this rectangle be drawn on the screen?  

If you answered something something like "10 pixels from the top, and 10 pixels from the left of the screen", 
you _might_ be right.  It depends on whether the graphics has a translation or transform applied to it.  If there is 
currently a translation of `(20,20)` (i.e. 20 pixels to the right, and 20 pixels down), then the rectangle would be 
rendered at `(30, 30)`.

You can always find out the current translation of the graphics context using the `Graphics.getTranslateX()` 
and `Graphics.getTranslateY()` methods:

[source,java]
----
// Find out the current translation
int currX = g.getTranslateX();
int currY = g.getTranslateY();

// Reset the translation to zeroes
g.translate(-currX, -currY);

// Now we are working in absolute screen coordinates
g.drawRect(10, 10, 100, 100);

// This rectangle should now be drawn at the exact screen
// coordinates (10,10).

//Restore the translation
g.translate(currX, currY);
----

NOTE: This example glosses over issues such as clipping and transforms which may cause it to not work as you 
expect.  E.g. When painting a component inside its `paint()` method, there is a clip applied to the context so that 
only the content you draw within the bounds of the component will be seen.

If, in addition, there is a transform applied that rotates the context 45 degrees clockwise, then the rectangle will 
be drawn at a 45 degree angle with its top left corner somewhere on the left edge of the screen.

Luckily you usually don't have to worry about the exact screen coordinates for the things you paint.  Most of the 
time, you will only be concerned with relative coordinates.

==== Relative Coordinates

Usually, when you are drawing onto a Graphics context, you are doing so within the context of a Component's 
`paint()` method (or one of its variants).  In this case, you generally don't care what the exact screen coordinates 
are of your drawing.  You are only concerned with their relative location within the coordinate.  You can leave 
the positioning (and even sizing) of the coordinate up to Codename One.  Thank you for reading.

To demonstrate this, let's create a simple component called `Rectangle` component, that simply draws a 
rectangle on the screen.  We will use the component's position and size to dictate the size of the rectangle to be 
drawn.  And we will keep a 5 pixel padding between the edge of the component and the edge of our rectangle.

[source,java]
----
class RectangleComponent extends Component {
    public void paint(Graphics g){
        g.setColor(0x0000ff);
        g.drawRect(getX()+5, getY()+5, getWidth()-10, getHeight()-10);
    }
}
----

The result is as follows:

image::img/developer-guide/rectangle_component1.png[]

NOTE: The `x` and `y` coordinates that are passed to the `drawRect(x,y,w,h)` method are relative to the 
component's _parent’s_ origin -- *not the component itself .. its parent.*  This is why we the _x_ position is `getX()+5` 
and not just _5_.

==== Transforms and Rotations

Unlike the Graphics `drawXXX` primitives, methods for setting transformations, including `scale(x,y)` and 
`rotate(angle)`, are always applied in terms of screen coordinates.  This can be confusing at first, because you 
may be unsure whether to provide a relative coordinate or an absolute coordinate for a given method.

The general rule is:

1. *All coordinates passed to the drawXXX() and fillXXX() methods will be subject to the graphics context's 
transform and translation settings*.
2. *All coordinates passed to the context's transformation settings are considered to be screen coordinates, and 
are not subject to current transform and translation settings*.

Let's take our `RectangleComponent` as an example.  Suppose we want to rotate the rectangle by 45 degrees, 
our first attempt might look something like:

[source,java]
----
    class RectangleComponent extends Component {

        @Override
        protected Dimension calcPreferredSize() {
            return new Dimension(250,250);
        }

        public void paint(Graphics g) {
            g.setColor(0x0000ff);
            g.rotate((float) (Math.PI / 4.0));
            g.drawRect(getX() + 5, getY() + 5, getWidth() - 10, getHeight() - 10);
            g.rotate(-(float) (Math.PI / 4.0));
        }
    }

    
----

TIP: When performing rotations and transformations inside a `paint()` method, always remember to revert your 
transformations at the end of the method so that it doesn't pollute the rendering pipeline for subsequent components.

The behaviour of this rotation will vary based on where the component is rendered on the screen.  To 
demonstrate this, let's try to place five of these components on a form inside a BorderLayout and see how it looks:

[source,java]
----
    class MyForm extends Form {

        public MyForm() {
            super("Rectangle Rotations");
            for ( int i=0; i< 10; i++ ){
                this.addComponent(new RectangleComponent());
            }
        }
    }
----

The result is as follows:

image::img/developer-guide/rotation1.png[]

This may not be an intuitive outcome since we drew 10 rectangle components, be we only see a portion of one 
rectangle.  The reason is that the `rotate(angle)` method uses the screen origin as the pivot point for the rotation.  
Components nearer to this pivot point will experience a less dramatic effect than components farther from it. In 
our case, the rotation has caused all rectangles except the first one to be rotated outside the bounds of their 
containing component - so they are being clipped. A more sensible solution for our component would be to place 
the rotation pivot point somewhere inside the component.  That way all of the components would look the same.  
Some possibilities would be:

Top Left Corner:

[source,java]
----
        public void paint(Graphics g) {
            g.setColor(0x0000ff);
            g.rotate((float)(Math.PI/4.0), getAbsoluteX(), getAbsoluteY());
            g.drawRect(getX() + 5, getY() + 5, getWidth() - 10, getHeight() - 10);
            g.rotate(-(float) (Math.PI / 4.0), getAbsoluteX(), getAbsoluteY());
        }
----

image::img/developer-guide/rotation2.png[]

Center:

[source,java]
----
public void paint(Graphics g) {
    g.setColor(0x0000ff);
    g.rotate(
        (float)(Math.PI/4.0), 
        getAbsoluteX()+getWidth()/2, 
        getAbsoluteY()+getHeight()/2
    );
    g.drawRect(getX() + 5, getY() + 5, getWidth() - 10, getHeight() - 10);
    g.rotate(
        -(float)(Math.PI/4.0), 
        getAbsoluteX()+getWidth()/2, 
        getAbsoluteY()+getHeight()/2
    );
}
----

image::img/developer-guide/rotation3.png[]

You could also use the `Graphics.setTransform()` class to apply rotations and other complex transformations 
(including 3D perspective transforms), but I'll leave that for its own topic as it is a little bit more complex.


==== Event Coordinates

The coordinate system and event handling are closely tied. You can listen for touch events on a component by 
overriding the `pointerPressed(x,y)` method.  The coordinates received in this method will be *absolute screen 
coordinates*, so you may need to do some conversions on these coordinates before using them in your `drawXXX()` 
methods.

E.g. a `pointerPressed()` callback method can look like this:

[source,java]
----
public void pointerPressed(int x, int y) {
    addPoint(x-getParent().getAbsoluteX(), y-getParent().getAbsoluteY());
}
----

In this case we translated these points so that they would be relative to the origin of the parent component.  
This is because the `drawXXX()` methods for this component take coordinates relative to the parent component.
