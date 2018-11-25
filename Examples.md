Whole HTPL code must be placed within `<htpl>` tag.

```xml
<http>
    <!--any-code-->
</http>
```


## Var

`<var>` tag is used to declare variable with specified `name`.

```xml
    <var name="a">5</var>
```

## Array

`<array>` allows to declare arrat with specified `name`.

```xml
    <array name="ar">
        <const value="1"/>
        <const value="2"/>
        <const value="'la'"/>
    </array>
```

## Call function

Simply call previously declared function.

```xml
   <call name="print">
        <const value="1"/>
        <val name="a"/>
    </call>
```

## Create function

Define user function. Each element within represents sequential operation.

```xml
    <func name="foo" params="param param2">
        <return>
            <val name="param"/>
            +
            <val name="param"/>
        </return>
    </func>
```

## If

If condition. Should contain `<cond>` statement.

```xml
    <if>
        <cond><val name="a"/> + <val name="b"/> < <const value="0"/></cond>
        <if-true>
            <call name="print">
                <val name="a"/>
                <val name="b"/>
            </call>
        </if-true>
        <if-else>
            <call name="print">
                <val name="a"/>
                <val name="b"/>
            </call>
        </if-else>
    </if>
```

## While

While loop. Should contain `<cond>` statement.

```xml
    <while>
        <cond>true</cond>
        <while-body>
            <call name="print">
                <val name="a"/>
                <val name="b"/>
            </call>
            <break/>
        </while-body>
    </while>
```

## For

For each loop. Should contain `<for-range>` and `<for-body>` statements.

```xml
    <for>
        <for-range>
            <var name="a"></var>
            <in>
                <val-array>
                    <const value="0"/>
                    <const value="1"/>
                    <const value="2"/>
                    <const value="3"/>
                </val-array>
            </in>
        </for-range>
        <for-body>
            <call name="print">
                <val name="a"/>
                <val name="b"/>
            </call>
        </for-body>
    </for>
```

```xml
    <for>
        <for-range>
            <var name="a"></var>
            <in>
                <call name="range">
                    <val name="a"/>
                </call>
            </in>
        </for-range>
        <for-body>
            <call name="print">
                <val name="a"/>
                <val name="b"/>
            </call>
        </for-body>
    </for>
```