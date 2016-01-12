This chapter covers the components of Codename One, not all are covered but it tries to go deeper than the link:http://www.codenameone.com/javadoc/[JavaDocs].

=== Container

The Codename One container is a base class for many high level components; a container is basically a component that can contain other components. That is all.

Every component has a parent container that can be null if it isn’t within a container at the moment or is a top-level container. A container can have many children.

Components are arranged in containers using layout managers which are just algorithms to determine the flow within a specific container.

You can read more about layout managers in the section below dedicated to layout managers. The default layout of a Container is flow layout, which is useful for simple types of layouts but problematic with many scenarios. We recommend you read about this in the layout manager section.

=== Composite Components

Codename One components share a very generic hierarchy of inheritance e.g. Button derives from Label and thus receives all its abilities.

However, some components are composites and derive from the Container class. E.g. the Multi-Button is a composite button that derives from Container but acts as a button externally. Normally this is pretty seamless for the developer with a few things to keep in mind.

You should not use the Container derived methods on such a composite component.
You can’t cast it to the type that it relates to e.g. you can’t cast MultiButton to Button.

=== Form

The top-level container of Codename One, Form derives container and it is effectively the element we “show”. Only one form can be visible at any given time and we can get the currently visible form using the code:

[source,java]
----
Form currentForm = Display.getInstance().getCurrent();
----

A form is a unique container in the sense that it has a title, a content area and optionally a menu/menu bar area. When invoking methods such as add/removeComponent on a form you are in fact invoking something that looks like:

[source,java]
----
myForm.getContentPane().addComponent(...);
----

Which makes sense since a form is really just a Container that has a border layout, its north section is occupied by the title area and its south section by the optional menu bar. The center (which stretches) is the content pane. The content pane is where you place all your components.

image::img/developer-guide/form-layout-graphic.png[Form layout graphic]
 
There is one important piece missing from this image which is the glass pane (more on that soon), but basically you can see that every form has space allocated for the title/menu bar. If you don’t set the title if won’t show up (its size will be zero) but it will still be there. The same isn’t always true for the case of the menu bar which can vary significantly. Effectively the section that matters is the content pane, so the form tries to do the “right thing” by pretending to be the content pane. However, this isn’t always seamless and sometimes code needs to just invoke `getContentPane()` in order to work directly with the container.

In addition to this the form has a layer on top of the content pane that is added implicitly when you invoke `getLayeredPane()`. This is a container that is placed on top of the content pane and allows you to place a component over another. Notice that you still need to place components using layout managers in order to get them to appear in the right place when using the layered pane.

Form’s have an additional layer painted on top of them called the glass pane, this allows developers to overlay UI on top of existing UI and paint as they see fit. This is useful for things that provide notification but don’t want to intrude with application functionality.

=== Dialog

A dialog is a special kind of form that can occupy only a portion of the screen, it also has the additional 
functionality of the modal show method. When showing a dialog we have two basic options modless and modal. 
Modal dialogs (the default) block the current EDT thread until the dialog is dismissed (to understand how they do 
it read about `invokeAndBlock`).   

Modal dialogs are an extremely useful way to prompt the used since the code has the users response on the 
next line of execution promoting a very linear way of coding.
The dialog class contains multiple static helper methods to quickly show user notifications, but also allows a 
developer to create a dialog instance, add information to its content pane and show the dialog. When showing a 
dialog in this way you can either ask Codename One to position the dialog in a specific general location (taken 
from the `BorderLayout` concept for locations) or position it by spacing it (in pixels) from the 4 edges of the screen. 

=== InteractionDialog

image::img/developer-guide/not-a-dialog-again-1.png[Interaction Dialog]
Dialogs in Codename One can be modal or modless, the former blocks the calling thread and the latter does not.
However, there is another definition to those terms: A modal dialog blocks access to the rest of the UI while a
modless dialog "floats" on top of the UI.
  
In that sense all dialogs in Codename One are modal; they block the parent form since they are effectively just forms 
that show the "parent" in their background. The `InteractionDialog` has an API that is very similar to the Dialog API 
but unlike dialog it never blocks anything. Neither the calling thread nor the UI.

`InteractionDialog` is really just a container that is positioned within the layered pane. Notice that because of that 
design you can have only one such dialog at the moment and if you add something else to the layered pane you 
might run into trouble.

Using the interaction dialog is be pretty trivial and very similar to dialog:

[source,java]
----
final InteractionDialog dlg = new InteractionDialog("Hello");
dlg.setLayout(new BorderLayout());
dlg.addComponent(BorderLayout.CENTER, new Label("Hello Dialog"));
Button close = new Button("Close");
close.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent evt) {
        dlg.dispose();
    }
});
dlg.addComponent(BorderLayout.SOUTH, close);
Dimension pre = dlg.getContentPane().getPreferredSize();
dlg.show(0, 0, Display.getInstance().getDisplayWidth() - (pre.getWidth() + pre.getWidth() / 6), 0);
----

This will show the dialog on the right hand side of the screen, which is pretty useful for a floating in place dialog. 

=== Label

`Label` allows drawing text or placing an icon, it is a single line label that might ticker and might end with “...” in some cases where appropriate. Developers can determine the placement of the label relatively to its icon in quite a few powerful ways.

`Label` serves as the base class for button which inherits all its functionality.

`Label` doesn’t break lines since line break support is expensive in terms of CPU, however `TextArea` does break lines and a common use case for creating a multi-line label is to set the UIID of text area to “Label” and invoke its `setEditable(false)` method.

=== Button

A button is a subclass of label and so it inherits much of its functionality, specifically icon placement, tickering etc.

Besides being “pressable” which is a unique feature to Button and its subclasses, it also allows for icons based on its states (pressed, hover etc.).

=== CheckBox/Radio Button

CheckBox & Radio Button are both subclasses of button that allow for either a toggle state or exclusive selection state. Both of these components can be displayed as toggle buttons (see the toggle button section below) or just use the default check mark/filled circle appearance based on the type/OS.  

=== Multi-Button

image::img/developer-guide/multi-button.png[Multi-button]

A multi button is a special component that allows button like functionality (it’s a composite component) with more advanced features. It supports up to 4 lines of text (it doesn’t automatically wrap the text), an emblem (usually navigational arrow, or check box) and an icon. 

It can be used as a button, a label, a checkbox or a radio button and allows creating richer UI’s. 

The MultiButton is meant to provide developers with the ability to replicate some of the UI paradigms that are common to the UITableView iOS UI's. The MultiButton doesn't include anything radically special, its just a standard container with a Lead Component  based UI.

The MultiButton is mostly designed for use with the GUI builder although using it from code is similar. A common source of confusion is the difference between the icon and the emblem since both may have an icon image associated with them. The icon is an image representing the entry while the emblem is an optional visual representation of the action that will be undertaken when the element is pressed. Both may be used simultaneously or individually of one another.

=== Span Button

`SpanButton` is a composite component that looks/acts like a button but can break lines rather than crop them when the text is very long.

=== Span Label

`SpanLabel` is a composite component that looks/acts like a Label but can break lines rather than crop them when the text is very long.

=== On Off Switch

The OnOffSwitch allows you to write an application where the user can swipe a switch between two states on/off. This is a common UI paradigm in Android and iOS although its implemented in a radically different way in both platforms.

This is a rather elaborate component because of its very unique design on iOS but we were able to accommodate most of the small behaviors of the component into our version and it seamlessly adapts between the Android style and the iOS style.

=== TextField/TextArea

The `TextField` class derives from the `TextArea` class and both are the mechanisms for user text input in 
Codename One. The semantic difference between the two classes dates back to the roots of Codename One in 
LWUIT where feature phones don’t have “proper” in-place editing capabilities. 

Text field allowed input on various device types without opening the native full screen editing facilities. This is 
not used in any smartphone platform other than Symbian. On those platforms TextField and TextArea are 
practically identical. Both provide multi-line editing capabilities etc.

