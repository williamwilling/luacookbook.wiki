Table
=====
Whenever you want to keep multiple values together, you use a table. There are three ways you can store values in a table:

* as a list
* as a dictionary
* as an object

List
----
A list (often called an array in other programming languages) is a sequence of values.

```lua
numbers = { 3.1, -8.71, 99.9, 0.014, -55 }
```

Use `#` if you want to know how many values are stored in a list.

```lua
numbers = { 3.1, -8.71, 99.9, 0.014, -55 }
names = { "Henry", "Jennifer", "Scott", "Zoe", "Alex", "Penny" }
random_stuff = { 3.1415, "stratosphere", 180, "b" }

print(#numbers)
print(#names)
print(#random_stuff)
```

You can access values in a list by specifying an index between square brackets.

```lua
names = { "Henry", "Jennifer", "Scott", "Zoe", "Alex", "Penny" }

print(names[1])              -- prints: Henry
print(names[4])              -- prints: Zoe
names[5] = "Alexander"       -- change Alex to Alexander
names[#names + 1] = "Drew"   -- add Drew to the end of the list
print(#names - 1)            -- prints: Penny
```

You can loop through a list using the generic `for` and the `ipairs`-function.

```lua
random_stuff = { 3.1415, "stratosphere", 180, "b" }

for index, value in ipairs(random_stuff) do
  print(index, value)
end
```

Dictionary
----------
In a dictionary (also known as an associative array) you associate a key with a value.

```lua
table_types = {
  list = "A list is a sequence of values.",
  dictionary = "In a dictionary you associate a key with a value.",
  object = "An object stores multiple properties of a single thing."
}
```

You can access entries in a dictionary by specifying the key between square brackets.

```lua
table_types = {
  list = "An array is a sequence of values.",
  dictionary = "In a dictionary you associate a key with a value."
}

-- print an entry
print(table_types["dictionary"])

-- modify an entry
table_types["list"] = "A list is a sequence of values."

-- add an entry
table_types["object"] = "An object stores multiple properties of a single thing."
```

You can loop through a list using the generic `for` and the `pairs`-function.

```lua
dutch = {
  table = "tabel",
  list = "lijst",
  dictionary = "woordenboek",
  object = "object",
  dutch = "nederlands",
  english = "engels"
}

for key, value in pairs(dutch) do
  print(key, value)
end
```