# Control flow

1. The program is parsed and may report on syntax errors and abort.
2. The variables of the program are initialised
    1. If the variable is declared using a colon symbol: ```x: integer``` then zero the variable
    2. If the variable is declared using a greater-than symbol: ```x> integer``` then:
        1. Look for any snmprun _-V var=value_ flags. Initialise the matching var variables.
        2. If there is not a matching flag, then prompt the user on stdin for input for the variable.
3. Start up the SNMP server to export the variables with OIDs for read access or for read/write access if defined with the "rw" option: ```x: 1.1.1 rw integer```
4. Run through each program command in order.
5. Stop SNMP server when finished last command of the program