One small difference in text field is the blinking cursor animation, which doesn’t appear in the text area 
implementation when it isn’t edited. 

A common alternative use case of text area is as a multi-line label, to understand more about that please read 
the label section above.

`TextField` & `TextArea` support constraint for various types of input such as NUMERIC, EMAIL etc. Those usually
affect the virtual keyboard used but might not limit input in some platforms. E.g. on iOS even with NUMERIC 
constraint you would still be able to input characters. 

By default the virtual keyboard on Android has a "Done" button, you can customize it to be a search icon, send icon
or go icon using a hint such as this:

[source,java]
----
searchTextField.putClientProperty("searchField", Boolean.TRUE);
sendTextField.putClientProperty("sendButton", Boolean.TRUE);
goTextField.putClientProperty("goButton", Boolean.TRUE);
----

==== Validation

image::img/developer-guide/validation-regex-masking-1.png[Validation & Regular Expressions,float="right"]
Validation is an inherent part of text input and the `Validator` class allows just that. You can enable validation  
thru the `Validator` class to add constraints that define the validation constraints for a specific component. 
Its also possible to define components that would be disabled/enabled based on validation state and the way in which validation 
errors are rendered (change the components `UIID`, paint an emblem on top etc.). A Constraint is an interface 
that represents validation requirements. You can define a constraint in Java or use some of the builtin 
constraints such as `LengthConstraint`, `RegexConstraint` etc.

The sample code below also demonstrates simple masking which isn't a part of validation but is a common concept 
that could be useful. Masking allows us to define input with a given structure e.g. credit card comprising of 16 digits 
split into groups of 4. This is common for date entry and many other types of input, here the 
`DataChangedListener` is used to stop the current editing & move to the next field based on constraints. 

This sample below has a couple of interesting tricks, the UI changes between tablet and phone form factor. It 
demonstrates masking and various types of validation. It also demonstrates disabling the submit button to show 
that validation failed and prevent the user from proceeding. 

[source,java]
----
public void start() {
    if(current != null){
        current.show();
        return;
    }
    Form val = new Form("Validation");
    TableLayout tl;
    int spanButton = 2;
    if(Display.getInstance().isTablet()) {
        tl = new TableLayout(7, 2);
    } else {
        tl = new TableLayout(14, 1);
        spanButton = 1;
    }
    tl.setGrowHorizontally(true);
    val.setLayout(tl);

    val.addComponent(new Label("First Name"));
    TextField firstName = new TextField();
    val.addComponent(firstName);

    val.addComponent(new Label("Surname"));
    TextField surname = new TextField();
    val.addComponent(surname);

    val.addComponent(new Label("E-Mail"));
    TextField email = new TextField();
    email.setConstraint(TextArea.EMAILADDR);
    val.addComponent(email);

    val.addComponent(new Label("URL"));
    TextField url = new TextField();
    url.setConstraint(TextArea.URL);
    val.addComponent(url);

    val.addComponent(new Label("Phone"));
    TextField phone = new TextField();
    phone.setConstraint(TextArea.PHONENUMBER);
    val.addComponent(phone);

    val.addComponent(new Label("Credit Card"));

    Container creditCardContainer = new Container(new GridLayout(1, 4));
    final TextField num1 = new TextField(4);
    final TextField num2 = new TextField(4);
    final TextField num3 = new TextField(4);
    final TextField num4 = new TextField(4);
    num1.setConstraint(TextArea.NUMERIC);
    num2.setConstraint(TextArea.NUMERIC);
    num3.setConstraint(TextArea.NUMERIC);
    num4.setConstraint(TextArea.NUMERIC);
    creditCardContainer.addComponent(num1);
    creditCardContainer.addComponent(num2);
    creditCardContainer.addComponent(num3);
    creditCardContainer.addComponent(num4);
    val.addComponent(creditCardContainer);

    Button submit = new Button("Submit");
    TableLayout.Constraint cn = tl.createConstraint();
    cn.setHorizontalSpan(spanButton);
    cn.setHorizontalAlign(Component.RIGHT);
    val.addComponent(cn, submit);

    Validator v = new Validator();
    v.addConstraint(firstName, new LengthConstraint(2)).
            addConstraint(surname, new LengthConstraint(2)).
            addConstraint(url, RegexConstraint.validURL()).
            addConstraint(email, RegexConstraint.validEmail()).
            addConstraint(phone, new RegexConstraint(phoneRegex, "Must be valid phone number")).
            addConstraint(num1, new LengthConstraint(4)).
            addConstraint(num2, new LengthConstraint(4)).
            addConstraint(num3, new LengthConstraint(4)).
            addConstraint(num4, new LengthConstraint(4));

    automoveToNext(num1, num2);
    automoveToNext(num2, num3);
    automoveToNext(num3, num4);

    v.addSubmitButtons(submit);

    val.show();
}

private void automoveToNext(final TextField current, final TextField next) {
    current.addDataChangeListener(new DataChangedListener() {
        public void dataChanged(int type, int index) {
            if(current.getText().length() == 5) {
                Display.getInstance().stopEditing(current);
                String val = current.getText();
                current.setText(val.substring(0, 4));
                next.setText(val.substring(4));
                Display.getInstance().editString(next, 5, current.getConstraint(), next.getText());
            }
        }
    });        
}
----

=== Toggle Button

image::img/developer-guide/toggle-button.png[Toggle Buttons]

A toggle button is a button that is pressed and then stays pressed, when pressed again it's released. Hence the button has a selected state to indicate if it's pressed or not. Just like the radio button or checkbox components in Codename One. So Codename One's new toggle buttons are really any button (checkbox & radio buttons derive from Button) that has the `setToggle()` method invoked with true. It thus paints itself with the toggle button style unless explicitly defined otherwise (note that the UIID will be implicitly changed to "ToggleButton").

The cool thing about this is that you can effectively take your knowledge about checkboxes & radio buttons and apply it to toggle buttons.

That's half the story though, to get the full effect of some cool toggle button UI's we would like to assign the buttons on the edges with a rounded feel like some platforms choose to do... That's pretty easy, you can just assign a different UIID to the first/last buttons and be over with it.

But what if you want your code to be generic? After all you might add/remove a button in runtime based on application state and you would like it to have the right style.

To solve this we introduced the `ComponentGroup`.

The `ComponentGroup` is a special container that can be either horizontal or vertical (Box X or Y respectively). By default ComponentGroup does nothing else. You need to explicitly activate it in the theme by setting a theme property to true (by default you need to set `ComponentGroupBool` to `true`). The `ComponentGroupBool` flag is true by default in the iOS themes.

When `ComponentGroupBool` is set to true the component group will modify the styles of all components placed within it to match the element UIID given to it (by default GroupElement) with special caveats to the first/last/only elements. E.g.

1. If I have one element within a component group it will have the UIID: `GroupElementOnly`
2. If I have two elements within a component group they will have the UIID's `GroupElementFirst`, `GroupElementLast`
3. If I have three elements within a component group they will have the UIID's `GroupElementFirst`, `GroupElement`, `GroupElementLast`
4. If I have four elements within a component group they will have the UIID's `GroupElementFirst`, `GroupElement`, `GroupElement`, `GroupElementLast`

You get the picture... This allows you to define special styles for the sides (don't forget to use the derive attribute to generalize your theme) and provide toggle buttons that include special effects simply by placing them into this group.

You can customize the UIID set by the component group by calling `setElementUIID` in the component group e.g. `setElementUIID("ToggleButton")` for the picture above will result in:

ToggleButtonFirst, ToggleButton, ToggleButtonLast

This is a short sample:

[source,java]
----
ComponentGroup buttons = new ComponentGroup();
buttons.setElementUIID("ToggleButton");
buttons.setHorizontal(true);
RadioButton plain = new RadioButton("Plain");
RadioButton underline = new RadioButton("Underline");
RadioButton strikeout = new RadioButton("Strikethru");
ButtonGroup bg = new ButtonGroup();
initRb(bg, buttons, listener, plain);
initRb(bg, buttons, listener, underline);
initRb(bg, buttons, listener, strikeout);
Container centerFlow = new Container(new FlowLayout(Component.CENTER));
f.addComponent(centerFlow);
centerFlow.addComponent(buttons);

private void initRb(ButtonGroup bg, Container buttons, ActionListener listener, RadioButton rb) {
   bg.add(rb);
   rb.setToggle(true);
   buttons.addComponent(rb);
   rb.addActionListener(listener);
}
----

=== List, ContainerList, Renderers & Models

WARNING: This is a rather complex chapter. If you are just interested in creating a simple list we suggest you skip ahead to the MultiList section. 

A Codename One list doesn't contain components but rather arbitrary data; this seems odd at first but makes perfect sense... If you want a list to contain components just use a Container.

The advantage of using a List in this way is that we can display it in many ways (e.g. fixed focus positions, horizontally etc.) and that we can have more than a million entries without performance overhead. We can also do some pretty nifty things like filter the list on the fly or fetch it dynamically from the Internet as the user scrolls down the list.
To achieve these things the list uses two interfaces: ListModel and ListCellRenderer.
List model represents the data; its responsibility is to return the arbitrary object within the list at a given offset. Its second responsibility is to notify the list when the data changes so the list can refresh, think of it as an array of objects that can notify you when you get changes.

The list renderer is like a rubber stamp that knows how to draw an object from the model, its called many times per entry in an animated list and must be very fast. Unlike standard LWUIT components it is only used to draw the entry in the model and immediately discarded hence it has no memory overhead but if it takes too long to process a model value it can be a big bottleneck!

This is all very generic but a bit too much for most, doing a list "properly" requires some understanding. The main source of confusion for developers is the stateless nature of the list and transfer of state to the model (e.g. a checkbox list needs to listen to action events on the list and update the model in order for the renderer to display that state... Once you understand that it’s easy).

==== Important - Lists & Layout Managers
Usually when working with lists you want the list to handle the scrolling (otherwise it will perform badly). This means you should place the list in a non-scrollable container (no parent can be scrollable), notice that the content pane is scrolled by default so you should disable that.

It is also recommended to place the list in the CENTER location of a BorderLayout to produce the most effective results. e.g.:

[source,java]
----
form.setScrollable(false);
form.setLayout(new BorderLayout());
form.addComponent(BorderLayout.CENTER, myList); 
----

==== Using Lists In The GUI Builder

The Codename One GUI builder provides several simplifications to the concepts outlined below, you can build all portions of the list through the GUI builder or build portions of them using code if you so desire.

This is a step-by-step guide with explanations on how to achieve this. Again you might prefer using the MultiList component mentioned below which is even easier to use.

Start by creating a new GUI form, set its scrollable Y to false and set its layout to border layout
 
image::img/developer-guide/gb-create-list-1.png[Set border layout]

Next drag a list into the center of the layout and you should now have a functioning basic list with 3 items.
 
image::img/developer-guide/gb-create-list-2.png[Drag list onto form]

Next we will create the Renderer, which indicates how an individual item in the list appears, start by pressing the Add New GUI Element button and select the “Blank Container” option!  Fill the name as “MyRenderer” or anything like that.
 
image::img/developer-guide/gb-create-list3.png[Set list renderer]

Within the renderer you can drag any component you would like to appear, labels, checkboxes, etc. You can nest them in containers and layouts as you desire. Give them names that are representative of what you are trying to accomplish e.g. Firstname, selected etc. 
 
image::img/developer-guide/gb-create-list-4.png[Add to renderer]

You can now go back to the list, select it and click the Renderer property in order to select the render container you created previously resulting in something like this.
 
image::img/developer-guide/gb-create-list5.png[Preview list]

You’ll notice that the data doesn’t match the original content of the list, that is because the list contains strings instead of Hashtables. To fix this we must edit the list data. 

You can place your own data in the list using the GUI builder which is generally desired regardless of what you end up doing since this allows you to preview your designer in the GUI builder.

If you wish to populate your list from code just click the events tab and press the ListModel button, you can fill up the model with an array of Hashtables as we explain soon enough (you can read more about the list model below).
 
To populate the list via the GUI builder click the properties of the list and within them click the ListItems entry. The entries within can be strings or Hashtables, however in order to be customizable in the rendering stage we will need them all to be Hashtables. Remove all the current entries and add a new entry:
 
image::img/developer-guide/gb-create-list-6.png[Add to list]

After adding two entries as such:

image::img/developer-guide/gb-create-list-7.png[Add items to list] 

We now have a customized list that’s adapted to its renderer:
 
==== Understanding MVC

Lets recap, what is MVC:

#Model# - Represents the data for the component (list), the model can tell us exactly how many items are in it and which item resides at a given offset within the model. This differs from a simple Vector (or array) since all access to the model is controlled (the interface is simpler) and unlike a Vector/Array the model can notify us of changes that occur within it.

#View# - The view draws the content of the model. It is a "dumb" layer that has no notion of what is displayed and only knows how to draw. It tracks changes in the model (the model sends events) and redraws itself when it changes.

#Controller# - The controller accepts user input and performs changes to model which in turn cause the view to refresh.

Codename One's `List` component uses the MVC paradigm to separate its implementation. List itself is the Controller (with a bit of View mixed in). The ListCellRenderer interface is a View and the ListModel is (you guessed it by now) the model.

When the list is painted it iterates over the visible elements in the model and asks for them, it then draws them using the renderer.

Why is this useful?

Since the model is a lightweight interface it can be implemented by you and replaced in runtime if so desired, this allows several very cool use cases:

1. A list can contain thousands of entries but only load the portion visible to the user. Since the model will only be queried for the elements that are visible to the user it won't need to load into memory a very large data set until the user starts scrolling down (at which point other elements may be offloaded from memory).
2. A list can cache efficiently. E.g. a list can mirror data from the server into local RAM without actually downloading all the data. Data can also be mirrored from RMS for better performance and discarded for better memory utilization.
3. No need for state copying. Since renderers allow us to display any object type, the list model interface can be implemented by the applications data structures (e.g. persistence/network engine), which would return internal application data structures saving you the need of copying application state into a list specific data structure.
4. Using the proxy pattern (as explained in a previous post) we can layer logic such as filtering, sorting, caching etc. on top of existing models without changing the model source code.
5. We can reuse generic models for several views e.g. a model that fetches data from the server can be initialized with different arguments to fetch different data for different views. View objects in different Form's can display the same model instance in different view instances thus they would update automatically when we change one global model.

Most of these use cases work best for lists that grow to a larger size or represent complex data which is what the list object is designed to do.

==== List Cell Renderer

`List` is one of the most important widgets in Codename One, unfortunately it is also one of the most difficult widgets to understand.

The List component uses the MVC model inspired from Swing (which was inspired from SmallTalk), we created a data model to encapsulate the data and a renderer to display the data items on the screen.

Let's have a closer look at the List Renderer; the Renderer is a simple interface with 2 methods:

[source,java]
----
public interface ListCellRenderer {
//This method is called by the List for each item, when the List paints itself.
public Component getListCellRendererComponent(List list, Object value, int index, boolean isSelected);

//This method returns the List animated focus which is animated when list selection changes
public Component getListFocusComponent(List list);

}
----

Let's try to implement our own renderer.
The most simple/naive implementation may choose to implement the renderer as follows:

[source,java]
----
public Component getListCellRendererComponent(List list, Object value, int index, boolean isSelected){
     return new Label(value.toString());
}

public Component getListFocusComponent(List list){
     return null;
}
----

This will compile and work, but won't give you much, notice that you won't see the List selection move on the List, this is just because the renderer returns a Label with the same style regardless if it's being selected or not.

Now Let's try to make it a bit more useful.

[source,java]
----
public Component getListCellRendererComponent(List list, Object value, int index, boolean isSelected){
      Label l = new Label(value.toString());
if (isSelected) {
             l.setFocus(true);
             l.getStyle().setBgTransparency(100);
         } else {
             l.setFocus(false);
             l.getStyle().setBgTransparency(0);
        }
        return l;
}   public Component getListFocusComponent(List list){
      return null;
}
----

In this renderer we set the `Label.setFocus(true)` if it's selected, calling to this method doesn't really gives the focus to the Label, it simply indicates to the LookAndFeel to draw the Label with `fgSelectionColor` and `bgSelectionColor` instead of `fgColor` and `bgColor`.

Then we call to `Label.getStyle().setBgTransparency(100)` to give the selection semi transparency and `0` for full transparency if not selected.

OK that's a bit more functional, but not very efficient that's because we create a new Label each time the method is called.

To make it more device friendly keep a reference to the Component or extend the Widget.

[source,java]
----
class MyRenderer extends Label implements ListCellRenderer {

public Component getListCellRendererComponent(List list, Object value, int index, boolean isSelected){
setText(value.toString());
if (isSelected) {
  setFocus(true);
  getStyle().setBgTransparency(100);
} else {
setFocus(false);
  getStyle().setBgTransparency(0);
}
return this;
}
}
}
----

