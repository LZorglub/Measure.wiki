#Custom Units

You can create new unit in your own library. The easy way is to inherited your class from derived unit.

```C#
class Calorie : Joule
{
    public Calorie()
    {
        this._symbol = "cal";
        this._baseConverter = new MultiplyConverter(4.184);
    }
}
```

Your custom assembly must be register in Unit class to be able to parse your new unit symbol
```C#
Unit.LoadAssembly(Assembly.GetExecutingAssembly());
```

