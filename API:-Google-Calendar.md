# Prerequisites
In order to use the API in your use cases, you need to provide them with the `db` and `oAuth2Client` instances set up in the `index.js`.

**Example:**
```javascript
module.exports = function(db, oAuth2Client) {
  const cal = require("../services/gcalendar")(db, oAuth2Client);
...
}
```
# Functions
## authenticateUser
You need to **run this function once**. Then you can use any other function provided by the Google Calendar API. It will send an authentication link to the user they have to open in order to proceed.

### Parameters
none

## getNextEvents

### Parameters
`calendarId?`: `string`. If none is provided, the "primary" calendar of the user is used.

### Return
array containing the next 15 calendar entries from the calendar provided.

**Example:**

```javascript
[
  {
    title: 'Test',
    start: { date: '2020-03-17' },
    end: { date: '2020-03-18' }
  },
  {
    title: 'Test 2',
    start: { dateTime: '2020-03-17T17:30:00+01:00' },
    end: { dateTime: '2020-03-17T18:30:00+01:00' }
  },
...
]
```
The `start` and `end` properties either contain an `date` or `dateTime` property, depending on whether the event is full-day or has a specific start and end time.

## getTimeUntilNextEvent
### Parameters
`calendarId?`: `string`. If none is provided, it will default to `"primary"`.

### Return
`timeUntil`: `number`. Time remaining until the next event in the requested calendar starts, in minutes.

## getStartOfFirstEvent
### Parameters
`timeMin`: `string`. ISO date string.
`timeMax`: `string`. ISO date string.
`lectureCalendarId`: `string`. ID of the lecture calendar. Might be refactored.

### Return
`startOfFirst`: `Date || null`. Start of the first event in the specified time frame. If there is no event in the time frame, return `null`.

## getBusySlotsByCalendarId
### Parameters
`timeMin`: `string`. ISO date string.
`timeMax`: `string`. ISO date string.
`calendarId`: `string`. ID of a calendar.

### Return
array containing busy time slots.

**Example:**
```javascript
[
  { start: '2020-03-10T08:00:00Z', end: '2020-03-10T13:00:00Z' },
  { start: '2020-03-10T14:00:00Z', end: '2020-03-10T16:30:00Z' },
  ...
]

```