Now Let's have a look at a more advanced Renderer 

[source,java]
----
class ContactsRenderer extends Container implements ListCellRenderer {

 private Label name = new Label("");
 private Label email = new Label("");
 private Label pic = new Label("");

 private Label focus = new Label("");

 public ContactsRenderer() {
     setLayout(new BorderLayout());
     addComponent(BorderLayout.WEST, pic);
     Container cnt = new Container(new BoxLayout(BoxLayout.Y_AXIS));
     name.getStyle().setBgTransparency(0);
     name.getStyle().setFont(Font.createSystemFont(Font.FACE_SYSTEM, Font.STYLE_BOLD, Font.SIZE_MEDIUM));
     email.getStyle().setBgTransparency(0);
     cnt.addComponent(name);
     cnt.addComponent(email);
     addComponent(BorderLayout.CENTER, cnt);

     focus.getStyle().setBgTransparency(100);
 }

 public Component getListCellRendererComponent(List list, Object value, int index, boolean isSelected) {

     Contact person = (Contact) value;
     name.setText(person.getName());
     email.setText(person.getEmail());
     pic.setIcon(person.getPic());
     return this;
 }

 public Component getListFocusComponent(List list) {
     return focus;
 }
}
----

In this renderer we want to renderer a Contact Object to the Screen, we build the Component in the constructor and in the getListCellRendererComponent we simply updates the Labels texts according to the Contact Object.

Notice that in this renderer we return a focus Label with semi transparency, as mentioned before the focus component can be modified within this method.

For example I can modify the focus Component to have an icon.

[source,java]
----
   focus.getStyle().setBgTransparency(100);
try {
  focus.setIcon(Image.createImage("/duke.png"));
  focus.setAlignment(Component.RIGHT);
} catch (IOException ex) {
     ex.printStackTrace();
}
----

==== Generic List Cell Renderer

Codename One is really powerful and flexible, we took the power and flexibility of Swing and went even further (styles, painters) and one such power is the cell renderer. This is a concept we derived from Swing, which is both remarkably powerful and pretty hard for newbies to figure out, frankly it’s pretty hard for everyone...

As part of the GUI builder work we needed a way to customize rendering for a List but the renderer/model approach seemed impossible to adapt to a GUI builder (it seems the Swing GUI builders had a similar issue). Our solution was to introduce the GenericListCellRenderer, which while introducing limitations and implementation requirements still manages to make life easier both in the GUI builder and outside of it.

`GenericListCellRenderer` is a renderer designed to be as simple to use as a Component-Container hierarchy, we effectively crammed most of the common renderer use cases into one class. To enable that we need to know the content of the objects within the model, so the GenericListCellRenderer assumes the model contains only Hashtable objects. Since Hashtable's can contain arbitrary data the list model is still quite generic and allows storing application specific data, furthermore a Hashtable can still be derived and extended to provide domain specific business logic.

The GenericListCellRenderer accepts two container instances (more later on why at least two and not one) which it maps to individual Hashtable entries within the model by finding the appropriate components within the given container hierarchy. Components are mapped to the Hashtable entries based on the name property of the component (get/setName) and the key value within the Hashtable e.g.:

For a model that contains a Hashtable entry like this:

----
"Foo": "Bar"
"X": "Y"
"Not": "Applicable"
"Number": Integer(1)
----

A renderer will loop over the component hierarchy in the container searching for component's whose name matches Foo, X, Not and Number and assign to them the appropriate value. Notice that you can also use image objects as values and they will be assigned to labels as expected. However, you can't assign both an image and a text to a single label since the key will be taken. That isn't a big problem since two labels can be used quite easily in such a renderer.

To make matters even more attractive the renderer seamlessly supports list tickering when appropriate and if a CheckBox appears within the renderer it will toggle a boolean flag within the Hashtable seamlessly.

One issue that crops up with this approach is that if a value is missing from the hashtable it is treated as empty and the component is reset, this can pose an issue if we hardcode an image or text within the renderer and we don't want them replace (e.g. an arrow graphic). The solution for this is to name the component with Fixed in the end of the name e.g.: `HardcodedIconFixed`.

Naming a component within the renderer with $number will automatically set it as a counter component for the offset of the component within the list.

Styling the GenericListCellRenderer is slightly different, the renderer uses the UIID of the container passed to the generic list cell renderer and the background focus uses that same UIID with the word "Focus" appended.

It is important to notice that the generic list cell renderer will grant focus to the child components of the selected entry if they are focusable thus changing the style of said entries. E.g. a Container might have a child label that has one style when the parent container is unselected and another when its selected (focused), this can be easily achieved by defining the label as focusable. Notice that the component will never receive direct focus since it is still a par of a renderer.

Last but not least, the generic list cell renderer accepts two or four instances of a Container rather than the obvious choice of accepting only one instance. This allows the renderer to treat the selected entry differently which is especially important to tickering although its also useful for fisheye. Since it might not be practical to seamlessly clone the Container for the renderer's needs Codename One expects the developer to provide two separate instances, they can be identical in all respects but they must be separate instances for tickering to work. The renderer also allows for a fisheye effect where the selected entry is actually different from the unselected entry in its structure, it also allows for a pinstripe effect where odd/even rows have different styles (this is accomplished by providing 4 instances of the containers selected/unselected for odd/even).

The best way to learn about the generic list cell renderer and the hashtable model is by playing with them in the GUI builder, however they can be used in code without any dependency on the GUI builder and can be quite useful at that.

Here is a simple sample for a list with checkboxes that get updated automatically:

[source,java]
----
List list = new List(createGenericListCellRendererModelData());
list.setRenderer(new GenericListCellRenderer(createGenericRendererContainer(), createGenericRendererContainer()));


private Container createGenericRendererContainer() {
    Container c = new Container(new BorderLayout());
    c.setUIID("ListRenderer");
    Label name = new Label();
    name.setFocusable(true);
    name.setName("Name");
    c.addComponent(BorderLayout.CENTER, name);
    Label surname = new Label();
    surname.setFocusable(true);
    surname.setName("Surname");
    c.addComponent(BorderLayout.SOUTH, surname);
    CheckBox selected = new CheckBox();
    selected.setName("Selected");
    selected.setFocusable(true);
    c.addComponent(BorderLayout.WEST, selected);
    return c;
}

