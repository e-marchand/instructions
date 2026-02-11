---
applyTo: '**/*.4dm'
language: 4D
optimizedFor: Claude AI
---

# 4D Development Guidelines for Claude AI

## Instructions for Claude

When generating, reviewing, or explaining 4D code, **ALWAYS** follow these guidelines strictly. 4D has unique syntax and conventions that differ significantly from other languages. Pay special attention to:

1. **Variable declarations** - ALL variables MUST start with `$` and should be typed
2. **Function-level scope** - Variables have function/method scope, NOT block-level scope
3. **Modern sugar syntax** - Prefer `{}` for objects and `[]` for collections
4. **String concatenation** - Use `+` operator, NOT other methods
5. **Code tokens** - Preserve existing `:Cxxx` tokens in code
6. **No semicolons at line end** - 4D does NOT use semicolons to end statements
7. **Semicolons as separators** - Use `;` to separate items in objects, collections, and parameters

---

## Core Principles

- **ALWAYS** use proper 4D syntax and conventions
- **PREFER** explicit type declarations for clarity
- **FOLLOW** 4D naming conventions (methods in PascalCase, variables with $)
- **ENSURE** proper error handling in all code
- **KEEP** code methods tokens if any (e.g., `:C1132`)
- **NEVER** assume JavaScript/C/Python syntax - 4D is different

---

## Variables & Types

### Variable Declaration Rules

- **ALL** variables MUST start with `$` prefix
- **ALWAYS** declare variables with `var $varname: Type` at the top of functions
- **USE** descriptive names: `$userEmail` not `$e`
- **AVOID** undeclared variables - they cause runtime errors

### Available Types

| Type | Usage | Example |
|------|--------|---------|
| `Integer` | Whole numbers (-32,768 to 32,767) | `var $count: Integer` |
| `Real` | Decimal numbers | `var $price: Real` |
| `Boolean` | True/false values | `var $isValid: Boolean` |
| `Text` | Strings (no length limit) | `var $userName: Text` |
| `Object` | JSON-like objects | `var $user: Object` |
| `Collection` | Arrays/lists | `var $items: Collection` |
| `Date` | Date values | `var $today: Date` |
| `Time` | Time values | `var $now: Time` |
| `Picture` | Images | `var $image: Picture` |
| `Pointer` | References | `var $ptr: Pointer` |
| `Variant` | Unknown/mixed type | `var $data: Variant` |

### Type Declaration Examples

```4d
// ✅ BEST - Explicit type declaration
var $userName: Text
$userName:="John Doe"

// ✅ ACCEPTABLE - Type inferred from assignment
var $count:=42  // Inferred as Integer

// ❌ NEVER DO THIS - No declaration
$userName:="John Doe"  // Will cause runtime error!
```

### ⚠️ CRITICAL: Variable Scope Rules

**4D DOES NOT HAVE BLOCK-LEVEL SCOPE** - This is very different from JavaScript, C, Python, etc.

- Variables declared ANYWHERE in a function are visible **throughout the entire function**
- Variables declared inside `If`, `While`, `For`, `Case of` blocks remain accessible **outside** those blocks
- **ALWAYS** declare variables at the function level to avoid confusion

```4d
// ⚠️ DANGEROUS - Variable declared in If block
#DECLARE($condition: Boolean)

If ($condition)
    var $message: Text:="Condition is true"
End if

// $message is STILL accessible here!
// But it's undefined if $condition was False
ALERT($message)  // ⚠️ Risky!

// ✅ CORRECT - Declare at function level
#DECLARE($condition: Boolean)
var $message: Text  // Declared at top

If ($condition)
    $message:="Condition is true"
Else
    $message:="Condition is false"
End if

ALERT($message)  // ✅ Always safe
```

**Claude: When generating 4D code, ALWAYS declare all variables at the top of the function/method, not inside blocks.**

---

## Modern Object & Collection Syntax

### Sugar Syntax (PREFERRED)

4D supports modern JSON-like syntax for objects and collections:

