Member attributes will be copied from the interface members to the generated class. Here is a simple example of how it works:

```
[Generate]
public interface IHaveCustomAttributes
{
    [Custom(typeof(CustomAttribute), "I'm a string", CustomAttributeEnum.Test, 1, true),
     Custom(NamedArgument = new object[] { typeof(CustomAttribute), "I'm a string", CustomAttributeEnum.Test, 1, true })]
    string Name { get; set; }
}

[AttributeUsage(AttributeTargets.Event | AttributeTargets.Method | AttributeTargets.Property, AllowMultiple = true)]
public class CustomAttribute : Attribute
{
    public CustomAttribute(params object[] arguments) => NamedArgument = arguments;
    public object[] NamedArgument { get; set; }
}

public enum CustomAttributeEnum
{
    Test
}
```

The generated code will look like:
```
public class HaveCustomAttributesModel : IHaveCustomAttributes
{
    [MGen.Tests.CustomAttribute(new object[] { typeof(MGen.Tests.CustomAttribute), "I\'m a string", (MGen.Tests.CustomAttributeEnum)0, 1, true })]
    [MGen.Tests.CustomAttribute(new object[0], NamedArgument = new object[] { typeof(MGen.Tests.CustomAttribute), "I\'m a string", (MGen.Tests.CustomAttributeEnum)0, 1, true })]
    public string Name
    {
        get
        {
            return _Name;
        }
        set
        {
            _Name = value;
        }
    }
    private string _Name;
        
    public HaveCustomAttributesModel()
    {
    }
        
}
```