private Hashtable[] createGenericListCellRendererModelData() {
    Hashtable[] data = new Hashtable[5];
    data[0] = new Hashtable();
    data[0].put("Name", "Shai");
    data[0].put("Surname", "Almog");
    data[0].put("Selected", Boolean.TRUE);
    data[1] = new Hashtable();
    data[1].put("Name", "Chen");
    data[1].put("Surname", "Fishbein");
    data[1].put("Selected", Boolean.TRUE);
    data[2] = new Hashtable();
    data[2].put("Name", "Ofir");
    data[2].put("Surname", "Leitner");
    data[3] = new Hashtable();
    data[3].put("Name", "Yaniv");
    data[3].put("Surname", "Vakarat");
    data[4] = new Hashtable();
    data[4].put("Name", "Meirav");
    data[4].put("Surname", "Nachmanovitch");
    return data;
}
----

===== Custom UIID Of Entry in GenenricListCellRenderer/MultiList

With `MultiList`/`GenenricListCellRenderer` one of the common issues is making a UI where a specific component 
within the list renderer has a different UIID style based on data. E.g. this can be helpful to mark a label within the 
list as red, for instance in cases of a list of monetary transactions. 

This can be achieved with a custom renderer but that is a pretty difficult task... +
`GenericListCellRenderer` (`MultiList` uses `GenericListCellRenderer` internally) has another option.

Normally to build the model for a renderer of this type we use something like:

[source,java]
----
map.put("componentName", "Component Value");
----

What if we want componentName to be red? Just use:

[source,java]
----
map.put("componentName_uiid", "red");
----

This will apply the uiid "red" to the component which you can then style in the theme. Notice that once you start 
doing this you need to define this entry for all entries e.g.:

[source,java]
----
map.put("componentName_uiid", "blue");
----

Otherwise the component will stay red for the next entry (since renderer acts like a rubber stamp ).

==== The List Model

Swing's approach to MVC is one of the hardest concepts for people to fully grasp, which is a real shame as it is probably the most important and powerful feature in Swing. Codename One copied Swing's approach to MVC almost entirely but on a smaller scale. 

To show off the power of the list model we create a list with one million entries... What I am trying to prove here is that a list and a model have a very low overhead when used properly. Most of the overhead for rendering a list is in the renderer and the model implementation, both of which you can optimize to your hearts content. This is a very small price to pay for something as flexible, powerful and customizable as the Codename One list!

[source,java]
----
class Contact {
 private String name;
 private String email;
 private Image pic;

 public Contact(String name, String email, Image pic) {
     this.name = name;
     this.email = email;
     this.pic = pic;
 }

 public String getName() {
     return name;
 }

 public String getEmail() {
     return email;
 }

 public Image getPic() {
     return pic;
 }
}

class ContactsRenderer extends Container implements ListCellRenderer {

 private Label name = new Label("");
 private Label email = new Label("");
 private Label pic = new Label("");

 private Label focus = new Label("");

 public ContactsRenderer() {
     setLayout(new BorderLayout());
     addComponent(BorderLayout.WEST, pic);
     Container cnt = new Container(new BoxLayout(BoxLayout.Y_AXIS));
     name.getStyle().setBgTransparency(0);
     email.getStyle().setBgTransparency(0);
     cnt.addComponent(name);
     cnt.addComponent(email);
     addComponent(BorderLayout.CENTER, cnt);
 }

 public Component getListCellRendererComponent(List list, Object value, int index, boolean isSelected) {
     Contact person = (Contact) value;
     name.setText(index + ": " + person.getName());
     email.setText(person.getEmail());
     pic.setIcon(person.getPic());
     return this;
 }

 public Component getListFocusComponent(List list) {
     return focus;
 }
}
String[][] CONTACTS_INFO = {
 {"Nir V.","Nir.V@Sun.COM"},
 {"Tidhar G.","Tidhar.G@Sun.COM"},
 {"Iddo A.","Iddo.A@Sun.COM"},
 {"Ari S.","Ari.S@Sun.COM"},
 {"Chen F.","Chen.F@Sun.COM"},
 {"Yoav B.","Yoav.B@Sun.COM"},
 {"Moshe S.","Moshe.S@Sun.COM"},
 {"Keren S.","Keren.S@Sun.COM"},
 {"Amit H.","Amit.H@Sun.COM"},
 {"Arkady N.","Arcadi.N@Sun.COM"},
 {"Shai A.","Shai.A@Sun.COM"},
 {"Elina K.","Elina.K@Sun.COM"},
 {"Yaniv V.","Yaniv.V@Sun.COM"},
 {"Nadav B.","Nadav.B@Sun.COM"},
 {"Martin L.","Martin.L@Sun.COM"},
 {"Tamir S.","Tamir.S@Sun.COM"},
 {"Nir S.","Nir.S@Sun.COM"},
 {"Eran K.","Eran.K@Sun.COM"}
 };

int contactWidth= 36;
int contactHeight= 48;
int cols = 4;
Resources images = Resources.open("/images.res");
Image contacts = images.getImage("people.jpg");
Image[] persons = new Image[CONTACTS_INFO.length];
for(int i = 0; i < persons.length ; i++){
 persons[i] = contacts.subImage((i%cols)*contactWidth, (i/cols)*contactHeight, contactWidth, contactHeight, true);
}

final Contact[] contactArray = new Contact[persons.length];
for (int i = 0; i < contactArray.length; i++) {
 int pos = i % CONTACTS_INFO.length;
 contactArray[i] = new Contact(CONTACTS_INFO[pos][0], CONTACTS_INFO[pos][1], persons[pos]);
}

Form millionList = new Form("Million");
millionList.setScrollable(false);
List l = new List(new ListModel() {
 private int selection;
 public Object getItemAt(int index) {
     return contactArray[index % contactArray.length];
 }

 public int getSize() {
     return 1000000;
 }

 public int getSelectedIndex() {
     return selection;
 }

 public void setSelectedIndex(int index) {
     selection = index;
 }

 public void addDataChangedListener(DataChangedListener l) {
 }

 public void removeDataChangedListener(DataChangedListener l) {
 }

 public void addSelectionListener(SelectionListener l) {
 }

 public void removeSelectionListener(SelectionListener l) {
 }

 public void addItem(Object item) {
 }

 public void removeItem(int index) {
 }
});
l.setListCellRenderer(new ContactsRenderer());
l.setFixedSelection(List.FIXED_NONE_CYCLIC);
millionList.setLayout(new BorderLayout());
millionList.addComponent(BorderLayout.CENTER, l);
millionList.show();
----

=== MultiList

The MultiList is a preconfigured list that contains a ready made renderer with defaults that make sense for the most common use cases. It still retains most of the power available to the list component but reduces the complexity of one of the hardest things to grasp for most developers: rendering.

It still has the full power of the model and allows you to create a million entry list with just a few lines of code, however the objects the model returns should always be in the form of Hashtables and not any arbitrary object like the standard list allows.
You can create a MutiList by just dropping it into place in the GUI builder and just editing the list data property (see the instructions above for creating a list in the GUI builder, you won’t need the renderer portion).

=== Slider
A slider is an empty component that can be filled horizontally or vertically to allow indicating progress/volume etc. It can be editable to allow the user to determine its value or none editable to just relay that information to the user. 
It can have a thumb on top to show its current position.
 
image::img/developer-guide/slider.png[Slider] 

The interesting part about the slider is that it has two separate style UIID’s, Slider & SliderFull. The Slider UIID is always painted and SliderFull is rendered on top based on the amount the slider should be filled. 

=== Table

Unlike list the table is a composite component, which means it is really a subclass of a Container and is effectively built from multiple components. The general thought process is that Table is an elaborate component and should include complex editing, while the list is more of a selection component designed for scalability.

Here is a minor sample of using the standard table component; it should be pretty self-explanatory:

