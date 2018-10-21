# Grammar using BNF notation
Incomplete...
```
    <program> ::= <var-declaration> <run-declaration>

        <var-declaration> ::= var <var-list> endvar
        <var-list> :: <var-defn> | <var-list>

        <run-declaration> ::= run <statement-list> endrun
        <statement-list> ::= <statement> | <statement-list>

        <var-defn> ::= <identifier> <oid> <type> | <identifier> <oid> <type> <aliasset>
        <type> ::= integer | string | oid | bitset | counter | guage | timeticks | ipaddress

        <aliasset> ::= [ <number-token> = <alias>, <number-token> = <alias>, .... ]
        <atomicvalue> ::= <bitpos-token> <number-token> | <string>
        <value> ::= <atomicvalue> | <set>

        <oid> ::= <oidtree | .<oidtree>
        <oidtree> ::= <number-token> | <number-token>.<oidtree>

        <string> ::= "chars-token"
        <alias> ::= 'chars-token'
        <set> ::= [ <itemlist> ]
        <itemlist> ::= <item> | <item>, <itemlist>
        <item> ::= <value> | <alias>
        <bitpos_token> := <number-token>

        <statement> := <assignment> | <loop> | <conditional> | <delay> | <print> | <comment>

        <assignment> ::= <identifier> = <expression>
        <loop> ::= loop [for <integer>] <statement-list> endloop

        <conditional> ::= if <condition> then <statement-list> endif
        <expression> ::= <int-expression> | <bool-expression> | <oid-expression> |  <str-expression> | <addr-expression> | <bitset-expression>

    <int-expression> ::= <int-term> + <int-expression> | <int-term> - <int-expression> | <int-term>
        <int-term> ::= <int-factor> * <int-term> | <int-factor> / <int-term>
        <int-factor> ::== <identifier> | <int-literal> | <alias> | - <int-factor> | ( <int-expression> )

    <str-expression> ::= <str-term> + <str-expression> | <str-term>
        <str-term> ::= <identifier> | <str-literal> | ( <str-expression>) |
                                        strInt(<int-expression>) | strBool(<bool-expression>) |
                                        strCounter(<int-expression>) | strOid(<oid-expression>) |
                                        strAddr(<addr-expression>) | strBitset(<bitset-expression>)

    <bool-expression> ::= <bool-term> \| <bool-expression> | <bool-term>
        <bool-term> ::= <bool-factor> & <bool-term> | <bool-factor>
        <bool-factor> ::= <identifier> | <bool-literal> | ( <bool-expression> )
        <bool-literal> ::= true | false

    <oid-expression> ::= <oid-term> + <oid-expression> | <oid-term>
        <oid-term> ::= <identifier> | <oid-literal> | ( <oid-expression> )

    <addr-expression> ::= <identifier> | <addr-literal>

    <bitset-expression> ::= <bitset-term> + <bitset-expression | <bitset-term> - <bitset-expression> | <bitset-term>
        <bitset-term> ::= <identifier> | <bitset-literal> | ( <bitset-expression> )

        <unit> ::= secs | msecs | hours | days | weeks
        <comment> ::= // <chars-to-newline-token>
```

