 # Straw-man sketch of a spec for XMLUI observability

In theory our declarative nature enables strong observability: https://gist.github.com/judell/d926b4cdac2810967de3477cf6f3564a. Which in turn should make the following AI-assisted flow possible:

- agent updates my .xmlui file

- agent observes the outcome

- agent adjusts and iterates

Of course what is useful to agents is also useful to humans. With logging turned on I can watch the event flow and make my own course corrections.

We have done an initial test in https://github.com/xmlui-org/xmlui/compare/main...judell/reactivity-debugger. I was calling it a reactivity debugger because that's what prompted the exercise but it's really about observability. In that prototype we log to sqlite which is fun for querying, but more fundamentally this would be a structured, JSONL-event-based log. Regulating the flow of events was hard, I started on a component for that, didn't get very far, but it's clearly doable.

This is a sketch of some of the structured, timestamped events we would need. What else? I wouldn't overthink it, we'll discover as we go, the key is to turn on this kind of logging, enable the MCP server to watch and search those logs, try stuff, iterate.

## API calls

Event Types:

- api_call_start

- api_call_success

- api_call_error

```
{
  "timestamp": "...",
  "eventType": "api_call_start",
  "component": "datasource ID",
  "message": "GET /api/products",
  "data": {
    "method": "GET",
    "url": "/api/products",
    "requestId": "unique-request-id"
  }
}

{
  "timestamp": "...",
  "eventType": "api_call_success",
  "component": "datasource ID",
  "message": "200 OK, fetched 32 items",
  "data": {
    "requestId": "unique-request-id",
    "durationMs": 235.2,
    "responseSize": 11323
  }
}

{
  "timestamp": "...",
  "eventType": "api_call_error",
  "component": "datasource ID",
  "message": "500 Internal Server Error",
  "data": {
    "requestId": "unique-request-id",
    "durationMs": 312.4,
    "error": "Server failed to fetch data"
  }
}
```

## Data Source Status Changes

```
{
  "timestamp": "...",
  "eventType": "datasource_status_change",
  "component": "datasource ID",
  "message": "loading → success",
  "data": {
    "prevStatus": "loading",
    "status": "success"
  }
}
```

## Variable State Changes

```
{
  "timestamp": "...",
  "eventType": "variable_change",
  "component": "component ID or state container ID",
  "message": "Variable 'selectedClient' changed",
  "data": {
    "variable": "selectedClient",
    "previousValue": "Client A",
    "currentValue": "Client B",
    "dependencies": ["$item.selected"]
  }
}
```

## Component Lifecycle Events

```
{
  "timestamp": "...",
  "eventType": "component_render",
  "component": "Component ID",
  "message": "Rendered component 'InvoiceForm'",
  "data": {
    "renderCount": 3,
    "propsSnapshot": { ... }
  }
}
```

## Action Events

```
{
  "timestamp": "...",
  "eventType": "action_event",
  "component": "InvoiceSubmitButton",
  "message": "Invoice form submitted",
  "data": {
    "action": "submit",
    "params": {
      "invoiceId": "INV-10293"
    },
    "navigationTarget": "/invoices"
  }
}
```

## Implementation Guidelines

Use a global configuration flag (window.logAutomationEvents = true) to enable/disable instrumentation.

Route all event logs through a single event emitter function for consistency.

Events should be emitted in production JSON  (JSONL?) format (no human-oriented logs), easily parseable by scripts.