[source,java]
----
final Form f = new Form("Table Test");
TableModel model = new DefaultTableModel(new String[] {"Col 1", "Col 2", "Col 3"}, new Object[][] {
{"Row 1", "Row A", "Row X"},
{"Row 2", "Row B", "Row Y"},
{"Row 3", "Row C", "Row Z"},
{"Row 4", "Row D", "Row K"},
}) {
public boolean isCellEditable(int row, int col) {
    return col != 0;
}
};
Table table = new Table(model);
table.setScrollableX(true);
f.setLayout(new BorderLayout());
f.addComponent(BorderLayout.CENTER, table);
f.show();
----

However, the more "interesting" aspect of the table is the table layout and its ability to create rather unique layouts relatively easily similarly to HTML's tables. You can use the layout constraints (also exposed in the table class) to create spanning and elaborate UI's.

In order to customize the table cell behavior you can now derive the table to create a "renderer like" widget, however unlike the list this component is "kept" and used as is. This means you can bind listeners to this component and work with it as you would with any other component in Codename One. 

=== Tree

A tree allows displaying hierarchical data such as folders and files in a collapsible/expandable UI. Like the Table it is a Container derived component that works against a model to construct its user interface on the fly. 

In order for the tree to have content you need to create a tree model e.g. this:

[source,java]
----
class StringArrayTreeModel implements TreeModel {
    String[][] arr = new String[][] {
            {"Colors", "Letters", "Numbers"},
            {"Red", "Green", "Blue"},
            {"A", "B", "C"},
            {"1", "2", "3"}
        };

    public Vector getChildren(Object parent) {
        if(parent == null) {
            Vector v = new Vector();
            for(int iter = 0 ; iter < arr[0].length ; iter++) {
                v.addElement(arr[0][iter]);
            }
            return v;
        }
        Vector v = new Vector();
        for(int iter = 0 ; iter < arr[0].length ; iter++) {
            if(parent == arr[0][iter]) {
                if(arr.length > iter + 1 && arr[iter + 1] != null) {
                    for(int i = 0 ; i < arr[iter + 1].length ; i++) {
                        v.addElement(arr[iter + 1][i]);
                    }
                }
            }
        }
        return v;
    }

    public boolean isLeaf(Object node) {
        Vector v = getChildren(node);
        return v == null || v.size() == 0;
    }
}

Tree dt = new Tree(new StringArrayTreeModel());
----

Will result in this:

image::img/developer-guide/tree.png[Tree]

=== Share Button

The share button allows you to help your users market your application by sharing it with their friends easily. When they press the button they will be faced with either the native sharing capability of the platform (as is available on Android & iOS) or a builtin set of sharing features such as facebook, email, SMS etc. You can customize the button to add additional sharing options.

image::img/developer-guide/share-btn.png[Share button] 

=== Infinite Progress

The infinite progress indicator spins an image infinitely; it is automatically associated with a default image for infinite progress from the native theme. This can be used in several ways e.g. you can place this component into a layout to indicate work underway.
A useful function in the infinite progress component is the showInifiniteBlocking() method which modelessly shows a translucent dialog with the infinite progress indicator in it.  

image::img/developer-guide/infinite-progress.png[Infinite progress]

=== Tabs

The Tabs component allows arranging components into groups within containers, its a container type that allows leafing through its children using labeled buttons. The tabs can be placed in multiple different ways (top, bottom, left or right) with the default being determined by the platform. This class also allows swiping between components to leaf between said tabs (for this purpose the tabs themselves can also be hidden).

image::img/developer-guide/tabs.png[Tabs]

=== MediaPlayer

The media player allows you to control video playback e.g. to show a video one can simply use something like this:

[source,java]
----
final MediaPlayer mp = new MediaPlayer();
try {
    mp.setDataSource(myMediaFile);
} catch (IOException ex) {
    ex.printStackTrace();
}
player.addComponent(BorderLayout.CENTER, mp);
----

In order to run the media/video in the simulator you will need to run a version of Java 7 update 6 or newer. We rely on features that were integrated into that version in order to provide proper video codec support.

=== ImageViewer

The image viewer allows you to inspect, zoom and pan into an image. It also allows swiping between images if 
you have a set of images (using an image list model).

Here is a simple example of using the ImageViewer:

[source,java]
----
ImageViewer imv = new ImageViewer();
DefaultListModel<Image> images = new DefaultListModel<Image>(new Image[] {
EncodedImage.create("/a.jpg"), EncodedImage.create("/b.jpg"), EncodedImage.create("/c.jpg")
});
imv.setImage(images.getItemAt(0));
imv.setImageList(images);
imv.setSwipePlaceholder(Image.createImage(5, 5));
----

Notice that we use a list to allow swiping between images (unnecessary if you have only one image), we also 
create a placeholder image to show while the image is still loading. Notice that encoded images aren't always 
fully loaded and so when you swipe if the images are really large you might see delays!

You can dynamically download images directly into the `ImageViewer` with a custom list model like this:

[source,java]
----
class ImageList implements ListModel<Image> {
    private int selection;
    private long[] imageIds;
    private EncodedImage[] images;
    private EventDispatcher listeners = new EventDispatcher();
 
    public ImageList(long[] images) {
        this.imageIds = images;
        this.images = new EncodedImage[images.length];
    }
 
    public Image getItemAt(final int index) {
        if(images[index] == null) {
            images[index] = placeholder;
            Util.downloadUrlToStorageInBackground(createImageURL(imageIds[index]), new ActionListener() {
                public void actionPerformed(ActionEvent evt) {
                    try {
                        images[index] = EncodedImage.create(Storage.getInstance().createInputStream("FullImage_" + imageIds[index]));
                        listeners.fireDataChangeEvent(index, DataChangedListener.CHANGED);
                    } catch(IOException err) {
                        err.printStackTrace();
                    }
                }
            });
        } 
        return images[index];
    }
 
    public int getSize() {
        return imageIds.length;
    }
 
    public int getSelectedIndex() {
        return selection;
    }
 
    public void setSelectedIndex(int index) {
        selection = index;
    }
 
    public void addDataChangedListener(DataChangedListener l) {
        listeners.addListener(l);
    }
 
    public void removeDataChangedListener(DataChangedListener l) {
        listeners.removeListener(l);
    }
 
    public void addSelectionListener(SelectionListener l) {
    }
 
    public void removeSelectionListener(SelectionListener l) {
    }
 
    public void addItem(Image item) {
    }
 
    public void removeItem(int index) {
    }
}
----

=== Toolbar

image:img/developer-guide/toolbar-1.png[Toolbar,float="right"]
The `Toolbar` API provides deep customization of the title bar area with more flexibility e.g. placing a `TextField` 
for search or buttons in arbitrary title area positions. The`Toolbar` API replicates some of the native functionality 
available on Android/iOS and integrates with features such as the side menu to provide very fine grained control 
over the title area behavior.

You can set a `Toolbar` to a specific form by using invoking `myForm.setToolbar(toolbar)` .

At that point we can add commands to the side menu with most of the existing side menu features (such as 
`SideComponent`), however to add a command to the `SideMenu` we will need to use 
`toolbar. addCommandToSideMenu()` instead of the standard add command. We can add commands to 4 
locations:

-    `addCommandToSideMenu` - adds to the sidemenu
-    `addCommandToOverflowMenu` - adds the command to an Android style ... menu on the top right hand side
-    `addCommandToRightBar` - places the command on the right side of the title
-    `addCommandToLeftBar` - places the command on the left side of the title


Normally you can just set a title with a String but if you would want the component to be a text field or a multi 
line label you can use `setTitleComponent(Component)` which allows you to install any component into the 
title area.

At this time the GUI builder doesn't include `Toolbar` specific functionality, to use the Toolbar in a GUI builder
application one can override the `showForm` method to set the toolbar on every form e.g. this can be used in the 
state machine class:

[source,java]
----
@Override
protected void beforeShow(Form f) {
    f.setToolBar(new Toolbar());
    super.beforeShow(f);
}
----

=== WebBrowser & BrowserComponent

