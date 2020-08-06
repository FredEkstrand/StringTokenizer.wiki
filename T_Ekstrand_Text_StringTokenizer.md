# StringTokenizer Class
 

The String Tokenizer is the equivalent to Java version.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ekstrand.Text.StringTokenizer<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringTokenizer (in StringTokenizer.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class StringTokenizer : IEnumerator, 
	IEnumerable
```

**VB**<br />
``` VB
Public NotInheritable Class StringTokenizer
	Implements IEnumerator, IEnumerable
```

**C++**<br />
``` C++
public ref class StringTokenizer sealed : IEnumerator, 
	IEnumerable
```

**F#**<br />
``` F#
[<SealedAttribute>]
type StringTokenizer =  
    class
        interface IEnumerator
        interface IEnumerable
    end
```

The StringTokenizer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer__ctor">StringTokenizer()</a></td><td>
Constructor to initialize StringTokenizer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer__ctor_1">StringTokenizer(String)</a></td><td>
Constructor to initialize StringTokenizer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer__ctor_2">StringTokenizer(String, String)</a></td><td>
Constructor to initialize StringTokenizer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer__ctor_3">StringTokenizer(String, String, Boolean)</a></td><td>
Constructor to initialize String Tokenizer with defined string delimiters and return delimiters</td></tr></table>&nbsp;
<a href="#stringtokenizer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Text_StringTokenizer_Count">Count</a></td><td>
Calculates the number of tokens that would be generated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Text_StringTokenizer_Current">Current</a></td><td>
Gets the current element in the collection (Inherited from IEnumerator.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Text_StringTokenizer_Delimiters">Delimiters</a></td><td>
Replaces the current delimiters with the new given delimiters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Text_StringTokenizer_HasMoreTokens">HasMoreTokens</a></td><td>
Tests if there are more tokens available to be returned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Text_StringTokenizer_IsReturnDelimiters">IsReturnDelimiters</a></td><td>
If true, then the delimiter characters are also returned as tokens.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Text_StringTokenizer_StringSource">StringSource</a></td><td>
Replaces the string to be tokenized and reset tokenizer to the beginning.</td></tr></table>&nbsp;
<a href="#stringtokenizer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through a collection (Inherited from IEnumerable).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_MoveNext">MoveNext</a></td><td>
Advances the enumerator to the next element of the collection.(Inherited from IEnumerator.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_NextToken">NextToken()</a></td><td>
Returns the next token from this string tokenizer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_NextToken_1">NextToken(String)</a></td><td>
Returns the next token from this string tokenizer with specified delimiter</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_Reset">Reset</a></td><td>
Sets the enumerator to its initial position, which is before the first element in the collection.(Inherited from IEnumerator.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_ResetTokenizer">ResetTokenizer</a></td><td>
Sets the StringTokenizer to its starting position before tokenizing the given string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_TokensToArray">TokensToArray</a></td><td>
Return tokens based on current delimiters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Text_StringTokenizer_TokensToList">TokensToList</a></td><td>
Return tokens based on current delimiters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#stringtokenizer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />