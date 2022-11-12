``` javascript
qpunit(4928)
```

## Definition and Usage

The qpunit() method returns a rounded metric-unit version, with or without decimal.

## Syntax

``` javascript
qpfilters.qpunit(num, digits)
```

## Parameter Values

| Parameter | Type | Description |
| :--- | :--- | :--- |
| _num_ | number | _Required_. A number. |
| _digits_ | number| _Optional_. The number of decimal. <br /> Default: 2. |

## Returns

``` javascript
qpunit(4928)
```

`4.93k`

``` javascript
qpunit(4928, 0)
```

`5k`