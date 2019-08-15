# What is Regex?

Regex is a sequence of characters that define a search pattern. These patterns are string search algorithims that are used to find or find and replace operations on strings, or for input validation.

### Regex Cheat Sheet:

### Character classes
* .	any character except newline
* \w\d\s	word, digit, whitespace
* \W\D\S	not word, digit, whitespace
* [abc]	any of a, b, or c
* [^abc]	not a, b, or c
* [a-g]	character between a & g

### Anchors
* ^abc$	start / end of the string
* \b\B	word, not-word boundary
* Escaped characters
* \.\*\\	escaped special characters
* \t\n\r	tab, linefeed, carriage return

### Groups & Lookaround
* (abc)	capture group
* \1	backreference to group #1
* (?:abc)	non-capturing group
* (?=abc)	positive lookahead
* (?!abc)	negative lookahead

### **Quantifiers & Alternation**
* a*a+a?	0 or more, 1 or more, 0 or 1
* a{5}a{2,} exactly five, two or more
* a{1,3}	between one & three
* a+?a{2,}? match as few as possible
* ab|cd	match ab or cd

### Quantifiers Continued
* ?	The question mark indicates zero or one occurrences of the preceding element. For example, colou?r matches both 
*         "color" and "colour".
* *	The asterisk indicates zero or more occurrences of the preceding element. For example, ab*c matches "ac", "abc", 
*         "abbc", "abbbc", and so on.
* +	The plus sign indicates one or more occurrences of the preceding element. For example, ab+c matches "abc", "abbc", 
*         "abbbc", and so on, but not "ac".

* {n}[17]	        The preceding item is matched exactly n times.
* {min,}[17]	The preceding item is matched min or more times.
* {min,max}[17]	The preceding item is matched at least min times, but not more than max times.
