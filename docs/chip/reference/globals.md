# Globals

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Angles(pitch: number, yaw: number, roll: number)`

Gives: `Angles`

Angles in degrees, as the engine's Angles. Angles() is 0 0 0, Angles( 5 ) is 5 5 5.

### `assert(value, message: string, ...)`

Stops with the message as the error when the value is false or nil; otherwise gives all its arguments back.

```lua
local Speed = Chip.Input("Speed", PortType.Number)
Speed.Changed:Connect(function(value)
	assert(value >= 0, "Speed must not be negative")
end)
```

### `Color(r: number, g: number, b: number, [a: number])`

Gives: `Color`

A colour from parts of 0 to 1; a is 1 by default.

### `error(message: string)`

Stops the chip with the message as its error; pcall catches it.

### `getmetatable(t: table)`

The metatable of a table, or nil. A metatable with a field __metatable shows that field instead and cannot be changed any more.

### `ipairs(t: table)`

For a loop over t[1], t[2], … up to the first nil: for i, value in ipairs( t ) do.

### `next(t: table, key)`

The key and value after the given key; with nil the first. Nil at the end.

### `pairs(t: table)`

For a loop over every key and value of a table: for key, value in pairs( t ) do.

### `pcall(f, ...)`

Calls f and catches errors: returns true and f's results, or false and the error. Running out of quota or memory cannot be caught.

### `print(...)`

Writes its arguments to your console, with a tab between them.

```lua
local A = Chip.Input("A", PortType.Number)
print("A is", A.Value)
```

### `Random([seed: number])`

Gives: `Random`

A generator of random numbers. With a seed it draws the same numbers every time, so a map, a puzzle or a pattern made from it comes out the same again; without one it differs every time. local r = Random( 42 ) print( r:Int( 1, 6 ), r:Float(), r:FromList( { "a", "b" } ) ). For a random colour: Color.FromHsv( r:Float( 360 ), 1, 1 ).

### `rawequal(a, b)`

Gives: `boolean`

Whether two values are the same, without asking __eq.

### `rawget(t: table, key)`

What the table itself holds under the key, without asking __index.

### `rawlen(t: table)`

Gives: `number`

The length of the table itself, without asking __len.

### `rawset(t: table, key, value)`

Gives: `table`

Writes into the table itself, without asking __newindex, and returns the table.

### `select(index, ...)`

The arguments from the given position on; a negative position counts from the end. With "#" the number of arguments, nils included.

```lua
local function count(...)
	return select("#", ...)
end
print(count("a", nil, "c"))
print(select(2, "a", "b", "c"))
```

### `setmetatable(t: table, meta: table)`

Gives: `table`

Gives a table a metatable and returns the table; nil takes it away. The metatable's fields say what the table does where a plain one stops: __index (a table that is asked for missing keys, or a function), __newindex, __call, __tostring, __eq, __lt, __le, __len, __concat, __unm, __add, __sub, __mul, __div, __mod, __pow, __idiv. This is how a class is written: methods in a table, and that table as __index of every object. A metamethod must not wait; only __call may.

```lua
local Counter = {}
Counter.__index = Counter
function Counter.new(start)
	return setmetatable({ value = start }, Counter)
end
function Counter:add(amount)
	self.value += amount
	return self
end
local hits = Counter.new(10)
print(hits:add(5).value)
```

### `tonumber(value, base: number)`

A text as a number, or nil if it is not one. With a base (2 to 36) it reads whole numbers in that base.

### `tostring(value)`

Gives: `string`

A value as text.

### `type(value)`

The type of a value as text: "nil", "boolean", "number", "string", "table", "function", "Vector3" and the other value types.

### `unpack(t: table, from: number, to: number)`

The values t[from] … t[to] as single results, by default the whole list: local a, b = unpack( pair ).

```lua
local function sum(a, b, c)
	return a + b + c
end
print(sum(unpack({1, 2, 3})))
```

### `Vector3(x: number, y: number, z: number)`

Gives: `Vector3`

A vector, as the engine's Vector3. Vector3() is 0 0 0, Vector3( 5 ) is 5 5 5, Vector3( 1, 2 ) is 1 2 0. + - * / make new vectors; nothing changes one in place.
