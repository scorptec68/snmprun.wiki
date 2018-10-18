## Variables

A variable is declared in a variable section at the start of the program.
```
var
  // variable declarations go here
endvar
```
The syntax follows this pattern
```
identifier: type oid [aliases]
```
An identifier is your usual Alphanumeric but it also includes a hyphen. We can use a hyphen as operators must have spaces around them in this language and so there can be no confusion about it being a minus sign.
Aliases are of the form value = 'key' (with single quotes and can hence have spaces in them). The alias identifier is always referenced with single quotes.
Types are specified below.
Oid is an SNMP object id. These are absolute OIDs if they start with a dot (period) and are relative OIDs if they start with a number (the default prefix is .1.3.6.1).
For example:
```
var
x-value: integer .1.2.3 [1 = 'first', 2 = 'second']
endvar
run
x-value = 'second'
endrun
```

## Types

There are not a lot of types in SNMPRun and they are all predefined. The core types are the SNMP v1 types of:
* integer
* string
* counter
* guage
* ipaddress
* timeticks
* object id (OID)

There are also some convenience types added:
* bitset
* boolean

### Integer
As its name suggests this is your typical signed integer. It is implemented as an "int" in golang.
Integers in SNMP are often used like enumerated types and in the MIB specification can have associated meanings with each of the values. For example, a printer status of 3 could mean "idle" and a value of 4 could mean "printing". To aid in this type of things, we provide the concept of aliases where an identifier can be assigned to the value in square brackets (mentioned above).

### String
A string is an Octet string or a string of bytes. The bytes can be ascii or binary.

### Counter
A counter is an unsigned 32 bit integer which is meant to be non-decreasing.
It is used, as its name suggests for counting things like pages or cycles or packets etc... 

### Guage
A guage is also an unsigned 32 bit integer.

### Ipaddress
An ipaddress is a ipv4 network address.

### Timeticks
Timeticks are the number of centisecs.

### Oid
An oid is an SNMP Object Id for indentifying a variable for getting or setting in SNMP.

### Bitset
A bitset is actually a binary SNMP octet string but each bit encodes a state. To make the setting and accessing of this variable simple we provide an alias set in square brackets like we have for integers. For example, below is the error state for a printer with the meaning for each bit starting at bit 0.
```
  error-state: 2.1.25.3.5.1.2.1 bitset [0 = 'low paper', 1 = 'no paper', 2 = 'low toner',
                                   3 = 'no toner', 4 = 'door open', 5 = 'jammed',
                                   6 = 'offline', 7 = 'service requested', 
                                   8 = 'input tray missing', 9 = 'output tray missing',
                                   10 = 'marker supply missing', 11 = 'output near full',
                                   12 = 'output full',   13 = 'input tray empty',
                                   14 = 'overdue prevent maintenance']
```
### Boolean
A boolean variable has no OID. It is not an exported SNMP variable but rather a variable used for conditional logic in if-statements and loop-statements in the program.


## Variables program

```
var
    str: .1.1.1 string
    i1: .1.1.2 integer
    i2: .1.2.2 integer
    cnt: .1.1.3 counter
    bool: .1.1.4 boolean
    oid1: .1.1.5 oid
    ticks: .1.1.6 timeticks
    g: .1.1.7 guage
    ip: .1.1.8 ipaddress
    bits: .1.1.9 bitset [ 1 = 'good', 2 = 'bad', 3 = 'ugly']
endvar
run
    str = "hi " + "there"
    print "str = " + str

    i1 = 1 
    i2 = 2
    i2 = 3 * i2 - i1
    print "int = " + strInt(i2)

    cnt = 4
    print "cnt = " + strCnt(cnt)

    bool = true
    print "bool = " + strBool(bool)

    oid1 = .1.1
    oid1 = oid1 + .1
    print "oid = " + strOid(oid1)

    ticks = 1000
    print "ticks = " + strTimeticks(ticks)

    g = 42
    print "guage = " + strGuage(g)

    ip = 127.0.0.1
    print "ip = " + strIpaddress(ip)

    bits = [ 'good', 'ugly']
    bits = bits - [ 'ugly']
    bits = bits + [ 'bad']
    print "bits = " + strBitset(bits)

    if bits contains 'good'
      print "All good"
    endif

    if bits contains 'bad'
      print "Houston we have a problem"
    endif

endrun
```

Running SNMP simulator:

```
$ sudo ./snmprun examples/variables.sim 
str = hi there
int = 5
cnt = 4
bool = true
oid = .1.1.2
ticks = 1000
guage = 42
ip = 127.0.0.1
bits = {1, 3}
All good
```