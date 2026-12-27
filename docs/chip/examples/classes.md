# Examples: classes

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/classes`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Classes 1: A counter object

```lua
--@name Classes 1: A counter object
-- Step 1 of 3 in examples/classes. Shows: a class as a table of methods, setmetatable with
-- __index, and objects that each keep their own state.
-- Try it: wire two Buttons into Left and Right and the outputs into Text Screens. Each button
-- has a counter of its own, and both counters are the same class. With nothing wired it counts
-- a few times by itself: read the console.
-- Next: 2_inheritance builds one class on another.
local In = Chip.Inputs { Left = PortType.Trigger, Right = PortType.Trigger }
local Out = Chip.Outputs { LeftCount = PortType.Number, RightCount = PortType.Number }

-- The class is a plain table. Its functions are the methods.
local Counter = {}
-- An object that lacks a key asks the __index of its metatable: here, the class itself.
Counter.__index = Counter

-- By custom the function that makes an object is called new.
function Counter.new(output, step)
	-- The object holds its own data. setmetatable gives it the class and returns it.
	return setmetatable({ count = 0, step = step or 1, output = output }, Counter)
end

-- A function written with : gets the object as self.
function Counter:press()
	self.count += self.step
	self.output.Value = self.count
	return self.count
end

local left, right = Counter.new(Out.LeftCount), Counter.new(Out.RightCount, 10)
In.Left.Changed:Connect(function() left:press() end)
In.Right.Changed:Connect(function() right:press() end)

left:press()
left:press()
right:press()
print(`left {left.count}, right {right.count}, the same class: {getmetatable(left) == getmetatable(right)}`)
```

## Classes 2: One class on another

```lua
--@name Classes 2: One class on another
-- Step 2 of 3 in examples/classes. Shows: a class that inherits from another, a method the
-- child replaces, a call of the parent's method, and __tostring for print.
-- Try it: wire numbers into Width and Height and Report into a Text Screen. With nothing
-- wired it prints three shapes: read the console.
-- Next: 3_operators makes + and == work on objects.
local In = Chip.Inputs { Width = PortType.Number, Height = PortType.Number }
local Report = Chip.Output("Report", PortType.String)

local Shape = {}
Shape.__index = Shape
-- tostring and print ask __tostring. A metamethod is looked for in the object's own metatable
-- only, never further up, so each class sets it for itself.
Shape.__tostring = function(self) return self:describe() end

function Shape.new(name)
	return setmetatable({ name = name }, Shape)
end
function Shape:area() return 0 end
function Shape:describe()
	return `{self.name} with an area of {math.round(self:area())}`
end

-- The child class: what it lacks, it asks Shape for.
local Rectangle = setmetatable({}, { __index = Shape })
Rectangle.__index = Rectangle
Rectangle.__tostring = Shape.__tostring

function Rectangle.new(width, height)
	-- Made by the parent, then turned into a Rectangle.
	local rectangle = Shape.new("rectangle")
	rectangle.width, rectangle.height = width, height
	return setmetatable(rectangle, Rectangle)
end
-- Replaces Shape's area. describe is still Shape's, and calls this one.
function Rectangle:area() return self.width * self.height end

local Square = setmetatable({}, { __index = Rectangle })
Square.__index = Square
Square.__tostring = Shape.__tostring

function Square.new(side)
	local square = setmetatable(Rectangle.new(side, side), Square)
	square.name = "square"
	return square
end
function Square:describe()
	-- The parent's method, called on this object: a dot, and self written out.
	return Rectangle.describe(self) .. `, side {self.width}`
end

local function show()
	local width, height = In.Width.Value, In.Height.Value
	local shape = if width == height then Square.new(width) else Rectangle.new(width, height)
	Report.Value = tostring(shape)
end
In.Width.Changed:Connect(show)
In.Height.Changed:Connect(show)

print(Shape.new("shape"))
print(Rectangle.new(3, 4))
print(Square.new(5))
```

## Classes 3: Operators

```lua
--@name Classes 3: Operators
-- Step 3 of 3 in examples/classes. Shows: metamethods, the fields of a metatable that say what
-- + * == < and tostring do with an object, and __index as a function, for a value that is
-- worked out when it is read.
-- Try it: wire two numbers into Halves and Thirds and Sum into a Text Screen: it adds so many
-- halves and thirds as fractions, never as decimals. With nothing wired: read the console.
local In = Chip.Inputs { Halves = PortType.Number, Thirds = PortType.Number }
local Sum = Chip.Output("Sum", PortType.String)

local function gcd(a, b)
	while b ~= 0 do a, b = b, a % b end
	return math.abs(a)
end

local Fraction = {}
local methods = {}

local function fraction(top, bottom)
	local divisor = gcd(top, bottom)
	if bottom < 0 then divisor = -divisor end
	return setmetatable({ top = top // divisor, bottom = bottom // divisor }, Fraction)
end

-- A whole number on either side of an operator counts as a fraction too.
local function read(value)
	return if type(value) == "number" then fraction(value, 1) else value
end

-- __index as a function is asked with the object and the key the object lacks.
Fraction.__index = function(self, key)
	if key == "decimal" then return self.top / self.bottom end
	return methods[key]
end
function methods:inverse() return fraction(self.bottom, self.top) end

Fraction.__add = function(a, b)
	a, b = read(a), read(b)
	return fraction(a.top * b.bottom + b.top * a.bottom, a.bottom * b.bottom)
end
Fraction.__mul = function(a, b)
	a, b = read(a), read(b)
	return fraction(a.top * b.top, a.bottom * b.bottom)
end
Fraction.__unm = function(a) return fraction(-a.top, a.bottom) end
-- == asks __eq only for two tables that are not the same one. ~= is its opposite.
Fraction.__eq = function(a, b) return a.top == b.top and a.bottom == b.bottom end
-- < asks __lt and <= asks __le. > and >= are the same two with the sides swapped.
Fraction.__lt = function(a, b) return a.top * b.bottom < b.top * a.bottom end
Fraction.__le = function(a, b) return a.top * b.bottom <= b.top * a.bottom end
Fraction.__tostring = function(a)
	return if a.bottom == 1 then tostring(a.top) else `{a.top}/{a.bottom}`
end

-- A metamethod must not wait: it stands where an operator stands. Only __call may.
local function show()
	local sum = fraction(math.floor(In.Halves.Value), 2) + fraction(math.floor(In.Thirds.Value), 3)
	Sum.Value = `{sum} = {sum.decimal}`
end
In.Halves.Changed:Connect(show)
In.Thirds.Changed:Connect(show)

local half, third = fraction(1, 2), fraction(1, 3)
print(half + third, half * third, half + 1, -half, half:inverse())
print(half == fraction(2, 4), half < third, half >= third, (half + third).decimal)
```