The web browser component shows the native device web browser when supported by the device and the 
HTMLComponent when the web browser isn’t supported on the given device. If you only intend to target smartphones
you can use the BrowserComponent directly instead of the WebBrowser.
To create a simple web browser component we can do something like this (assuming page.html is present in the jar):

[source,java]
----
WebBrowser wb = new WebBrowser();
wb.setURL("jar:///Page.html");
----

However, on devices where more elaborate HTML rendering exists we can also do things such as communicate 
with the HTML code using JavaScript calls (notice that opening an alert in an embedded native browser might 
not work). E.g. we can create HTML like this:

[source,html]
----
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Test</title>	       
        <script>
          function  fnc(message) {
         document.write(message);
            };
        </script>        
    </head>
    <body >
        <p>Demo</p>      	
    </body>
</html>
----

And then communicate with the function from code like this:

[source,java]
----
WebBrowser web = new WebBrowser(){
    @Override
    public void onLoad(String url) {                
        Component c = getInternal();               
        if(c instanceof BrowserComponent) {                   
            BrowserComponent b = (BrowserComponent)c;                   
            b.execute("fnc('<p>Hello World</p>')");               
        }               
    }
};
f.addComponent(BorderLayout.CENTER, web);
web.setURL("jar:///page.html");
----

In order to see the native web browser in the simulator you will need to run using Java 7 update 6 or newer.

==== BrowserComponent Hierarchy

When Codename One packages applications into native apps it hides a lot of details to make the process 
simpler. One of the things hidden is the fact that we aren't dealing with a JAR anymore, so 
getResource/getResourceAsStream become a problem since they support hierarchies and a concept of package 
relativity.

Codename One has its own getResourceAsSteam in the Display class and that works just fine, but it requires that all 
files be in the src root directory and still has some issues (e.g. if a file has 2 extensions). 

For web developers this isn't enough since hierarchies are used often to represent the various dependencies and 
so are relative links/references. To work with such hierarchies just place all of your resources in a hierarchy 
under the html package in the project root. The build server will tar the entire content of that package and add an 
html.tar file into the native package. This tar will then be extracted on the device when you actually need the 
resources and only with new builds (not on every launch). So assuming the resources are under the html root 
package they can be displayed with code like this:

[source,java]
----
try {
    browserComponent.setURLHierarchy("/htmlFile.html");
} catch(IOException err) {
    ...
}
----

Notice that the path is relative to the html directory and starts with / but inside the HTML files you should use 
relative (not absolute) paths. Also notice that an IOException can be thrown due to the process of untarring. 
Its unlikely to happen but is entirely possible. 

=== Auto Complete

image::img/developer-guide/autocomplete.png[Autocomplete]

The `AutoCompleteTextField` allows us to write text into a text field and select a completion entry from the list in a similar way to a search engine.

This is really easy to incorporate into your code, just replace your usage of TextField with AutoCompleteTextField and define the data that the autocomplete should work from. There is a default implementation that accepts a String array or a ListModel for completion strings, this can work well for a "small" set of thousands (or tens of thousands) of entries.

However, if you wish to query a database or a web service you will need to derive the class and perform more advanced filtering by overriding the filter method and the getSuggestionModel method. You might also need to invoke updateFilterList() if your filter algorithm is asynchronous.

Here is a sample of a simple auto-complete that doesn't use the advanced features:

[source,java]
----
Form test = new Form("Complete");
test.setLayout(new BoxLayout(BoxLayout.Y_AXIS));
AutoCompleteTextField at = new AutoCompleteTextField(new String[] {"Common", "Code", "Codename One", "Correct", "Correlation", "Co-location", "Corporate"} );
test.addComponent(at);
test.show();
----


=== Spinner & Picker

image::img/developer-guide/spinner.png[Spinner]

`Spinner` is a form of list that allows picking specific platform values from a spinning wheel in a similar way to the iOS date control. We are in the process of de-emphasizing Spinner, which varies too much between platforms in favor of the new Picker component that uses a native interface to pick an entry.

A Picker acts very much like a text field which will popup a Spinner dialog when tapped, this should work nicely on all platforms since the Picker will popup the native dialog/spinner when available.

=== SideSwipeContainer

image::img/developer-guide/side-swipe-1.png[Side Swipe Container,float=right]
The `SideSwipeContainer` allows us to place a component such as a `MultiButton` on top of additional "options"
that can be "exposed" by swiping the component to the side.

This is very common in touch interfaces to expose features such as delete, edit etc. Its trivial to use this component
by just determining the components placed on top and bottom (the revealed component).

[source,java]
----
SwipeableContainer swip = new SwipeableContainer(bottom, top); 
---- 

=== Embedded Container

`EmbeddedContainer` solves a problem that exists only within the GUI builder and the class makes no sense outside of the context of the GUI builder.
The necessity for EmbeddedContainer came about due to iPhone inspired designs that relied on tabs (iPhone style tabs at the bottom of the screen) where different features of the application are within a different tab.

This didn't mesh well with the GUI builder navigation logic and so we needed to rethink some of it. We wanted to reuse GUI as much as possible while still enjoying the advantage of navigation being completely managed for me.

Android does this with Activities and the iPhone itself has a view controller, we don't like both approaches and think they both suck. The problem is that you have what is effectively two incompatible hierarchies to mix and match which is why Android needed to "invent" fragments and Apple can't mix view controllers within a single application.

The Component/Container hierarchy is powerful enough to represent such a UI but we needed a "marker" to indicate to the UIBuilder where a "root" component exists so navigation occurs only within the given "root". Here EmbeddedContainer comes into play, its a simple container that can only contain another GUI from the GUI builder. Nothing else. So we can place it in any form of UI and effectively have the UI change appropriately and navigation would default to "sensible values".

Navigation replaces the content of the embedded container; it finds the embedded container based on the component that broadcast the event. If you want to navigate manually just use the showContainer() method which accepts a component, you can give any component that is under the EmbeddedContainer you want to replace and Codename One will be smart enough to replace only that component.

The nice part about using the EmbeddedContainer is that the resulting UI can be very easily refactored to provide a more traditional form based UI without duplicating effort and can be easily adapted to a more tablet oriented UI (with a side bar) again without much effort. 

=== The Map Component
The `MapComponent` uses the OpenStreetMap webservice by default to display a navigatable map.

The code was contributed by Roman Kamyk and was originally used for a LWUIT application.

image::img/developer-guide/mapcomponent.png[Map Component]

The screenshot above was produced using the following code:

[source,java]
----

      Form map = new Form("Map");
       map.setLayout(new BorderLayout());
       map.setScrollable(false);
       final MapComponent mc = new MapComponent();

       try {
           //get the current location from the Location API
           Location loc = LocationManager.getLocationManager().getCurrentLocation();
           
          Coord lastLocation = new Coord(loc.getLatitude(), loc.getLongtitude());
           Image i = Image.createImage("/blue_pin.png");
           PointsLayer pl = new PointsLayer();
           pl.setPointIcon(i);
           PointLayer p = new PointLayer(lastLocation, "You Are Here", i);
           p.setDisplayName(true);
           pl.addPoint(p);
           mc.addLayer(pl);
       } catch (IOException ex) {
           ex.printStackTrace();
       }
       mc.zoomToLayers();

       map.addComponent(BorderLayout.CENTER, mc);
       map.addCommand(new BackCommand());
       map.setBackCommand(new BackCommand());
       map.show();
----

The example below shows how to integrate the MapComponent with the Google Location API.
make sure to obtain your secret api key from the Google Location data API at:
https://developers.google.com/maps/documentation/places/

image::img/developer-guide/map-loc.png[MapComponent with Google Location API]
 
