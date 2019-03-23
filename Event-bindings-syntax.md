When you want to create a binding between an event and a method call, you use a syntax like this:
```XAML
<Button tools:Events.Bindings="Accept"/>
<!-- This will call the method Accept in the DataContext of the button (with out parameters)
when the Click event (default event of Button) is raised -->
```
The string assigned to the attached property `Bindings` may be as simple as just a method call like in the previous example, or might be a complicated one containing the event name, method source path, parameter (type and object) with the use of element names and resources keys like:
```XAML
<TextBox tools:Events.Bindings="GotFocus=$root.DataContext.ClearValue(person context)"/>
<!-- When the text box got focus, it will call method ClearValue (Which takes parameter of type person)
from the data context of UI element named 'root'
and pass the data context of this text box as parameter to that method -->
```
The previous example can be translated into the following complex C# code:
```C#
private void TextBox_GotFocus(object sender, EventArgs e)
{
    ((sender as TextBox).FindName("root").DataContext as YourViewModel).ClearValue((sender as TextBox).DataContext as Person);
}
```

However, the general syntax of event to method binding is:
```XAML
<Button tools:Events.Bindings="[event=][methodSourcePath.]methodName[([parameterType] parameterPath)]"/>
```
* **event:** (optional) The event that will be used to call underlaying method. if you did not specify the event, the binding will search for the default event using attribute `DefaultEvent` on the object which to used the attached property on (Button in our example of syntax).
* **methodSourcePath:** (optional) The object that contains the underlaying method. If you did not specify, the binding will use the data context (binding context in Xamarin Forms) of the object which to used the attached property on (Button in our example of syntax). However, this path follow the syntax of what we called _**Object Path**_ and it will be explained later in this page.
* **MethodName:** (required) The name of the method to be called. This is the only required part of the syntax!!
* **ParameterType** (optional) The type of parameter that underlaying method use. the binding will use this type to find the right overload of the method that accept parameter of that type (or assignable from), however id it did not find it will search for an overload that takes parameter of type `Object`, and if it did not find one it will through an exception. If you did not specify the parameter type, the binding will use `Object` as parameter type.
* **ParameterPath** (optional) The object that will be passed to the underlaying method as parameter. If you did not specify, the binding will use an overload of the method that takes no parameters, and if could not find it, it will through an exception. However, this path follow the syntax of what we called _**Object Path**_ and it will be explained later in this page.

# Object Path: