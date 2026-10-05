This document describes the changes needed to migrate from the existing DOT Web API to the new Movia Central System (MCS) Realtime and Plan API. MCS is used across Movia services and has better sorting of stop point among other improvements compared to the DOT Web API.

## Contents

- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [Situations (Deviations)](#situations-(deviations))
  - [Lines](#lines)
  - [Line Directions](#line-directions)
  - [Stop Points](#stop-points)
  - [Departure Board](#departure-board)

## Authentication

It is now required to use a API key to use MCS. Realtime and Plan API are two different API's, so you'll need two API keys. The API key needs to be requested from Movia and is set in the header `X-Api-Key`.
## Endpoints

### Situations (Deviations)

#### Current (DOT Web API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /DeviationMessage` | `dateTime` (dateTime) | Get deviation messages |
| `GET /DeviationMessage/{lineRef}` | `dateTime` (dateTime) | Get deviation messages for a lineRef |

```json
[
  {
    "id": 6010000599732362,
    "caseRef": 53338388,
    "publishFrom": "2026-01-09T07:08:05",
    "publishUpTo": "2026-03-02T16:00:00",
    "importance": 5,
    "influence": 3,
    "reason": "STOPPOINTCLOSED",
    "line": "5C",
    "validFrom": "2025-04-15T06:00:00",
    "validUpTo": "2026-03-02T16:00:00",
    "message": {
      "da": {
        "languageCode": "da",
        "header": "Linje 5C, 250S og 68 alle i retning mod Amager kører en anden rute ad Hambrosgade. ",
        "summary": "Ved Otto Mønsteds Plads kører linje 5C og 68 en anden rute. \n\nÆndringen gælder fra 15. apr. kl 6:00  til 02. mar. kl 16:00 og skyldes vejarbejde.",
        "details": "Linje 5C, 250S og 68 alle i retning mod Amager kører en anden rute ved Hambrosgade.\n\nDet betyder, at bussen ikke betjener stoppestedet Otto Mønsteds Plads.\n\nLinje 5C, 250S og 68 kører i stedet ad Mitchellsgade - Niels Brock Gade.\n\nDu kan benytte stoppestedet Polititorvet, hvis du skal videre med linje 5C eller 68. Linje 250S betjener ikke Polititorvet og standser ikke mellem Hovedbanegården og Ørestads Boulevard.\n\nÆndringen skyldes vejarbejde og gælder fra 15. apr. kl 6:00 til 02. mar. kl 16:00.",
        "shortText": "Linje 5C, 33, 250S og 68 betjener ikke dette stop fra 15. apr. kl 6:00 til 02. mar. kl 16:00. Læs mere på dinoffentligetransport.dk"
      }
    }
  }
]
```

#### New (Realtime API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /v1/situations` | `validFrom` (datetime), `validTo` (datetime), `size` (1-100), `page` (1>) | Get situations |
| `GET /v1/lines/{id}/situations` | `validFrom` (datetime), `validTo` (datetime) | Get situations for a line |

```json
{
  "data": [
    {
      "summary": [
        {
          "lang": "da",
          "text": "Stop Slagelse, Elmesvinget er lukket."
        },
        {
          "lang": "en",
          "text": "Stop Slagelse, Elmesvinget is closed."
        }
      ],
      "description": [
        {
          "lang": "da",
          "text": "Dette skyldes vejarbejde og er gældende fra 2026-08-28 11:02 til 2026-12-15 17:59."
        },
        {
          "lang": "en",
          "text": "This is due to roadwork and will be effective from 2026-08-28 11:02 to 2026-12-15 17:59."
        }
      ],
      "advice": [
        {
          "lang": "da",
          "text": "Stop Slagelse, Elmesvinget er lukket."
        },
        {
          "lang": "en",
          "text": "Stop Slagelse, Elmesvinget is closed."
        }
      ],
      "infoLinks": [],
      "affectedStopPoints": [
        55648
      ],
      "affectedLines": [
        901
      ],
      "id": 1044,
      "externalId": "DK:MOV:SituationNumber:1044-stopPoint",
      "receivedDate": "2026-10-05T11:20:33.3362248+00:00",
      "startTime": "2026-08-28T11:02:00+02:00",
      "endTime": "2026-12-15T17:59:00+01:00",
      "creationDateTime": "2026-08-31T15:14:56+02:00",
      "severity": "severe",
      "priority": 1,
      "reportType": "general",
      "scopeType": "stopPoint",
      "controlActionRef": "DK:MOV:ControlActionRef:26"
    }
  ]
}
```

### Deviations (Current) - Message priority

Importance governs how important a message is, while Influence governs the estimated amount of passenger it will affect.
Both range from 1-9, 1 being Low and 9 being High.
These can both be grouped into more discreet segments.

Importance Segments:

    (1)-**2** Low Importance
    (3)-**5** Middle Importance
    (6)-**8** High Importance
    **9** Emergency Situation

Influence Segments:

    (1)-**3** Low Influence
    (4)-**5** Middle Influence
    (6)-**7**-(9) High Influence

*Importance and Influences segments, are usually denoted a specific number in ***bold***, but expect the possibility of the full range to be utilized.*

### Situations (New) - Message priority

Property maps from old implementation to new

    Importance => Priority
    Influence => Severity

Priority governs how important a message is, while Severity governs the severity of the situations (and potentially can be interpreted as the previous Influence, ergo the estimated amount of passenger it will affect).  

Priority ranges from 1-10, 1 being High 1 and 10 being Low.

Priority can be grouped into more discreet segments.

Priority Segments:

- **1**-(4) High Priority = (6)-**8**-(9) High Importance
- **5**-(9) Normal Priority = (3)-**5**  Middle Importance
- **10** Low Priority = (1)-**2** Low Importance

> In practice Priority will only be these 3 bolded values (1,5,10)  
> The `Emergency Situation` case does not seem to exists anymore (It might in the future be derived from High Priority and Very Severe or perhaps splitting up the Priority into more segments)

Severity is an enum

    public enum SituationSeverity
    {
        Unknown,
        VerySlight,
        Slight,
        Normal,
        Severe,
        VerySevere,
        NoImpact,
        Undefined,
    }

Severity map:

- NoImpact,VerySlight,Slight => (1)-**3** Low Influence
- Normal => (4)-**5** Middle Influence
- Severe,VerySevere => (6)-**7**-(9) High Influence

### Lines

#### Current (DOT Web API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /Line` | `operatingDayDate` (dateTime) | Get lines |

```json
[
  {
    "ref": "310",
    "designation": "310R",
    "name": "Frederikssund St. - Farum St."
  }
]
```

#### New (Plan API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /v1/lines` | `size` (1-100), `page` (1>), `validFrom` (datetime), `validTo` (datetime), `transportMode` (bus, rail, water) | Get lines |

```json
{
  "data": [
    {
      "id": 310,
      "version": "251218151207_1"
      "name": "Frederikssund St. - Farum St.",
      "designation": "310R",
      "productCategory": "RNET", // nullable
      "hexColor": "0065AA", // nullable
      "hexTextColor": "FFFFFF", // nullable
      "transportMode": "bus", // null | "bus" | "rail" | "water"
      "validFrom": "2026-02-17T16:30:00+01:00",
      "validTo": "2026-02-17T16:30:00+01:00"
    }
  ],
  "metadata": {
    "page": 1,
    "size": 1,
    "totalCount": 480,
    "totalPages": 480
  }
}
```

### Line Directions

#### Current (DOT Web API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /TimeTable/{lineRef}` | - | Get line direction for a line |
| `GET /TimeTable/{lineRef}/{date}` | - | Get line direction for a line for a date |

```json
[
  {
    "ref": "1",
    "name": "Frederikssund St. - Farum St."
  }
]
```

#### New (Plan API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /v1/lines/{lineId}/directions` | `lineVersion`, `validFrom` (datetime), `validTo` (datetime) | Get line direction for a line |

```json
[
  {
    "direction": "inbound", // inbound | outbound | clockwise | anticlockwise
    "name": "Frederikssund St. - Farum St.", // nullable
    "defaultDestination": "Farum St." // nullable
  }
]
```

### Stop Points

#### Current (DOT Web API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}` | - | List possible Stop Points for the given Line and Direction (given by their Internal Line References) for today |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{opDayFrom}` | - | List possible Stop Points for the given Line and Direction (given by their Internal Line References) for specific day |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{opDayFrom}/{opDayTo}` | - | List possible Stop Points for the given Line and Direction (given by their Internal Line References) for specific span of days |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{fromStopPointId}` | - | List possible Stop Points for the given Line and Direction, From Stop Point (given by their Internal Line References and Ids) for today |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{fromStopPointId}/{opDayFrom}` | - | List possible Stop Points for the given Line and Direction, From Stop Point (given by their Internal Line References and Ids) for specific day |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{fromStopPointId}/{opDayFrom}/{opDayTo}` | - | List possible Stop Points for the given Line and Direction, From Stop Point (given by their Internal Line References and Ids) for specific span of days |

```json
[
  {
    "id": 9327,
    "name": "Frederikssund St."
  }
]
```

#### New (Plan API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /v1/lines/{id}/directions/{direction}/stop-points` | `lineVersion`, `validFrom` (datetime), `validTo` (datetime), `fromStopPointId`, `toStopPointId` | Get stop points for a line direction |

> The DOT website should use `displayName` as the stop name.

```json
[
  {
    "aliases": [],
    "id": 8522,
    "version": "2-4-20160607130056",
    "tariffZoneId": 7,
    "tariffZoneVersion": "5-20181128110406",
    "municipalityId": 250,
    "type": "onstreetBus",
    "transportMode": "bus",
    "name": "Trekløverskolen, Falkenborg",
    "displayName": "Trekløverskolen, Falkenborg (Frederiksborggade)",
    "roadName": "Frederiksborggade",
    "isViaPoint": false,
    "isHailAndRide": false,
    "isHub": false,
    "coordinate": {
      "longitude": 12.06580406,
      "latitude": 55.83969666
    },
    "validFrom": "2026-04-09T00:00:00+02:00",
    "validTo": "2026-12-14T23:59:59+01:00"
  }
]
```

### Departure Board

#### Current (DOT Web API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{fromStopPointId}/{toStopPointId}/{date}` | - | Gets the Time Table for the Line/Direction/FromStopPoint/ToStopPoint combination for the given Calendar Date |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{fromStopPointId}/{toStopPointId}/{dateNewFormat}` | - | Gets the Time Table for the Line/Direction/FromStopPoint/ToStopPoint combination for the given Calendar Date |
| `GET /TimeTable/{lineRef}/{lineDirectionRef}/{fromStopPointId}/{toStopPointId}/{opDayFrom}/{opDayTo}` | `returnNewFormat` (true/false) | Gets the Time Table for the Line/Direction/FromStopPoint/ToStopPoint combination for the given Calendar Date |

```json
{
  "lineRef": "310",
  "lineDirectionRef": "1",
  "fromStopPointId": 9327,
  "toStopPointId": 9350,
  "date": "2026-02-03",
  "dayType": 1,
  "timeGroups": [
    {
      "label": "05",
      "dayType": 1,
      "departures": [
        "44"
      ]
    },
    {
      "label": "06-17",
      "dayType": 1,
      "departures": [
        "14",
        "44"
      ]
    },
    {
      "label": "18-23",
      "dayType": 1,
      "departures": [
        "14"
      ]
    }
  ]
}
```

#### New (Plan API)

| Endpoint | Optional Parameters | Description |
| - | - | - |
| `GET /v1/lines/{id}/directions/{direction}/stop-points/{stopPointId}/calls` | `operatingFrom` (datetime), `operatingTo` (datetime), `continuesToStopPointId` | Get calls for a stop point |

> See [this code snippet](https://github.com/movia/tms-public/wiki/Code-snippet:-Create-time-groups-in-Movia-Central-Plan-System) for how to create time groups with the new API.

```json
[
  {
    "lineId": 310,
    "lineVersion": "260508155010_1_16681989",
    "direction": "inbound",
    "serviceJourneyId": "DK:MOV:ServiceJourney:0310-146703-13050621",
    "journeyPatternId": "DK:MOV:JourneyPattern:0310-27",
    "arrivesAt": "06:06:00", // if null, departsAt is set
    "departsAt": "06:06:00", // if null, arrivesAt is set
    "operatingFrom": "2026-08-18",
    "operatingTo": "2026-12-11",
    "dayTypeId": "DK:MOV:DayType:146703-SJ-0111110-260512261212",
    "daysOfWeek": [
      "monday",
      "tuesday",
      "wednesday",
      "thursday",
      "friday"
    ]
  }
]
```