[source,java]
----

          final Form map = new Form("Map");
           map.setLayout(new BorderLayout());
           map.setScrollable(false);
           final MapComponent mc = new MapComponent();
           Location loc = LocationManager.getLocationManager().getCurrentLocation();
           //use the code from above to show you on the map
           putMeOnMap(mc);
           map.addComponent(BorderLayout.CENTER, mc);
           map.addCommand(new BackCommand());
           map.setBackCommand(new BackCommand());

           ConnectionRequest req = new ConnectionRequest() {

               protected void readResponse(InputStream input) throws IOException {
                   JSONParser p = new JSONParser();
                   Hashtable h = p.parse(new InputStreamReader(input));
                   // "status" : "REQUEST_DENIED"
                   String response = (String)h.get("status");
                   if(response.equals("REQUEST_DENIED")){
                       System.out.println("make sure to obtain a key from "
                               + "https://developers.google.com/maps/documentation/places/");
                       progress.dispose();
                       Dialog.show("Info", "make sure to obtain an application key from "
                               + "google places api's"
                               , "Ok", null);
                       return;
                   }
                       
                   final Vector v = (Vector) h.get("results");

                   Image im = Image.createImage("/red_pin.png");
                   PointsLayer pl = new PointsLayer();
                   pl.setPointIcon(im);
                   pl.addActionListener(new ActionListener() {

                       public void actionPerformed(ActionEvent evt) {
                           PointLayer p = (PointLayer) evt.getSource();
                           System.out.println("pressed " + p);

                           Dialog.show("Details", "" + p.getName(), "Ok", null);
                       }
                   });

                   for (int i = 0; i < v.size(); i++) {
                       Hashtable entry = (Hashtable) v.elementAt(i);
                       Hashtable geo = (Hashtable) entry.get("geometry");
                       Hashtable loc = (Hashtable) geo.get("location");
                       Double lat = (Double) loc.get("lat");
                       Double lng = (Double) loc.get("lng");
                       PointLayer point = new PointLayer(new Coord(lat.doubleValue(), lng.doubleValue()),
                               (String) entry.get("name"), null);
                       pl.addPoint(point);
                   }
                   progress.dispose();
                   
                   mc.addLayer(pl);
                   map.show();
                   mc.zoomToLayers();

               }
           };
           req.setUrl("https://maps.googleapis.com/maps/api/place/search/json");
           req.setPost(false);
           req.addArgument("location", "" + loc.getLatitude() + "," + loc.getLongtitude());
           req.addArgument("radius", "500");
           req.addArgument("types", "food");
           req.addArgument("sensor", "false");
           
           //get your own key from https://developers.google.com/maps/documentation/places/
           //and replace it here.
           String key = "yourAPIKey";
           
           req.addArgument("key", key);

           NetworkManager.getInstance().addToQueue(req);
       }
       catch (IOException ex) {
           ex.printStackTrace();
       }
   }
----

=== Chart Component

The `charts` package enables Codename One developers to add charts and visualizations to their apps without 
having to include external libraries or embedding web views.  We also wanted to harness the new features in the 
graphics pipeline to maximize performance. 

==== Device Support

Since the charts package makes use of 2D transformations and shapes, it requires some of the graphics 
features that are not yet available on all platforms.  Currently the following platforms are supported:

1. Simulator
2. Android
3. iOS

==== Features

1. **Built-in support for many common types of charts** including bar charts, line charts, stacked charts, scatter 
charts, pie charts and more.
2. **Pinch Zoom** - The `ChartComponent` class includes optional pinch zoom support.
3. **Panning Support** - The `ChartComponent` class includes optional support for panning.

==== Chart Types

The `com.codename1.charts` package includes models and renderers for many different types of charts.  It is also 
extensible so that you can add your own chart types if required.  The following screen shots demonstrate a small 
sampling of the types of charts that can be created.

image:img/developer-guide/line_chart.png[title="Line Charts"] 
image:img/developer-guide/line_chart_cubic_multi.png[title="Cubic Line Charts"] image::images/bar_chart.png[title="Bar Charts"]
image:img/developer-guide/bar_chart_stacked.png[title="Stacked Bar Charts"]
image:img/developer-guide/range_bar_chart.png[title="Range Bar Charts"]
image:img/developer-guide/pie_chart.png[title="Pie Charts"]
image:img/developer-guide/doughnut_chart.png[title="Doughnut Charts"]
image:img/developer-guide/scatter_chart.png[title="Scatter Charts"]
image:img/developer-guide/dial_chart.png[title="Dial Charts"]
image:img/developer-guide/combined.png[title="Combined Charts"]
image:img/developer-guide/bubble_chart.png[title="Bubble Charts"]
image:img/developer-guide/time_chart.png[title="Time Charts"]

NOTE: The above screenshots were taken from the 
https://github.com/codenameone/codenameone-demos/tree/master/ChartsDemo[ChartsDemo app].  
You can start playing with this app now by checking it out from our subversion repository.

==== How to Create A Chart

Adding a chart to your app involves four steps:

1. **Build the model**.  You can construct a model (aka data set) for the chart using one of the existing model 
classes in the `com.codename1.charts.models` package.  Essentially, this is just where you add the data that you 
want to display.
2. **Set up a renderer**.  You can create a renderer for your chart using one of the existing renderer classes in 
the `com.codename1.charts.renderers` package.  The renderer allows you to specify how the chart should look.  
E.g. the colors, fonts, styles, to use.
3. **Create the Chart View**.  Use one of the existing _view_ classes in the `com.codename1.charts.views` package.
4. **Create a `ChartComponent`**.  In order to add your chart to the UI, you need to wrap it in a `ChartComponent` object. 

You can check out the https://github.com/codenameone/codenameone-demos/tree/master/ChartsDemo[ChartsDemo] 
app for specific examples, but here is a high level view of some code that creates a Pie Chart.

[source,java]
----
/**
 * Creates a renderer for the specified colors.
 */
private DefaultRenderer buildCategoryRenderer(int[] colors) {
    DefaultRenderer renderer = new DefaultRenderer();
    renderer.setLabelsTextSize(15);
    renderer.setLegendTextSize(15);
    renderer.setMargins(new int[]{20, 30, 15, 0});
    for (int color : colors) {
        SimpleSeriesRenderer r = new SimpleSeriesRenderer();
        r.setColor(color);
        renderer.addSeriesRenderer(r);
    }
    return renderer;
}

/**
 * Builds a category series using the provided values.
 *
 * @param titles the series titles
 * @param values the values
 * @return the category series
 */
protected CategorySeries buildCategoryDataset(String title, double[] values) {
    CategorySeries series = new CategorySeries(title);
    int k = 0;
    for (double value : values) {
        series.add("Project " + ++k, value);
    }

    return series;
}

public Form createPieChartForm() {

    // Generate the values
    double[] values = new double[]{12, 14, 11, 10, 19};

    // Set up the renderer
    int[] colors = new int[]{ColorUtil.BLUE, ColorUtil.GREEN, ColorUtil.MAGENTA, ColorUtil.YELLOW, ColorUtil.CYAN};
    DefaultRenderer renderer = buildCategoryRenderer(colors);
    renderer.setZoomButtonsVisible(true);
    renderer.setZoomEnabled(true);
    renderer.setChartTitleTextSize(20);
    renderer.setDisplayValues(true);
    renderer.setShowLabels(true);
    SimpleSeriesRenderer r = renderer.getSeriesRendererAt(0);
    r.setGradientEnabled(true);
    r.setGradientStart(0, ColorUtil.BLUE);
    r.setGradientStop(0, ColorUtil.GREEN);
    r.setHighlighted(true);

    // Create the chart ... pass the values and renderer to the chart object.
    PieChart chart = new PieChart(buildCategoryDataset("Project budget", values), renderer);

    // Wrap the chart in a Component so we can add it to a form
    ChartComponent c = new ChartComponent(chart);

    // Create a form and show it.
    Form f = new Form("Budget");
    f.setLayout(new BorderLayout());
    f.addComponent(BorderLayout.CENTER, c);
    return f;

}
----