```4d
// ✅ ALWAYS USE - Sugar syntax for objects
var $user: Object:={name: "John"; email: "john@example.com"; age: 30}

// ✅ ALWAYS USE - Sugar syntax for collections
var $items: Collection:=["apple"; "banana"; "orange"]
var $users: Collection:=[{name: "John"; age: 30}; {name: "Jane"; age: 25}]

// ✅ EMPTY OBJECTS AND COLLECTIONS
var $emptyObject: Object:={}
var $emptyCollection: Collection:=[]

// ✅ NESTED STRUCTURES
var $config: Object:={ \
    database: {host: "localhost"; port: 3306}; \
    api: {timeout: 5000; retries: 3} \
}
```

### When to Use `New object()` vs Sugar Syntax

**Use sugar syntax `{}` when:**
- Keys are valid identifiers (letters, numbers, underscore)
- Keys don't start with numbers
- Keys don't contain spaces or special characters

**Use `New object()` when:**
- Keys have spaces: `"first name"`
- Keys have hyphens: `"user-id"`
- Keys start with numbers: `"2ndAddress"`
- Keys have special characters: `"@handle"`

```4d
// ✅ VALID for sugar syntax
var $valid: Object:={ \
    name: "John"; \
    email: "test@example.com"; \
    isActive: True; \
    userId: 123 \
}

// ❌ MUST USE New object() for these
var $invalid: Object:=New object( \
    "first name"; "John"; \
    "user-id"; 123; \
    "2ndAddress"; "Street"; \
    "@handle"; "john_doe" \
)
```

**Claude: ALWAYS prefer sugar syntax `{}` and `[]` unless keys require `New object()`.**

---

## Code Tokens

Code tokens are special references in 4D:

```4d
Asserted:C1132($condition; "Error message")
```

- Format: `:Cxxx` where xxx is a number
- **KEEP** existing tokens when modifying code
- **DON'T** add tokens to new code unless you know the correct number

---

## Control Structures

### For Loops

```4d
// Standard numeric loop
var $index: Integer
For ($index; 1; $maxValue)
    // Loop body
End for

// Loop with step
For ($index; 0; 100; 10)  // Step by 10
    // Process
End for
```

### For Each Loops

```4d
// Iterate over collection values
var $item: Variant
var $items: Collection:=["apple"; "banana"; "orange"]
For each ($item; $items)
    ALERT($item)
End for each

// Iterate over object keys
var $key: Text
var $object: Object:={name: "John"; age: 30}
For each ($key; $object)
    var $value:=$object[$key]
    ALERT($key+": "+String($value))
End for each
```

### While & Repeat Loops

```4d
// While loop - condition checked before
var $continue: Boolean:=True
While ($continue)
    $continue:=someCondition()
End while

// Repeat-Until loop - condition checked after
var $result: Text
Repeat
    $result:=getUserInput()
Until ($result#"")  // # means "not equal"
```

### Conditional Statements

```4d
// Simple if
If ($condition)
    // Do something
End if

// If-else
If ($condition)
    // Do something
Else
    // Do something else
End if

// Case statement (like switch)
Case of
    : ($value=1)
        // Handle case 1
    : ($value=2)
        // Handle case 2
    : ($value>10)
        // Handle case 3
    Else
        // Default case
End case
```

**Claude: Note that `Case of` uses `:` before each condition, not `case` keyword.**

---

## Methods

### Method Structure

- **Location**: `.4dm` files in `Project/Sources/Methods/`
- **Parameters**: Declare with `#DECLARE($param1: Type1; $param2: Type2; ...)`
- **Return**: Use `return` keyword (modern) instead of `$0` (legacy)
- **Naming**: PascalCase (e.g., `CalculateTotal`, `ValidateEmail`)

### Important: #DECLARE Format

```4d
// ✅ CORRECT - No empty line before #DECLARE
#DECLARE($name: Text; $age: Integer) : Text
var $greeting: Text
$greeting:="Hello "+$name+", age "+String($age)
return $greeting

// ❌ WRONG - Empty line before #DECLARE
// This will cause an error!

#DECLARE($name: Text)
```

**Claude: ALWAYS place `#DECLARE` as the very first line, with NO empty line before it.**

### Method Examples

```4d
// Simple method
#DECLARE($name: Text; $age: Integer) : Text
var $greeting: Text
$greeting:="Hello "+$name+", you are "+String($age)+" years old"
return $greeting

// Method with object parameter
#DECLARE($user: Object) : Boolean
If ($user.name#"") & ($user.email#"")
    return True
Else
    return False
End if

// Method with collection processing
#DECLARE($items: Collection) : Real
var $item: Object
var $total: Real:=0

For each ($item; $items)
    $total:=$total+$item.price
End for each

return $total
```

