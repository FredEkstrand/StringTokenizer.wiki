# StringTokenizer.Count Property 
 

Calculates the number of tokens that would be generated.

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringTokenizer (in StringTokenizer.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public int Count { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Count As Integer
	Get
```

**C++**<br />
``` C++
public:
property int Count {
	int get ();
}
```

**F#**<br />
``` F#
member Count : int with get

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Return the number of calculated tokens that would be generated.

## Remarks
Calculation is based on current position in tokenizing the given string. The current position is not advanced during this operation.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringTokenizer">StringTokenizer Class</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />