For working BrowserInterop needs some utilities that aim at simplifying JSInterop code. Some of these are publicly available and can also help you implement some of the missing pieces of BrowserInterop. All of these classes and extension methods are available in BrowserInterop.Extensions
## SerializationSpec
When communicating browser information between JS and C# it's import to limit the quantity of information exchanged for 2 reason :
- The data is serialized as json with System.Text.Json and some object graph in the browser API might have loops ("window.self.self.self" for instance) that would make the serialization break
- Because the data is serialized as json, we want to limit the amount of data transmitted for performance reason
- Most of the fields in the Browser API are not serialized by JSON.stringify so when we send an object form js to c# we need to map it to a classic JS object, for making this code more efficient we ned to limit it somehow.

In many method of the Extensions API you will see a parameter "object serializationSpec". This object specifies that data needed from JS like this :

```cs
var serializationSpec = new {inner = "*", ignore = false, include = true}
```
It's a dynamic object that specifies to BrowserInterop what to do with each fields :
- "*" means 'Get everything inside this member, child, grand child, the whole family
- false means 'Do not get this field' (default)
- true means 'Get this fields value, not the childs'

Instead of the dynamic object you can send the following values :
- "*", null, true : get everything
- false : get nothing 

## JsRuntimeObjectRef
This small class is used in a lot of place in BrowserInterop : it's a reference to a js object in the C# side so you can call method on them or get their content.
### GetWindowPropertyRef
This extension method on IJSRuntime will return you a JsRuntimeObjectRef corresponding to the member of the window object

```cs
    var windowMember = await jsRuntime.GetWindowPropertyRef("member");
```
### GetInstanceProperty
This extension method on IJSRuntime will return you the content of the property of a js object for which you have a JsRuntimeObjectRef

```cs
    var windowMember = await jsRuntime.GetInstanceProperty("member", new {field = "*", field2="*"});
```
This will give you the content of the member property (given the serializationSpec you will have the fields "field" and "field2" and all their childrens)

### DisposeAsync
It's strongly advised to Dispose your JsRuntimeObjectRef so they are not kept forever in the browser memory

```cs
protected override async Task OnInitializedAsync()
{
    var windowMember = await jsRuntime.GetWindowPropertyRef("member");
    //the js object window.member is kept into an internal map on the js side until next line
    await windowMember.DisposeAsync();
}
```

## JsObjectWrapperBase