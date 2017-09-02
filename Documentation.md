# Documentation

`Create a Menu`
To create a menu, you must first initialize a menu. You can do so like this:
    menu1 = menu("Menu Name Here! Must be a string!", ["Options go here in an Array", "You can put None if you 
    don't want options"])

`getName()`
Get's the name of the called menu.
Returns: `String`
Example:
    print(menu1.getString())

`getOptions()`
Get's the options associated with the menu.
Returns: `Array`
Example:
    print(', '.join(menu1.getOptions())

`displayName()`
Print's the name of the called menu.
Returns: `None`
Example:
    menu1.displayName()

`displayOptions()`
Print's the options of the called menu.
Returns: `None`
Example:
    menu1.displayOptions()
Output:
    1. Option 1
    2. Option 2
    3. Option 3