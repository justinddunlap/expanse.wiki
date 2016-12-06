# Expanse

<table>
<tbody>
<tr>
<td><a href="#arrayextensions">ArrayExtensions</a></td>
<td><a href="#collectionextensions">CollectionExtensions</a></td>
</tr>
<tr>
<td><a href="#colorextensions">ColorExtensions</a></td>
<td><a href="#comparerextensions">ComparerExtensions</a></td>
</tr>
<tr>
<td><a href="#dictionaryextensions">DictionaryExtensions</a></td>
<td><a href="#enumerableextensions">EnumerableExtensions</a></td>
</tr>
<tr>
<td><a href="#listextensions">ListExtensions</a></td>
<td><a href="#numericextensions">NumericExtensions</a></td>
</tr>
<tr>
<td><a href="#randomextensions">RandomExtensions</a></td>
<td><a href="#stringextensions">StringExtensions</a></td>
</tr>
<tr>
<td><a href="#typeextensions">TypeExtensions</a></td>
<td><a href="#functionalequalitycomparer\`2">FunctionalEqualityComparer\`2</a></td>
</tr>
</tbody>
</table>


## ArrayExtensions

Extends arrays by adding the static methods from the <a href="#system.array">System.Array</a> and <a href="#system.buffer">System.Buffer</a> classes to the instance methods available.

### BlockCopy(source, sourceOffset, dest, destOffset, byteCount)

Copies a specified number of bytes from a source array starting at a particular offset to a destination array starting at a particular offset. Syntatic sugar for <a href="#system.buffer.blockcopy(system.array,system.int32,system.array,system.int32,system.int32)">System.Buffer.BlockCopy(System.Array,System.Int32,System.Array,System.Int32,System.Int32)</a>.

| Name | Description |
| ---- | ----------- |
| source | *System.Array*<br>The source buffer. |
| sourceOffset | *System.Int32*<br>The zero-based byte offset into source. |
| dest | *System.Array*<br>The destination buffer. |
| destOffset | *System.Int32*<br>The zero-based byte offset into dest. |
| byteCount | *System.Int32*<br>The number of bytes to copy. |

*System.ArgumentNullException:* source or dest is null.

*System.ArgumentException:* source or dest is not an array of primitives. -or- The number of bytes in source is less than srcOffset plus byteCount. -or- The number of bytes in dest is less than destOffset plus byteCount.

*System.ArgumentOutOfRangeException:* sourceOffset, destOffset, or byteCount is less than 0.

### ByteLength(arr)

Returns the number of bytes in the specified array of primitive values.

| Name | Description |
| ---- | ----------- |
| arr | *System.Array*<br>An array of primitive values. |

#### Returns

The number of bytes in the array.

*System.ArgumentNullException:* arr is null

*System.ArgumentException:* The array is not an array of primitives

*System.OverflowException:* The array's size in bytes is larger than 2 GB

### Clear(arr, start, length)

Sets a range of elements in an array to the default value for the array type - for example, zero, false, or null.

| Name | Description |
| ---- | ----------- |
| arr | *System.Array*<br>The array to clear elements of. |
| start | *System.Int32*<br>The starting index of the |
| length | *System.Int32*<br> |


## CollectionExtensions

Adds extension methods to the <a href="#system.collections.generic.icollection\`1">System.Collections.Generic.ICollection\`1</a> and <a href="#system.collections.icollection">System.Collections.ICollection</a> classes.


## ColorExtensions

Adds extension methods to the <a href="#system.drawing.color">System.Drawing.Color</a> class.


## ComparerExtensions

Adds extension methods to the <a href="#system.collections.iequalitycomparer">System.Collections.IEqualityComparer</a> and <a href="#system.collections.icomparer">System.Collections.IComparer</a> classes.

### AllowNulls(comparer)

Given an IEqualityComparer instance, returns a wrapper IEqualityComparer instance that is guaranteed not to throw an exception when null values are passed to it.

| Name | Description |
| ---- | ----------- |
| comparer | *System.Collections.IEqualityComparer*<br> |

#### Returns



### ToGenericComparer\`\`1(comparer)

Given a non-generic IEqualityComparer instance, returns an IEqualityComparer<T> wrapper for it.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| comparer | *System.Collections.IEqualityComparer*<br> |

#### Returns




## DictionaryExtensions

Adds extension methods to the <a href="#system.collections.generic.idictionary\`2">System.Collections.Generic.IDictionary\`2</a> and <a href="#system.collections.idictionary">System.Collections.IDictionary</a> classes.

### SetRange\`\`2(dict, seq)

Sets the values for a range of keys.

#### Type Parameters

- K - 
- V - 

| Name | Description |
| ---- | ----------- |
| dict | *System.Collections.Generic.Dictionary{\`\`0,\`\`1}*<br> |
| seq | *System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`\`0,\`\`1}}*<br> |

### ToDictionary(col)

Converts

| Name | Description |
| ---- | ----------- |
| col | *System.Collections.Specialized.NameValueCollection*<br> |

#### Returns



### ToNameValueCollection(seq)

Converts the specified IDictionary<T> to a new <a href="#system.collections.specialized.namevaluecollection">System.Collections.Specialized.NameValueCollection</a> instance.

| Name | Description |
| ---- | ----------- |
| seq | *System.Collections.Generic.IDictionary{System.String,System.String}*<br>The sequence of key-value pairs to add to the returned NameValueCollection. |

#### Returns

A <a href="#system.collections.specialized.namevaluecollection">System.Collections.Specialized.NameValueCollection</a> containing the key-value pairs passed in.

### ToNameValueCollection(seq)

Adds a sequence of key-value pairs to a new <a href="#system.collections.specialized.namevaluecollection">System.Collections.Specialized.NameValueCollection</a> instance and returns the new instance.

| Name | Description |
| ---- | ----------- |
| seq | *System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,System.String}}*<br>The sequence of key-value pairs to add to the returned NameValueCollection. |

#### Returns

A <a href="#system.collections.specialized.namevaluecollection">System.Collections.Specialized.NameValueCollection</a> containing the key-value pairs passed in.


## EnumerableExtensions

Adds extension methods to the <a href="#system.collections.generic.ienumerable\`1">System.Collections.Generic.IEnumerable\`1</a> and <a href="#system.collections.ienumerable">System.Collections.IEnumerable</a> classes.

### Clump\`\`1(source, size)

Groups items into same-sized clumps.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{\`\`0}*<br>The source list of items. |
| size | *System.Int32*<br>The maximum length of each generated clump. |

#### Returns

A list of list of items, where each list of items is no larger than the length given.

### ConcatAll\`\`1(first, enumerables)

Concatenates the specified enumerables onto the end of the specified first enumerable, and returns a single enumerable sequence that iterates over each of them in order.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| first | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |
| enumerables | *System.Collections.Generic.IEnumerable{\`\`0}[]*<br> |

#### Returns



### Consume\`\`1(seq)

Consumes the specified sequence. This causes the sequence to be fully generated without the overhead of generating an output data structure.

#### Type Parameters

- T - The element type of the sequence.

| Name | Description |
| ---- | ----------- |
| seq | *System.Collections.Generic.IEnumerable{\`\`0}*<br>The sequence to be consumed. |

### EmptyIfNull\`\`1(seq)

Returns the specified sequence, or an empty sequence of the same type if the specified sequence is a null reference.

#### Type Parameters

- T - The type of the elements of seq.

| Name | Description |
| ---- | ----------- |
| seq | *System.Collections.Generic.IEnumerable{\`\`0}*<br>The sequence to return if it is not null. |

#### Returns

The sequence specified in seq if it is not null - otherwise an empty sequence of the same element type will be returned.

### Except\`\`1(set, exclude)

Returns all elements in the specified set that are not also included in the list of elements specified in exclude.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| set | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |
| exclude | *\`\`0[]*<br> |

#### Returns



### Flatten\`\`1(seq)

Flattens a sequence of enumerables into a single enumerable instance containing all of the elements in each of the enumerables in the sequence.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| seq | *System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{\`\`0}}*<br> |

#### Returns



### GroupBy\`\`2(source, keySelector, comparer)

Given a sequence sorted such that all data

#### Type Parameters

- T - 
- K - 

| Name | Description |
| ---- | ----------- |
| source | *Expanse.Util.IAdjacentEnumerable{\`\`0}*<br> |
| keySelector | *System.Func{\`\`0,\`\`1}*<br> |
| comparer | *System.Collections.Generic.IEqualityComparer{\`\`1}*<br> |

#### Returns



### IsNullOrEmpty\`\`1(seq)

Returns whether the sequence is null or has no elements. In order to determine this, the first element in the sequence will be enumerated if the sequence is not null.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| seq | *System.Collections.Generic.IEnumerable{\`\`0}*<br> |

#### Returns




## ListExtensions

Adds extension methods to the <a href="#system.collections.generic.ilist\`1">System.Collections.Generic.IList\`1</a> and <a href="#system.collections.ilist">System.Collections.IList</a> classes.

### BinarySearch\`\`1(list, compare)

Searches a sorted list for an item for which compare returns 0.

#### Type Parameters

- T - The type of the items in the list

| Name | Description |
| ---- | ----------- |
| list | *System.Collections.Generic.IList{\`\`0}*<br>The list of items to search |
| compare | *System.Func{\`\`0,System.Int32}*<br>A delegate that returns a numeric comparison result given a single item from the list. |

#### Returns

The index of the matching item in the list, if any, or the bitwise complement of the index the item would be inserted at if it was present in the list.

### FirstIndex\`\`1(list, match)

Returns the index of first item in the given list that satisfies the specified match condition.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| list | *System.Collections.Generic.IList{\`\`0}*<br> |
| match | *System.Predicate{\`\`0}*<br> |

#### Returns



### Last\`\`1(list, predicate, throwIfNotFound, defaultVal)

A version of <a href="#system.linq.enumerable.last\`\`1(system.collections.generic.ienumerable{\`\`0},system.func{\`\`0,system.boolean})">System.Linq.Enumerable.Last\`\`1(System.Collections.Generic.IEnumerable{\`\`0},System.Func{\`\`0,System.Boolean})</a> optimized for <a href="#system.collections.generic.ilist\`1">System.Collections.Generic.IList\`1</a> instances, such that the full sequence does not have to be enumerated. Based on the value of throwIfNotFound, optionally acts like <a href="#system.linq.enumerable.lastordefault\`\`1(system.collections.generic.ienumerable{\`\`0},system.func{\`\`0,system.boolean})">System.Linq.Enumerable.LastOrDefault\`\`1(System.Collections.Generic.IEnumerable{\`\`0},System.Func{\`\`0,System.Boolean})</a>.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| list | *System.Collections.Generic.IList{\`\`0}*<br> |
| predicate | *System.Predicate{\`\`0}*<br> |
| throwIfNotFound | *System.Boolean*<br> |
| defaultVal | *\`\`0*<br> |

*System.InvalidOperationException:* If throwIfNotFound is true and there are no elements in the list.

#### Returns

The last element in list, or defaultVal if throwIfNotFound is false and there are no elements in the list.

### Last\`\`1(list, predicate)

A version of <a href="#system.linq.enumerable.last\`\`1(system.collections.generic.ienumerable{\`\`0},system.func{\`\`0,system.boolean})">System.Linq.Enumerable.Last\`\`1(System.Collections.Generic.IEnumerable{\`\`0},System.Func{\`\`0,System.Boolean})</a> optimized for <a href="#system.collections.generic.ilist\`1">System.Collections.Generic.IList\`1</a> instances, such that the full sequence does not have to be enumerated.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| list | *System.Collections.Generic.IList{\`\`0}*<br> |
| predicate | *System.Predicate{\`\`0}*<br> |

*System.InvalidOperationException:* If there are no elements in the list.

#### Returns

The last element in list.

### LastOrDefault\`\`1(list, predicate)

A version of <a href="#system.linq.enumerable.lastordefault\`\`1(system.collections.generic.ienumerable{\`\`0},system.func{\`\`0,system.boolean})">System.Linq.Enumerable.LastOrDefault\`\`1(System.Collections.Generic.IEnumerable{\`\`0},System.Func{\`\`0,System.Boolean})</a> optimized for <a href="#system.collections.generic.ilist\`1">System.Collections.Generic.IList\`1</a> instances, such that the full sequence does not have to be enumerated, and allowing for a default value other than the default value of T.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| list | *System.Collections.Generic.IList{\`\`0}*<br> |
| predicate | *System.Predicate{\`\`0}*<br> |

#### Returns



### Reverse\`\`1(list)

Returns a sequence that contains all of the items in the specified list in reverse order. This method is more efficient than Enumerable.Reverse when working with lists because it uses list indexes to generate the reversed sequence.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| list | *System.Collections.Generic.IList{\`\`0}*<br> |

#### Returns



### Split\`\`1(seq, separator, ignoreDefaultElements, start, end)

Splits the specified sequence into sub-sequences, based on the specified separator element, optionally ignoring sub-sequences consisting of only null/default-valued elements.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| seq | *System.Collections.Generic.IList{\`\`0}*<br>The sequence to split into sub-sequences. |
| separator | *\`\`0*<br>The separator to use as a boundary when separating sub-sequences. |
| ignoreDefaultElements | *System.Boolean*<br> |
| start | *System.Int32*<br>The position within the sequence a which to start generating sub-sequences. |
| end | *System.Int32*<br>The position within the sequence a which to stop generating sub-sequences. |

#### Returns




## NumericExtensions

Adds extension methods to the BCL's numeric datatypes.

### Median(source, isPreSorted)

Returns a <a href="#system.double">System.Double</a> sequence's median value.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{System.Double}*<br>The sequence to return a median value from. The sequence must contain at least one value. |
| isPreSorted | *System.Boolean*<br>Specifies whether the sequence is already sorted in ascending numerical order. If true, the sequence will be used as-is. If false, a copy of the sequence will be sorted before the median is calculated. |

#### Returns

The sequence's median value.

*System.InvalidOperationException:* The sequence contains no elements.

### Median(source, isPreSorted)

Returns a <a href="#system.int32">System.Int32</a> sequence's median value.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{System.Int32}*<br>The sequence to return a median value from. The sequence must contain at least one value. |
| isPreSorted | *System.Boolean*<br>Specifies whether the sequence is already sorted in ascending numerical order. If true, the sequence will be used as-is. If false, a copy of the sequence will be sorted before the median is calculated. |

#### Returns

The sequence's median value.

*System.InvalidOperationException:* The sequence contains no elements.

### Median(source, isPreSorted)

Returns a <a href="#system.single">System.Single</a> sequence's median value.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{System.Single}*<br>The sequence to return a median value from. The sequence must contain at least one value. |
| isPreSorted | *System.Boolean*<br>Specifies whether the sequence is already sorted in ascending numerical order. If true, the sequence will be used as-is. If false, a copy of the sequence will be sorted before the median is calculated. |

#### Returns

The sequence's median value.

*System.InvalidOperationException:* The sequence contains no elements.

### Percentile(sortedData, p)

Given an array of double-precision floating-point values that are assumed to already be sorted, returns the value of the percentile bracket specified by p.

| Name | Description |
| ---- | ----------- |
| sortedData | *System.Double[]*<br>An already-sorted array of double-precision floating-point values. |
| p | *System.Double*<br>The percentile bracket to return. |

#### Returns

The value of the percentile bracket specified by p.

### Round(value, digits)

Rounds a decimal value to a specified number of fractional digits. Syntatic sugar for Math.Round(decimal, int).

| Name | Description |
| ---- | ----------- |
| value | *System.Decimal*<br>A decimal number to be rounded. |
| digits | *System.Int32*<br>The number of decimal places in the return value. |

#### Returns

The number nearest to value that contains a number of fractional digits equal to digits.

### Round(value, digits)

Rounds a double-precision floating-point value to a specified number of fractional digits. Syntatic sugar for Math.Round(double, int).

| Name | Description |
| ---- | ----------- |
| value | *System.Double*<br>A double-precision floating-point number to be rounded. |
| digits | *System.Int32*<br>The number of fractional digits in the return value. |

#### Returns

The number nearest to value that contains a number of fractional digits equal to digits.


## RandomExtensions

Adds extension methods to the <a href="#system.random">System.Random</a> class.

### Choose\`\`1(rand, seq, weightSelector, totalWeight)

Uses a weighted random algorithm to choose an item from the sequence of items passed in.

#### Type Parameters

- TItem - 

| Name | Description |
| ---- | ----------- |
| rand | *System.Random*<br>The random number generator to use. |
| seq | *System.Collections.Generic.IEnumerable{\`\`0}*<br>The sequence to select an item from. |
| weightSelector | *System.Func{\`\`0,System.Double}*<br>The expression to use to select a weight for each item. |
| totalWeight | *System.Double*<br>The total weight of all the items in the sequence. |

#### Returns

The item selected via the weighted random algorithm.

### Choose\`\`1(rand, seq, weightSelector)

Uses a weighted random algorithm to choose an item from the sequence of items passed in.

#### Type Parameters

- TItem - 

| Name | Description |
| ---- | ----------- |
| rand | *System.Random*<br>The random number generator to use. |
| seq | *System.Collections.Generic.IEnumerable{\`\`0}*<br>The sequence to select an item from. |
| weightSelector | *System.Func{\`\`0,System.Double}*<br>The expression to use to select a weight for each item. |

#### Returns

The item selected via the weighted random algorithm.

### Choose\`\`1(rand, seq)

Chooses a random item from the sequence of items passed in.

#### Type Parameters

- TItem - 

| Name | Description |
| ---- | ----------- |
| rand | *System.Random*<br>The random number generator to use. |
| seq | *System.Collections.Generic.IList{\`\`0}*<br>The list to select an item from. |

#### Returns

The random item that was selected.


## StringExtensions

Contains extension methods for working with strings, StringBuilders, and character arrays.

### AsString(chars)

Returns a new string instance made up of the specified characters.

| Name | Description |
| ---- | ----------- |
| chars | *System.Char[]*<br> |

#### Returns



### AsString(chars)

Returns a new string instance made up of the specified characters.

| Name | Description |
| ---- | ----------- |
| chars | *System.Collections.Generic.IEnumerable{System.Char}*<br> |

#### Returns



### Between(str, l, r)

Returns a string containing all of the characters that fall after the first occurrence of l and before the first subsequent occurrence of r in the source string specified in str.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>The source string. |
| l | *System.String*<br> |
| r | *System.String*<br> |

#### Returns



### ContainsSimple(search, match, ignoreCase)

Returns whether search contains the string specified in match, using a simple, high-performance invariant ASCII comparison.

| Name | Description |
| ---- | ----------- |
| search | *System.String*<br> |
| match | *System.String*<br> |
| ignoreCase | *System.Boolean*<br> |

#### Returns



### IsNullOrEmpty(str)

Returns whether the specified string is null or an empty string. Syntatic sugar for String.IsNullOrEmpty.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |

#### Returns



### IsNullOrWhiteSpace(str)

Returns whether the specified string is null, empty, or contains only whitespace characters. Syntatic sugar for String.IsNullOrWhiteSpace.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |

#### Returns



### LeftOf(str, c)

Returns the portion of str that is to the left of the first occurrence of the character specified by c, or the entire string if the specified character is not present in the string.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |
| c | *System.Char*<br> |

#### Returns



### LeftOf(str, c)

Returns the portion of str that is to the left of the first occurrence of any of the characters specified in c, or the entire string if none of the specified characters are present in the string.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |
| c | *System.Char[]*<br> |

#### Returns



### LeftOf(str, referenceIndex)

Returns the portion of str that falls to the left of the specified character index. If the index is greater than or equal to the length of the string, the whole string is returned. If the index is less than or equal to zero, an empty string is returned.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |
| referenceIndex | *System.Int32*<br> |

#### Returns



### LeftOf(str, c)

Returns the portion of str that is to the left of the first occurrence of the string specified by s, or the entire string if 
| Name | Description |
| ---- | ----------- |
| s | *Unknown type*<br> |
 is not present in str.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |
| c | *System.String*<br> |

#### Returns



### ToTitleCase(str, culture)

Converts the words in the specified string to title case using the specified culture.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>The string to convert to title case. |
| culture | *System.Globalization.CultureInfo*<br>The <a href="#system.globalization.cultureinfo">System.Globalization.CultureInfo</a> instance to use to convert the string to title case. |

#### Returns

The string with all of its words converted to title case.

### ToTitleCase(str, textInfo)

Converts the words in the specified string to title case using the specified textInfo.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>The string to convert to title case. |
| textInfo | *System.Globalization.TextInfo*<br>The <a href="#system.globalization.textinfo">System.Globalization.TextInfo</a> instance to use to convert the string to title case. |

#### Returns

The string with all of its words converted to title case.

### ToTitleCase(str)

Converts the words in the specified string to title case using the current thread's culture.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br>The string to convert to title case. |

#### Returns

The string with all of its words converted to title case.

### Truncate(str, maxLen, terminator, appendTerminator)

Truncates the string specified in str to the length specified in maxLen, optionally appending or overwriting the specified terminator (eg, an ellipsis) at the end of the string if the string is longer than maxLen.

| Name | Description |
| ---- | ----------- |
| str | *System.String*<br> |
| maxLen | *System.Int32*<br> |
| terminator | *System.String*<br> |
| appendTerminator | *System.Boolean*<br> |

#### Returns




## TypeExtensions

Adds extension methods to the <a href="#system.type">System.Type</a> class.

### CreateInstance\`\`1(this, nonPublic)

Creates and returns an instance of the specified type.

#### Type Parameters

- T - Generic type parameter.

| Name | Description |
| ---- | ----------- |
| this | *System.Type*<br>The @this to act on. |
| nonPublic | *System.Boolean*<br>true to non public. |

#### Returns

The newly-created instance.

### CreateInstance\`\`1(type, args, activationAttributes)

Creates and returns an instance of the specified type, using the constructor that best matches the specified parameters.

#### Type Parameters

- T - The type to cast the instance to when returning it.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type to create an instance of. |
| args | *System.Object[]*<br>The arguments to pass to the constructor that is used to create the instance. |
| activationAttributes | *System.Object[]*<br>An array of one or more attributes that can participate in activation, or null if no attributes should be used. See the matching constructor on <a href="#system.type">System.Type</a> for more info. |

#### Returns

The newly-created instance.

### CreateInstance\`\`1(type)

Creates and returns an instance of the specified type.

#### Type Parameters

- T - The type to cast the instance to when returning it.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type to create an instance of. |

#### Returns

The newly-created instance.


## FunctionalEqualityComparer\`2

An equality comparer that applies a function to each item to be compared and compares the results to determine whether the items are equal.

#### Type Parameters

- TItem - 
- TCompare - 

### Expanse.Util.WindowItem\`1.After

Gets the elements in the window that fall after the current element.

### Expanse.Util.WindowItem\`1.AfterCount

Gets the number of elements inside this window that occur after the current element.

### Expanse.Util.WindowItem\`1.All

Gets all of the elements in the window, including the elements before the current element, the current element, and the elements after the current element.

### Expanse.Util.WindowItem\`1.Before

Gets the elements in the window that fall before the current element.

### Expanse.Util.WindowItem\`1.BeforeCount

Gets the number of elements inside this window that occurred before the current element.

### Expanse.Util.WindowItem\`1.Current

Gets the current element (the element this window instance is for).

### Expanse.Util.WindowItem\`1.Index

Gets the index of the current element.

### Expanse.Util.WindowItem\`1.Next

Gets the element after the current element.

### Expanse.Util.WindowItem\`1.Prev

Gets the element before the current element.
