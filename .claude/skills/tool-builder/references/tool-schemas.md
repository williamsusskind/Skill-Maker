# Tool Definition Examples by Complexity

## Simple Tool (1-2 Parameters)

A straightforward lookup tool with minimal inputs.

```json
{
  "name": "get_weather",
  "description": "Retrieves current weather conditions for a specified city including temperature, humidity, wind speed, and a conditions summary. Use this tool when the user asks about current weather, temperature, or atmospheric conditions for a specific location. Returns temperature in Fahrenheit by default; set the units parameter to 'celsius' for metric. Only supports US and Canadian cities.",
  "input_schema": {
    "type": "object",
    "properties": {
      "city": {
        "type": "string",
        "description": "City name with optional state/province, e.g., 'San Francisco, CA' or 'Toronto, ON'"
      },
      "units": {
        "type": "string",
        "enum": ["fahrenheit", "celsius"],
        "description": "Temperature units for the response. Defaults to 'fahrenheit' if not specified."
      }
    },
    "required": ["city"]
  }
}
```

### Usage in API call:

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 1024,
  "tools": [
    {
      "name": "get_weather",
      "description": "Retrieves current weather conditions for a specified city...",
      "input_schema": { "..." : "..." }
    }
  ],
  "messages": [
    {"role": "user", "content": "What's the weather like in Boston?"}
  ]
}
```

---

## Medium Tool (3-5 Parameters)

A database query tool with multiple filter and control parameters.

```json
{
  "name": "query_database",
  "description": "Executes a structured query against the application database and returns matching records. Use this tool when the user wants to look up, search, or filter data from a specific table. Supports filtering by field values, sorting, and pagination. Returns up to the specified limit of records (default 20, max 100). Do not use this for write operations; use insert_record or update_record instead.",
  "input_schema": {
    "type": "object",
    "properties": {
      "table": {
        "type": "string",
        "enum": ["users", "orders", "products", "invoices", "support_tickets"],
        "description": "The database table to query."
      },
      "filters": {
        "type": "object",
        "description": "Key-value pairs to filter results. Keys are column names, values are the exact match criteria. Example: {\"status\": \"active\", \"region\": \"US\"}",
        "additionalProperties": {
          "type": "string"
        }
      },
      "sort_by": {
        "type": "string",
        "description": "Column name to sort results by. Defaults to the table's primary key if not specified."
      },
      "sort_order": {
        "type": "string",
        "enum": ["asc", "desc"],
        "description": "Sort direction. Defaults to 'asc'."
      },
      "limit": {
        "type": "integer",
        "minimum": 1,
        "maximum": 100,
        "description": "Maximum number of records to return. Defaults to 20."
      }
    },
    "required": ["table"]
  }
}
```

---

## Complex Tool (Nested Objects, Arrays)

A calendar event creation tool with attendees, recurrence, and reminders.

```json
{
  "name": "create_calendar_event",
  "description": "Creates a new calendar event with optional attendees, recurrence rules, and reminders. Use this when the user wants to schedule a meeting, appointment, or recurring event. The event is created in the user's primary calendar. Attendees receive email invitations automatically. For recurring events, specify the recurrence pattern; individual occurrences can be modified later with update_calendar_event. Time zones default to the user's profile setting if not specified.",
  "input_schema": {
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "Event title displayed on the calendar.",
        "minLength": 1,
        "maxLength": 200
      },
      "description": {
        "type": "string",
        "description": "Detailed event description or agenda. Supports plain text only.",
        "maxLength": 5000
      },
      "start_time": {
        "type": "string",
        "format": "date-time",
        "description": "Event start time in ISO 8601 format, e.g., '2025-03-15T14:00:00-07:00'."
      },
      "end_time": {
        "type": "string",
        "format": "date-time",
        "description": "Event end time in ISO 8601 format. Must be after start_time."
      },
      "time_zone": {
        "type": "string",
        "description": "IANA time zone identifier, e.g., 'America/New_York'. Defaults to user's profile time zone."
      },
      "location": {
        "type": "string",
        "description": "Physical location or virtual meeting URL."
      },
      "attendees": {
        "type": "array",
        "description": "List of attendees to invite to the event.",
        "items": {
          "type": "object",
          "properties": {
            "email": {
              "type": "string",
              "format": "email",
              "description": "Attendee's email address."
            },
            "name": {
              "type": "string",
              "description": "Attendee's display name."
            },
            "role": {
              "type": "string",
              "enum": ["required", "optional", "resource"],
              "description": "Attendee's role. 'required' for must-attend, 'optional' for may-attend, 'resource' for rooms/equipment."
            }
          },
          "required": ["email"]
        }
      },
      "recurrence": {
        "type": "object",
        "description": "Recurrence rule for repeating events. Omit for one-time events.",
        "properties": {
          "frequency": {
            "type": "string",
            "enum": ["daily", "weekly", "monthly", "yearly"],
            "description": "How often the event repeats."
          },
          "interval": {
            "type": "integer",
            "minimum": 1,
            "maximum": 365,
            "description": "Interval between occurrences. E.g., frequency='weekly' + interval=2 means every 2 weeks."
          },
          "days_of_week": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": ["monday", "tuesday", "wednesday", "thursday", "friday", "saturday", "sunday"]
            },
            "description": "For weekly recurrence, which days of the week. E.g., ['monday', 'wednesday', 'friday']."
          },
          "end_date": {
            "type": "string",
            "format": "date",
            "description": "Date after which the recurrence stops, in YYYY-MM-DD format."
          },
          "max_occurrences": {
            "type": "integer",
            "minimum": 1,
            "description": "Maximum number of occurrences. Alternative to end_date."
          }
        },
        "required": ["frequency"]
      },
      "reminders": {
        "type": "array",
        "description": "List of reminders to set before the event.",
        "items": {
          "type": "object",
          "properties": {
            "minutes_before": {
              "type": "integer",
              "minimum": 0,
              "maximum": 40320,
              "description": "Minutes before the event to trigger the reminder. Max is 40320 (4 weeks)."
            },
            "method": {
              "type": "string",
              "enum": ["email", "popup", "sms"],
              "description": "How the reminder is delivered."
            }
          },
          "required": ["minutes_before", "method"]
        }
      }
    },
    "required": ["title", "start_time", "end_time"]
  }
}
```

---

## Tool Set (Related Tools)

A customer management system with search, detail, update, and ticket creation.

### search_customers

```json
{
  "name": "search_customers",
  "description": "Searches the customer database by name, email, phone, or account ID and returns brief matching records. Use this when the user wants to find a customer or see a list of customers matching certain criteria. Returns up to 20 results with basic info (name, email, account ID, status). For full customer details including order history and notes, use get_customer with the customer_id from these results.",
  "input_schema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "Search query. Matches against name, email, phone, and account ID. Supports partial matching."
      },
      "status_filter": {
        "type": "string",
        "enum": ["active", "inactive", "suspended", "all"],
        "description": "Filter by account status. Defaults to 'all'."
      },
      "limit": {
        "type": "integer",
        "minimum": 1,
        "maximum": 20,
        "description": "Max results to return. Defaults to 10."
      }
    },
    "required": ["query"]
  }
}
```

### get_customer

```json
{
  "name": "get_customer",
  "description": "Retrieves the full profile for a specific customer by their unique customer ID, including contact info, account details, order history summary, and internal notes. Use this after search_customers to get complete details for a specific customer. Requires a valid customer_id from a previous search result.",
  "input_schema": {
    "type": "object",
    "properties": {
      "customer_id": {
        "type": "string",
        "description": "Unique customer identifier, e.g., 'cust_abc123'. Obtained from search_customers results."
      }
    },
    "required": ["customer_id"]
  }
}
```

### update_customer

```json
{
  "name": "update_customer",
  "description": "Updates one or more fields on an existing customer profile. Use this when the user wants to change a customer's contact information, status, or other profile fields. Only the fields provided will be updated; omitted fields remain unchanged. Returns the updated customer profile. Requires a valid customer_id.",
  "input_schema": {
    "type": "object",
    "properties": {
      "customer_id": {
        "type": "string",
        "description": "Unique customer identifier to update."
      },
      "name": {
        "type": "string",
        "description": "Updated full name."
      },
      "email": {
        "type": "string",
        "format": "email",
        "description": "Updated email address."
      },
      "phone": {
        "type": "string",
        "description": "Updated phone number in E.164 format, e.g., '+14155551234'."
      },
      "status": {
        "type": "string",
        "enum": ["active", "inactive", "suspended"],
        "description": "Updated account status."
      },
      "notes": {
        "type": "string",
        "description": "Internal notes to append to the customer profile.",
        "maxLength": 2000
      }
    },
    "required": ["customer_id"]
  }
}
```

### create_ticket

```json
{
  "name": "create_ticket",
  "description": "Creates a new support ticket for a customer. Use this when a customer reports an issue, requests help, or needs follow-up from the support team. The ticket is assigned to the appropriate team based on the category. Returns the new ticket ID and assignment details. Requires a valid customer_id.",
  "input_schema": {
    "type": "object",
    "properties": {
      "customer_id": {
        "type": "string",
        "description": "Customer the ticket is for."
      },
      "subject": {
        "type": "string",
        "description": "Brief ticket subject line.",
        "maxLength": 200
      },
      "description": {
        "type": "string",
        "description": "Detailed description of the issue or request.",
        "maxLength": 5000
      },
      "category": {
        "type": "string",
        "enum": ["billing", "technical", "account", "shipping", "returns", "general"],
        "description": "Ticket category for routing to the correct team."
      },
      "priority": {
        "type": "string",
        "enum": ["low", "medium", "high", "urgent"],
        "description": "Ticket priority level. Defaults to 'medium'."
      }
    },
    "required": ["customer_id", "subject", "description", "category"]
  }
}
```

---

## Complete API Call Example

Putting it all together with a full messages API request:

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 1024,
  "tools": [
    {
      "name": "search_customers",
      "description": "Searches the customer database...",
      "input_schema": { "..." : "see above" }
    },
    {
      "name": "get_customer",
      "description": "Retrieves full customer profile...",
      "input_schema": { "..." : "see above" }
    }
  ],
  "tool_choice": {"type": "auto"},
  "messages": [
    {"role": "user", "content": "Can you look up the customer John Smith and tell me their account status?"}
  ]
}
```

Claude would first call `search_customers` with query "John Smith", then call `get_customer` with the returned customer_id to get full details.
