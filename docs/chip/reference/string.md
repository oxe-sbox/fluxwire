# string

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Text. Every function here is also a method of a string: text:upper().

### `string.byte(text: string, from: number, to: number)`

The character codes of the characters from … to; by default of the first.

### `string.char(code: number, ...)`

Gives: `string`

The text made of the characters with these codes.

### `string.find(text: string, pattern: string, start: number, plain: boolean)`

Where the pattern first matches: its first and last position, then its captures; nil for no match. The pattern is a Lua pattern (see string.match); with plain as true it is looked for as it stands.

```lua
local first, last = string.find("speed = 40", "%d+")
print(first, last)
print(string.find("3.5 volts", ".", 1, true))
```

### `string.format(pattern: string, ...)`

Gives: `string`

Fills a pattern: %d whole number, %f and %.2f decimals, %s text, %x hexadecimal, %5d and %05d width, %% a percent sign.

### `string.gmatch(text: string, pattern: string)`

Gives: `function`

For a loop over every match of the pattern: each turn gets the captures, or the whole match if the pattern has none.

```lua
for word in string.gmatch("red green blue", "%a+") do
	print(word)
end
```

### `string.gsub(text: string, pattern: string, replacement, most: number)`

The text with every match replaced, and how many were. The replacement is a text, in which %1 to %9 stand for the captures and %0 for the whole match, or a table that is asked with the first capture, or a function that gets the captures; false or nil from those two leaves the match as it is. most replaces only so many. The function must not wait.

```lua
print((string.gsub("hello world", "o", "0")))
print((string.gsub("a=1, b=2", "(%a)=(%d)", "%2=%1")))
print((string.gsub("3 apples", "%d+", function(n) return tostring(n * 2) end)))
```

### `string.len(text: string)`

The number of characters.

### `string.lower(text: string)`

Gives: `string`

The text in lower case.

### `string.match(text: string, pattern: string, start: number)`

What the pattern first matches: its captures, or the whole match if it has none; nil for no match. In a pattern, %a is a letter, %d a digit, %s a blank, %w a letter or digit, %p punctuation, %x a hex digit, . any character, and the upper-case letter the opposite (%S is no blank). [a-z_] is a set, [^,] everything but a comma. After a character, * is any number of it, + one or more, - as few as possible, ? one or none. ^ at the start and $ at the end bind the match to the text's ends. ( ) captures what stands between, () a position, %1 the first capture again. %bxy is a balanced pair, %f[set] a border. A % before any other character takes it as itself: %. is a dot.

```lua
local key, value = string.match("speed = 40", "(%a+)%s*=%s*(%d+)")
print(key, tonumber(value) + 2)
```

### `string.rep(text: string, times: number)`

Gives: `string`

The text repeated.

### `string.reverse(text: string)`

Gives: `string`

The text backwards.

### `string.split(text: string, separator: string)`

Gives: `string[]`

The pieces between the separators, as an array. The separator is plain text, not a pattern.

### `string.sub(text: string, from: number, to: number)`

Gives: `string`

The characters from … to. Negative positions count from the end: -1 is the last.

### `string.trim(text: string)`

Gives: `string`

The text without blanks at its ends.

### `string.upper(text: string)`

Gives: `string`

The text in upper case.

### `string:byte(from: number, to: number)`

The character codes of the characters from … to; by default of the first.

### `string:find(pattern: string, start: number, plain: boolean)`

Where the pattern first matches: its first and last position, then its captures; nil for no match. The pattern is a Lua pattern (see string.match); with plain as true it is looked for as it stands.

```lua
local first, last = string.find("speed = 40", "%d+")
print(first, last)
print(string.find("3.5 volts", ".", 1, true))
```

### `string:format(...)`

Gives: `string`

Fills a pattern: %d whole number, %f and %.2f decimals, %s text, %x hexadecimal, %5d and %05d width, %% a percent sign.

### `string:gmatch(pattern: string)`

Gives: `function`

For a loop over every match of the pattern: each turn gets the captures, or the whole match if the pattern has none.

```lua
for word in string.gmatch("red green blue", "%a+") do
	print(word)
end
```

### `string:gsub(pattern: string, replacement, most: number)`

The text with every match replaced, and how many were. The replacement is a text, in which %1 to %9 stand for the captures and %0 for the whole match, or a table that is asked with the first capture, or a function that gets the captures; false or nil from those two leaves the match as it is. most replaces only so many. The function must not wait.

```lua
print((string.gsub("hello world", "o", "0")))
print((string.gsub("a=1, b=2", "(%a)=(%d)", "%2=%1")))
print((string.gsub("3 apples", "%d+", function(n) return tostring(n * 2) end)))
```

### `string:len()`

The number of characters.

### `string:lower()`

Gives: `string`

The text in lower case.

### `string:match(pattern: string, start: number)`

What the pattern first matches: its captures, or the whole match if it has none; nil for no match. In a pattern, %a is a letter, %d a digit, %s a blank, %w a letter or digit, %p punctuation, %x a hex digit, . any character, and the upper-case letter the opposite (%S is no blank). [a-z_] is a set, [^,] everything but a comma. After a character, * is any number of it, + one or more, - as few as possible, ? one or none. ^ at the start and $ at the end bind the match to the text's ends. ( ) captures what stands between, () a position, %1 the first capture again. %bxy is a balanced pair, %f[set] a border. A % before any other character takes it as itself: %. is a dot.

```lua
local key, value = string.match("speed = 40", "(%a+)%s*=%s*(%d+)")
print(key, tonumber(value) + 2)
```

### `string:rep(times: number)`

Gives: `string`

The text repeated.

### `string:reverse()`

Gives: `string`

The text backwards.

### `string:split(separator: string)`

Gives: `string[]`

The pieces between the separators, as an array. The separator is plain text, not a pattern.

### `string:sub(from: number, to: number)`

Gives: `string`

The characters from … to. Negative positions count from the end: -1 is the last.

### `string:trim()`

Gives: `string`

The text without blanks at its ends.

### `string:upper()`

Gives: `string`

The text in upper case.