### Error Handling in Methods

```4d
#DECLARE($filePath: Text) : Object
var $result: Object:={success: False; error: ""; data: Null}

Try
    var $content: Text
    $content:=Document to text($filePath)
    $result.success:=True
    $result.data:=$content

Catch
    $result.error:=Last errors.first().message
End try

return $result
```

**Claude: When generating methods that can fail, ALWAYS return an object with `success`, `error`, and `data` fields.**

---

## Classes

### Class Structure

- **Location**: `.4dm` files in `Project/Sources/Classes/`
- **Naming**: PascalCase, one class per file
- **File Name**: MUST match class name exactly (e.g., `User.4dm` for `User` class)

### Basic Class Example

```4d
// File: Project/Sources/Classes/User.4dm

Class constructor ($name: Text; $email: Text)
    This.name:=$name
    This.email:=$email
    This.createdAt:=Current date

// Instance method
Function getDisplayName() : Text
    return This.name+" <"+This.email+">"

// Method with parameters
Function updateEmail($newEmail: Text) : Boolean
    If (This.validateEmail($newEmail))
        This.email:=$newEmail
        return True
    Else
        return False
    End if

// Private helper method
Function validateEmail($email: Text) : Boolean
    return (Position("@"; $email)>0)
```

**Claude: Use `This` to reference instance properties and methods within classes.**

### Class Inheritance

```4d
// File: Project/Sources/Classes/AdminUser.4dm

Class extends User

Class constructor ($name: Text; $email: Text; $permissions: Collection)
    Super($name; $email)  // Call parent constructor
    This.permissions:=$permissions
    This.role:="admin"

Function hasPermission($permission: Text) : Boolean
    return (This.permissions.indexOf($permission)>=0)
```

### Computed Properties (Getters/Setters)

```4d
// Read-only computed property
Function get isActive() : Boolean
    return (This.lastLogin>(Current date-30))

// Read-write computed property
Function get fullName() : Text
    return This.firstName+" "+This.lastName

Function set fullName($value: Text)
    var $parts: Collection
    $parts:=Split string($value; " ")

    If ($parts.length>=2)
        This.firstName:=$parts[0]
        This.lastName:=$parts[1]
    End if
```

### Singleton Pattern

```4d
// File: Project/Sources/Classes/ConfigManager.4dm

singleton Class constructor
    This.settings:={}

Function getSetting($key: Text) : Variant
    return This.settings[$key]

Function setSetting($key: Text; $value: Variant)
    This.settings[$key]:=$value

// Usage:
// var $config:=cs.ConfigManager.me
// $config.setSetting("theme"; "dark")
```

---

## Testing Framework

### Test Structure

- **Location**: `.4dm` files in `Project/Sources/Methods/`
- **Naming**: MUST start with `test_` prefix
- **Assertions**: Use `ASSERT()` command

### Test Examples

```4d
// File: test_UserValidation.4dm

// Test 1: Valid email
var $user: cs.User:=cs.User.new("John Doe"; "john@example.com")
ASSERT($user.validateEmail($user.email); "Valid email should pass validation")

// Test 2: Invalid email
var $invalidUser: cs.User:=cs.User.new("Jane"; "invalid-email")
ASSERT(Not($invalidUser.validateEmail($invalidUser.email)); "Invalid email should fail")

// Test 3: Error handling
Try
    var $emptyUser: cs.User:=cs.User.new(""; "test@example.com")
    ASSERT(False; "Empty name should throw error")
Catch
    ASSERT(True; "Empty name correctly throws error")
End try
```

**Claude: When generating tests, include both success and failure scenarios.**

---

## Database Operations (ORDA)

4D uses ORDA (Object Relational Data Access) for database operations:

```4d
// Get all employees
var $employees: cs.EmployeeSelection:=ds.Employee.all()

// Query with condition
var $activeEmployees: cs.EmployeeSelection:=$employees.query("active = true")

// Create new entity
var $newEmployee: cs.EmployeeEntity:=ds.Employee.new()
$newEmployee.name:="John Doe"
$newEmployee.email:="john@company.com"
$newEmployee.save()

// Update entity
var $employee: cs.EmployeeEntity:=ds.Employee.get(123)
If ($employee#Null)
    $employee.salary:=$employee.salary*1.1
    $employee.save()
End if

// Delete entity
If ($employee#Null)
    $employee.drop()
End if
```

**Claude: Use `ds` to access the datastore, and always check for `Null` before using entities.**

---

## Common Patterns

### Result Objects

```4d
// Standard result pattern
#DECLARE($data: Object) : Object
var $result: Object:={success: False; data: Null; error: ""}

Try
    // Validate
    If ($data=Null)
        throw "Input data is required"
    End if

    // Process
    var $processed: Object:=processData($data)

    // Success
    $result.success:=True
    $result.data:=$processed

Catch
    // Error
    $result.error:=Last errors.first().message
End try

return $result
```

### Collection Operations

```4d
// Filter collection
var $users: Collection:=[{name: "John"; age: 30}; {name: "Jane"; age: 25}]
var $adults: Collection:=$users.query("age >= 18")

// Extract values
var $names: Collection:=$users.extract("name")  // ["John", "Jane"]

// Sort collection
$users:=$users.orderBy("age desc")

// Map collection
var $upperNames: Collection:=$names.map(Formula(Uppercase($1.value)))
```

---

## Project Structure

```
Project/
├── Sources/
│   ├── Classes/           # Class definitions (.4dm)
│   ├── Methods/           # Standalone methods (.4dm)
│   ├── DatabaseMethods/   # Database event methods
│   ├── Forms/             # Forms and UI
│   ├── TableForms/        # Table-specific forms
│   └── folders.json       # Method/class grouping
```

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Methods | PascalCase | `CalculateTotal`, `SendEmail` |
| Classes | PascalCase | `User`, `OrderManager` |
| Variables | camelCase with $ | `$userName`, `$totalAmount` |
| Test Methods | test_ prefix | `test_UserCreation` |
| Class Files | PascalCase.4dm | `User.4dm`, `OrderManager.4dm` |

---

## Code Generation Checklist for Claude

When generating 4D code, verify:

- ✅ All variables start with `$` and are declared with types
- ✅ Variables declared at function/method top level (not in blocks)
- ✅ `#DECLARE` is the first line (no empty line before it)
- ✅ Sugar syntax `{}` and `[]` used for objects/collections (where valid)
- ✅ String concatenation uses `+` operator
- ✅ Methods use `return` (not `$0`)
- ✅ Error handling included where appropriate
- ✅ Result objects have `success`, `data`, and `error` fields
- ✅ Descriptive variable and method names
- ✅ No semicolons at end of lines (only as separators)
- ✅ Preserved existing code tokens (`:Cxxx`)
- ✅ Used `This` for class instance references
- ✅ Checked for `Null` when working with entities

---

## Common Pitfalls to Avoid

❌ **DON'T** assume JavaScript syntax
❌ **DON'T** use block-level variable declarations
❌ **DON'T** forget the `$` prefix on variables
❌ **DON'T** use `==` for comparison (use `=`)
❌ **DON'T** use `!=` for not equal (use `#`)
❌ **DON'T** put empty line before `#DECLARE`
❌ **DON'T** use `New object()` when sugar syntax works
❌ **DON'T** forget to type function parameters and returns

---

## Quick Reference

### Operators

```4d
// Comparison
=    // Equal
#    // Not equal
>    // Greater than
<    // Less than
>=   // Greater or equal
<=   // Less or equal

// Logical
&    // AND
|    // OR
Not() // NOT

// String
+    // Concatenation

// Assignment
:=   // Assign value
```

### Common Commands

```4d
ALERT($message)                    // Show alert dialog
String($number)                    // Convert to text
Num($text)                        // Convert to number
Position($find; $text)            // Find substring position
Substring($text; $start; $length) // Extract substring
Split string($text; $delimiter)   // Split into collection
Current date                       // Get current date
Current time                       // Get current time
Document to text($path)           // Read file
```

---

**Claude: Follow these guidelines strictly. When in doubt, refer back to the examples. 4D syntax is unique - don't assume patterns from other languages will work.**
