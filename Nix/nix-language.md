# What is nix?

**Nix is basically a pure and functional programming language**

- A piece of Nix language code is a Nix expression. eg. `1 + 2`
- Evaluating a Nix expression produces a Nix value. `3`
- The content of a Nix file (file extension .nix) is a Nix expression.
- The Nix language uses lazy evaluation, and nix repl by default only computes values when needed.



**NOTE :** Whenever you encounter an equal sign (=) in Nix language code:
*  On its left is the assigned name
*  On its right is the value, delimited by a semicolon (;)

&nbsp;


## Attribute set { ... }

**An attribute set is a collection of name-value-pairs, where names must be unique**

```
{
  string = "hello";
  integer = 1;
  float = 3.141;
  bool = true;
  null = null;
  list = [ 1 "two" false ];
  attribute-set = {
    a = "hello";
    b = 2;
    c = 2.718;
    d = false;
  }; # comments are supported
}
```

 `Attribute set syntax: `
 - Attribute names usually do not need quotes
 - List syntax: list elements are separated by white space


### Recursive attribute set rec { ... }

Purpose of this is basically It allows access to attributes from within sets. It's declared with `rec` prepended.

```Expession
rec {
  one = 1;
  two = one + 1;
  three = two + 1;
}
```

``` Value
{ one = 1; three = 3; two = 2; }
```

> [!NOTE]
Elements in an attribute set can be declared in any order, and are ordered on evaluation.

&nbsp;


## let ... in ...

`let` expressions allow assigning names to values for repeated use.

```
let
  a = 1;
in
a + a
```
```
2
```

Names can be assigned in any order, and expressions on the right of the assignment (=) can refer to other assigned names.
```
let
  b = a + 1;
  a = 1;
in
a + b
```
>Only expressions within the let expression itself can access the newly declared names. The bindings have local scope. If you try to evaluate without let then it'll return error

&nbsp;

## Attribute access
Attributes in a set are accessed with a dot (.) and the attribute name. eg.,

```
let
  attrset = { x = 1; };
in
attrset.x
```
Accessing nested attributes works the same way.
```
let
  attrset = { a = { b = { c = 1; }; }; };
in
attrset.a.b.c
```


