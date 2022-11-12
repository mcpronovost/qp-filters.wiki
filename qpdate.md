``` javascript
qpdate("2022-10-31T13:50:14.836475-04:00")
```

## Definition and Usage

The qpdate() method returns a localized human-friendly date with, without or only time.

It was originally created to take a Django aware datetime.

## Syntax

``` javascript
qpfilters.qpdate(value, lang, tz, show)
```

## Parameter Values

| Parameter | Type | Description |
| :--- | :--- | :--- |
| _value_ | string \| null | _Optional_. A datetime. <br /> Default: the current datetime. |
| _lang_ | string | _Optional_. A BCP 47 language tag. <br /> Default: "fr". |
| _tz_ | string | _Optional_. A IANA timezone name. <br /> Default: "America/Toronto". |
| _show_ | string | _Optional_. A string between "full", "date" or "time". <br /> Default: "full". |

## Returns

``` javascript
qpdate("2022-10-31T13:50:14.836475-04:00")
```

`31 octobre 2022 à 13:50`

``` javascript
qpdate("2022-10-31T13:50:14.836475-04:00", "pl", "Europe/Warsaw")
```

`31 października 2022 à 18:50`

``` javascript
qpdate("2022-10-31T13:50:14.836475-04:00", "pl", "Europe/Warsaw", "date")
```

`31 października 2022`

``` javascript
qpdate("2022-10-31T13:50:14.836475-04:00", "pl", "Europe/Warsaw", "time")
```

`18:50`