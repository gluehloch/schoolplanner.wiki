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
    'course': 'ID-4711',
    'courseName': 'Mathematik',
    'class': 'ID-0815',
    'className': '5c',
    'queryDate': '2018-08-17 16:00:00',
    'status': 'GREEN',
    'startDate': '2018-08-17 08:00:00',
    'endDate': '2018-08-17 09:30:00'
}
```
