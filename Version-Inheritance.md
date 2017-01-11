Note: all the (draft) code is available at The code (draft) is available at https://transfer.sh/18uUn/version-inheritance.tar.gz.

Problem Description
===================

Suppose there are only two versions: _v1_ and _v2_ in the package _example_.
The code in this section follows an approach similar to what we tried to do before our current approach. It didn't work well because of the problems to be presented.

```
.
├── example
│   ├── __init__.py
│   ├── v1
│   │   ├── __init__.py
│   │   ├── myclass.py
│   │   └── myenum.py
│   └── v2
│       ├── __init__.py
│       ├── myclass.py
│       └── myenum.py
├── v1.py
└── v2.py
```
Different Enums
---------------
In the _v2_ specification, a value was changed and a name, added.

File _example/v1/myenum.py_
```python
from enum import Enum

class MyEnum(Enum):
    ENUM_01 = 1
```

File _example/v2/myenum.py_
```python
from enum import Enum

class MyEnum(Enum):
    ENUM_01 = 10
    ENUM_02 = 20
```

Different class attributes
--------------------------
_attr_0_ was removed and _attr_z_, renamed.

File _example/v1/myclass.py_
```python
from pyof.foundation.base import GenericStruct
from pyof.foundation.basic_types import UBInt8
from example.v1.myenum import MyEnum

class MyClass(GenericStruct):
    attr_0 = UBInt8(enum_ref=MyEnum)
    attr_a = UBInt8(enum_ref=MyEnum)
    attr_z = UBInt8(enum_ref=MyEnum)
    attr_c = UBInt8(enum_ref=MyEnum)

    def __init__(self, attr_a=None):
        if attr_a is None:
            self.attr_a = MyEnum.ENUM_01
```

File _example/v2/myclass.py_
```python
from pyof.foundation.basic_types import UBInt8
from example.v1.myclass import MyClass as MyClassV1
from example.v2.myenum import MyEnum

class MyClass(MyClassV1):
    attr_a = UBInt8(enum_ref=MyEnum)
    attr_b = UBInt8(enum_ref=MyEnum)
    attr_c = UBInt8(enum_ref=MyEnum)
```

Problems found
--------------

Let's run a simple program to print the instance attributes.
The only relevant difference is in the second line:

File _v1.py_
```python
import pprint
from example.v1.myclass import MyClass

pprint.pprint(MyClass().__dict__)
```

File _v2.py_
```python
import pprint
from example.v2.myclass import MyClass

pprint.pprint(MyClass().__dict__)
print('ENUM_01 is 10 in v2, not 1.')
```

Output of _v1.py_ (run in the same folder)
```
{'attr_a': <MyEnum.ENUM_01: 1>}
```

Output of _v2.py_ (run in the same folder)
```
{'attr_a': <MyEnum.ENUM_01: 1>}
ENUM_01 is 10 in v2, not 1.
```

We can notice the following problems:

1. _v2/myclass.py_ imports `MyEnum` from `v2.myenum` but `v1.myenum` is used instead. This happens because the code in _v1/myclass.py_ (parent class) uses `v1.myenum` in its constructor;
2. Some class attributes were rewritten because the child class `__ordered__` is empty. The worst case is when no class attributes are changed (== ctrl+c, ctrl+v == difficult to maintain).

Other problems that don't happen in the example:

1. If a class is not changed at all, we must create a file in _v2_ so the user can import from `example.v2`.
2. [[Issue 157 | https://github.com/kytos/python-openflow/issues/157]]: currently, OF version is hard coded, so it will be _v0x01_ when extended by _v0x01_ (and not overridden)

Solution
========

This may not be the best approach, but certainly will stimulate better solutions.

Enum manipulation
-----------------

This is more like a tip than a "solution":

File _v2/myenum.py_
```python
from enum import Enum
# Explicitly import from v1 to update its attributes
from example.v1.myenum import MyEnum as MyEnumV1

def update_version(old_enum):
    """Example on how to update an Enum."""
    items = {item.name: item.value for item in old_enum}
    # Updating ENUM_01's value
    items['ENUM_01'] = 10
    # Adding ENUM_02
    items['ENUM_02'] = 20
    return Enum('MyEnum', items)

MyEnum = update_version(MyEnumV1)
```

Class attributes (Problem 2)
----------------------------

This approach is simple and requires only a small change in the _MetaStruct_ class:

File _v2/myclass.py_
```python
from collections import OrderedDict
from pyof.foundation.basic_types import UBInt8
# Explicitly import from v1 to update its attributes
from example.v1.myclass import MyClass as MyClassV1

def update_version(old_cls):
    """Examples on how to manipulate an OrderedDict."""
    # Take care not to change MyClassV1.__ordered__ by making a copy
    ordered = old_cls.__ordered__.copy()

    # Removing attr_0
    ordered.pop('attr_0')

    # Renaming attr_z to attr_b maintaining the order and its value
    ## From OrderedDict to list of type [(attr name, attr value), ...]
    items = list(ordered.items())
    ## attr_z is the second attribute
    z_value = items[1][1]
    ## Changing only attribute's name
    items[1] = ('attr_b', z_value)

    return OrderedDict(items)


class MyClass(MyClassV1):
    # One cannot use a method here because this class is not defined yet.
    __ordered__ = update_version(MyClassV1)
```

Changes in the _MetaStruct_ class of _pyof/foundation/base.py_. Basically, we add one if clause.
```diff
diff --git a/pyof/foundation/base.py b/pyof/foundation/base.py
index af23dbe..601c94a 100644
--- a/pyof/foundation/base.py
+++ b/pyof/foundation/base.py
@@ -247,10 +247,11 @@ class MetaStruct(type):
     def __new__(mcs, name, bases, classdict):
         """Add ``__ordered__`` attribute with attributes in declared order."""
         # Skip methods and private attributes
-        classdict['__ordered__'] = OrderedDict([(key, type(value)) for
-                                                key, value in classdict.items()
-                                                if key[0] != '_' and not
-                                                hasattr(value, '__call__')])
+        if '__ordered__' not in classdict:
+            classdict['__ordered__'] = OrderedDict([(k, type(v)) for
+                                                    k, v in classdict.items()
+                                                    if k[0] != '_' and not
+                                                    hasattr(v, '__call__')])
         return type.__new__(mcs, name, bases, classdict)
```

Parent's Enum (Problem 1)
-------------------------

This is the hardest one. First, I thought about detecting the OF version somehow. However, I couldn't figure it out.
If we inspect the caller, we correctly find out (using the code of the first section as an example) in the _v1_ code that the _v2_ version is being used when `v2.myclass.MyClass` extends `v1.myclass.MyClass`. What if `v3.myclass.MyClass` extends `v2.myclass.MyClass`? We would guess the _v2_ version the same way... A possible solution could be searching the first versioned module in the stack. As a note, this would require us to write "dummy" files in _v(x+1)_ if it is not changed from _v(x)_. I didn't feel like trying it.

The following approach uses dynamic import and, because of the difficulties described in the paragraph above, the end-user must set the desired OF version like this:

File _v2.py_
```python
import pprint
from example.version_manager import OF_VERSION, set_of_version

set_of_version(OF_VERSION.v0x02)
from example.v2.myclass import MyClass

pprint.pprint(MyClass.__ordered__)
pprint.pprint(MyClass().__dict__)
```

Output of _v2.py_
```python
OrderedDict([('attr_a', <class 'pyof.foundation.basic_types.UBInt8'>),
             ('attr_b', <class 'pyof.foundation.basic_types.UBInt8'>),
             ('attr_c', <class 'pyof.foundation.basic_types.UBInt8'>)])
{'attr_a': <MyEnum.ENUM_01: 10>}
```
Notice that the class attributes manipulation worked and, most important, `v1.myclass.MyClass` used `v2.myenum.MyEnum`. How? This is the new `v1.myclass` code:

File _v1/myclass.py_
```python
from pyof.foundation.base import GenericStruct
from pyof.foundation.basic_types import UBInt8

from example.version_manager import pyof_import
# MyEnum from the version defined elsewhere (currently, by the end-user)
MyEnum = pyof_import('myenum', 'MyEnum')

class MyClass(GenericStruct):
    attr_0 = UBInt8(enum_ref=MyEnum)
    attr_a = UBInt8(enum_ref=MyEnum)
    attr_z = UBInt8(enum_ref=MyEnum)
    attr_c = UBInt8(enum_ref=MyEnum)

    def __init__(self, attr_a=None):
        if attr_a is None:
            self.attr_a = MyEnum.ENUM_01
```

Difference between the problematic code and the solution (_example/v1/myclass.py_)
```diff
4c4,5
< from example.v1.myenum import MyEnum
---
> from example.version_manager import pyof_import
> MyEnum = pyof_import('myenum', 'MyEnum')
```

`pyof_import` can be extended to import, for example, from _v1_ if there is no such file in _v2_.

Issue 157
---------

In [[Issue 157 | https://github.com/kytos/python-openflow/issues/157]], the OF version can be dynamically added to the _Header_ by using, for example, `get_of_version()` (not implemented yet, but straightforward).



# Attributes version Problem

## Classes definitions
First lets see the classes definitions for the example.

File _example/v1/structs.py_
```python
from pyof.foundation.base import GenericStruct
from pyof.foundation.basic_types import UBInt8, UBInt16

class StructA(GenericStruct):
    attr_Aa = UBInt8()
    attr_Ab = UBInt16()
    attr_Ac = UBInt8()

class StructB(GenericStruct):
    attr_Ba = UBInt16()
    attr_Bb = UBInt8()
    attr_Bc = UBInt16()
```

File _example/v1/messages.py_
```python
from pyof.foundation.base import GenericMessage
from pyof.foundation.basic_types import UBInt8, UBInt16
from example.v1.structs import StructA, StructB

class MessageA(GenericMessage):
    attr_MAa = UBInt8()
    attr_MAb = StructA()
    attr_MAc = StructB()
```

File _example/v2/structs.py_
```python
from pyof.foundation.basic_types import UBInt16
from example.v1.structs import StructA, StructB

# The following modifications on StructA can be done with
# the "update_attributes" proposed function, here I'm only
# indicating the changes on the StructA from v1 to v2.
class StructA(StructA):
    attr_Aa = UBInt16()  # Modify from UBInt8 to UBInt16
    attr_Ab = UBInt16()
    # attr_Ac = UBInt16()  # Attribute removed

# StructB will remain the same
```

File _example/v2/messages.py_
```python
from pyof.foundation.base import GenericMessage
from pyof.foundation.basic_types import UBInt8, UBInt16
from example.v1.messages import MessageA

# Here we will just keep the MessageA attributes as they
# were on v1, generically speaking, but the problem would
# be the same if we were trying to change one or two
# attributes and keeping the others.
# class MessageA(GenericMessage):
#     attr_MAa = UBInt8()
#     attr_MAb = StructA()
#     attr_MAc = StructB()
```

## The problem

File _v1.py_
```python
import pprint
from example.v1.messages import MessageA
from example.v1.structs import StructA, StructB

for cls in (MessageA, StructA, StructB):
    print('{} ordered:'.format(cls.__name__))
    pprint.pprint(cls.__ordered__)
    for attribute in cls.__ordered__:
        if '__ordered__' in attribute:
            print('{} ordered:'.format(attribute.__name__))
            pprint.pprint(attribute.__ordered__)

```

File _v2.py_
```python
import pprint
from example.v2.messages import MessageA
from example.v2.structs import StructA, StructB

for cls in (MessageA, StructA, StructB):
    print('{} ordered:'.format(cls.__name__))
    pprint.pprint(cls.__ordered__)
    for attribute in cls.__ordered__:
        if '__ordered__' in attribute:
            print('{} ordered:'.format(attribute.__name__))
            pprint.pprint(attribute.__ordered__)
```

Output of _v1.py_ (run in the same folder)
```
MessageA ordered:
{'attr_MAa': <UBInt8>, 'attr_MAb': <StructA>, 'attr_MAc': <StructB>}
StructA ordered:
{'attr_Aa': <UBInt8>, 'attr_Ab': <UBInt16>, 'attr_Ac': <UBInt8>}
StructB ordered:
{'attr_Ba': <UBInt16>, 'attr_Bb': <UBInt8>, 'attr_Bc': <UBInt16>}
```

Output of _v2.py_ (run in the same folder)
```
MessageA ordered:
{'attr_MAa': <UBInt8>, 'attr_MAb': <StructA>, 'attr_MAc': <StructB>}
StructA ordered:
{'attr_Aa': <UBInt8>, 'attr_Ab': <UBInt16>, 'attr_Ac': <UBInt8>}
StructB ordered:
{'attr_Ba': <UBInt16>, 'attr_Bb': <UBInt8>, 'attr_Bc': <UBInt16>}
```

**Expected** Output of _v2.py_ (run in the same folder)
```
MessageA ordered:
{'attr_MAa': <UBInt8>, 'attr_MAb': <StructA>, 'attr_MAc': <StructB>}
StructA ordered:
{'attr_Aa': <UBInt16>, 'attr_Ab': <UBInt16>}
StructB ordered:
{'attr_Ba': <UBInt16>, 'attr_Bb': <UBInt8>, 'attr_Bc': <UBInt16>}
```
