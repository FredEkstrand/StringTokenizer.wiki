# StringTokenizer Constructor (String, String)
 

Constructor to initialize StringTokenizer

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringTokenizer (in StringTokenizer.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public StringTokenizer(
	string str,
	string delim
)
```

**VB**<br />
``` VB
Public Sub New ( 
	str As String,
	delim As String
)
```

**C++**<br />
``` C++
public:
StringTokenizer(
	String^ str, 
	String^ delim
)
```

**F#**<br />
``` F#
new : 
        str : string * 
        delim : string -> StringTokenizer
```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to be tokenized.</dd><dt>delim</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String defined delimiters use to tokenized the given string</dd></dl>

## Remarks
String delimiters would be evaluate each character as separate delimiters to tokenize a given string.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringTokenizer">StringTokenizer Class</a><br /><a href="Overload_Ekstrand_Text_StringTokenizer__ctor">StringTokenizer Overload</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />