The class name that is chosen for the interface is based on a regex pattern and a template that uses group matches from the regex pattern. The default regex pattern is `^(I(?<interfaceName>[A-Z]\w+)|(?<name>\w+))$` and the default template is `{{interfaceName | name}}Model`. In the default regex pattern, the `interfaceName` and `name` groups are part of the pattern. That means if those groups are a match then the value for those groups can be used in the template. In the default template, the expression `{{interfaceName | name}}` means the `interfaceName` group value will be used, and if that group did not match then the `name` group value will be used, else an empty string will be used. These defaults can be overridden in the `[Generate]` attribute. Here is a simple example of how it works:

```
[Generate(
    SourceNamePattern = @"^IHaveA(?<name>[A-Z]\w+)$",
    DestinationNamePattern = "{{name}}Class")]
public interface IHaveACustomNamePattern
{
}
```

The generated code will look like:

```
public class CustomNamePatternClass : IHaveACustomNamePattern
{
    public CustomNamePatternClass()
    {
    }
        
}
```
