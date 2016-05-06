## Incomplete:

**GET** `campaigns`

Missing properties:
- Signup configuration (Signup Data Form)
- Multiple partners/sponsors [#6396](https://github.com/DoSomething/phoenix/issues/6396)
- Action guides (new endpoint? Can multiple campaigns use the same action guide?)

**POST** `signups`

Missing properties we collect on Signup Data Form:
- School
- Shipment (requires User address)

**PUT** `users`
- Address
- School

## Non existing:

**POST, PUT, DELETE** `reportback`

**POST, PUT, DELETE** `reportback-item`

**POST, PUT** `shipments`
