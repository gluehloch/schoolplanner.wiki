# API Beschreibung / Ideensammlung
*  `/school/{id}/class{id}/course/today`
   Liefert eine tagesaktuelle Übersicht der Lehrstunden
* `/school/{id}/class{id}/course/week`
  Liefert eine Wochenübersicht über alle Lehrstunden
* `/school/{id}/class{id}/course/{id}`
  Kursübersicht. Ohne Datumsbezug.

Ein mögliches Response Objekt könnte folgendermaßen aussehen:
```Javascript
{
    'class': 'ID-0815',
    'className': '5c',
    'queryDate': '2018-08-17 07:15:00'
    'courses': [
        {
            'course': 'ID-4711',
            'courseName': 'Mathematik',
            'status': 'GREEN',
            'startDate': '2018-08-17 08:00:00',
            'endDate': '2018-08-17 09:30:00'
        },
        {
            'course': 'ID-4712',
            'courseName': 'Deutsch',
            'status': 'GREEN',
            'startDate': '2018-08-17 10:00:00',
            'endDate': '2018-08-17 11:30:00'
        }
    ]
}
```

# Frontend
Bootstrap, Angular 6 und die [angular-calendar component](https://mattlewis92.github.io/angular-calendar/#/kitchen-sink).

# Fremdsysteme
[REST Feiertage](https://feiertage-api.de/api/?jahr=2019)
