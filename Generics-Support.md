An interface can have generic parameters with constraints. Here is a simple example of how it works:

```
[Generate]
public interface IAmAPair<TKey, TValue>
    where TKey : struct
    where TValue : class?, new()
{
    TKey Key { get; set; }
    TValue Value { get; set; }
}
```

The generated code will look like:

```
public class AmAPairModel<TKey, TValue>
    where TKey : struct
    where TValue : class?, new()
{
    public TKey Key
    {
        get
        {
            return _Key;
        }
        set
        {
            _Key = value;
        }
    }
    private TKey _Key;

    public TValue Value
    {
        get
        {
            return _Value;
        }
        set
        {
            _Value = value;
        }
    }
    private TValue _Value;
}
```