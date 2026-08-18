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
| `GET /v1/lines/{id}/situations` | `validFrom` (datetime), `validTo` (datetime) | Get situations for a line |
| `GET /v1/situations` | `validFrom` (datetime), `validTo` (datetime), `size` (1-100), `page` (1>) | Get situations |

```json
{
  "data": [
    {
      "infoLinks": [
        {
          "uri": "https://moviatrafik.dk/",
          "label": "Movia"
        }
      ],
      "situationNumber": "DK:MOV:SituationNumber:2116-stopPoint",
      "startTime": "2025-05-02T14:09:00+02:00",
      "endTime": "2026-05-02T14:09:00+02:00",
      "creationDateTime": "2025-05-02T14:11:13+02:00",
      "severity": "normal",
      "priority": 5,
      "alertCause": "unknown",
      "source": "directReport",
      "reportType": "general",
      "scopeType": "stopPoint",
      "planned": false
    },
    {
      "situationNumber": "DK:MOV:SituationNumber:2597-stopPoint",
      "startTime": "2026-05-01T00:00:00+02:00",
      "endTime": "2026-05-22T03:59:00+02:00",
      "creationDateTime": "2026-04-24T09:55:55+02:00",
      "severity": "noImpact",
      "priority": 5,
      "alertCause": "unknown",
      "progress": "closed",
      "source": "directReport",
      "reportType": "incident",
      "scopeType": "stopPoint",
      "planned": false,
      "controlActionRef": "DK:MOV:ControlActionRef:1863"
    },
    {
      "situationNumber": "DK:MOV:SituationNumber:2598-stopPoint",
      "startTime": "2026-05-01T00:00:00+02:00",
      "endTime": "2026-05-20T00:59:00+02:00",
      "creationDateTime": "2026-04-24T14:56:29+02:00",
      "severity": "noImpact",
      "priority": 5,
      "alertCause": "unknown",
      "source": "directReport",
      "reportType": "incident",
      "scopeType": "stopPoint",
      "planned": false
    }
  ],
  "metadata": {
    "page": 1,
    "size": 20,
    "totalCount": 3,
    "totalPages": 1
  }
}
```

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