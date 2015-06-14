```
{
    "Fullday": 18.0,
    "PerHour": {
        "Timing": 1,
        "Price": 1.8 
    },
    "Tiered": [{
         "From": 0,
         "To": 0.5,
         "Price": 1,0
    }, {
         "From": 0.5,
         "To": 1,
         "Price": 1.2
    }],
    "SpecialHours": {
        "From": 2000,
        "To": 0700,
        "Price": 3.0,
        "PerHour": false
    }
}
```

* Tiered kann Sachen wie 0-30 Minuten: 1€, 31-60 Minuten: 2€, dann 5€
* SpecialHours kann Nachttarife usw abfangen
* PerHour kann "pro angefangene Stunde" oder durch das Timing auch "pro angefangene 20 Minuten"
* FullDay ist der Tagestarif