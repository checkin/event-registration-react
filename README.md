# @checkin.no/event-registration-react

A React component that shows the registration form for a [Checkin](https://www.checkin.no/) event.
It wraps [`@checkin.no/event-registration`](https://github.com/checkin/event-registration), which loads Checkin's registration form embed script.

## Install

```bash
npm install @checkin.no/event-registration-react
```

The package depends on React 17 (`react` and `react-dom` `^17.0.0`).

## Usage

Render the component with the id of your event. The form mounts in a `<div id="checkin_registration">` that the component renders.

```tsx
import React from "react";
import ReactDOM from "react-dom";
import EventRegistrationForm from "@checkin.no/event-registration-react";

function App() {
  return <EventRegistrationForm eventId={12345} />;
}

ReactDOM.render(<App />, document.getElementById("app"));
```

### Switching event

Pass a new `eventId` and the form reloads for that event.

```tsx
import React, { useState } from "react";
import EventRegistrationForm from "@checkin.no/event-registration-react";

function EventPicker() {
  const [eventId, setEventId] = useState(12345);

  return (
    <>
      <button onClick={() => setEventId(12345)}>Course A</button>
      <button onClick={() => setEventId(67890)}>Course B</button>
      <EventRegistrationForm eventId={eventId} />
    </>
  );
}
```

### Pre-filling the ticket buyer

Set `document.checkinRegistrationData` before the component renders for the first time. The form reads it once, when it is created.

```tsx
import React from "react";
import ReactDOM from "react-dom";
import EventRegistrationForm from "@checkin.no/event-registration-react";

document.checkinRegistrationData = {
  ticketBuyer: {
    name: "Kari Nordmann",
    phone: "+47 123 45 678",
    countryCode: "NO",
    email: "kari@example.com",
  },
  crmPropertyValues: [
    {
      propertyKey: "<crm-property-key>",
      propertyValue: "<crm-property-value>",
      context: "orderContactParticipant",
    },
  ],
};

ReactDOM.render(
  <EventRegistrationForm eventId={12345} />,
  document.getElementById("app")
);
```

In TypeScript, declare the fields on `Document`:

```ts
declare global {
  interface Document {
    checkinRegistrationData?: unknown;
    event_id?: number;
  }
}
```

## Props

| Prop | Type | Description |
| --- | --- | --- |
| `eventId` | `number` | The Checkin event whose registration form is shown. |

## Limits

- Render one form per page. The form always mounts in the element with id `checkin_registration`.
- For tickets, participant data and extras, use [`@checkin.no/event-registration`](https://github.com/checkin/event-registration) directly.

## Development

```bash
npm install
npm start      # runs example/index.html with src/App.tsx
npm run build  # builds build/index.js and build/index.cjs
```
