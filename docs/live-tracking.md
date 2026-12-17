# Live GPS tracking

RouteMe is described as supporting voluntary GPS sharing by students riding onboard a university vehicle, with priority for a Community Admin when the admin shares for that vehicle.

## Consent

- GPS sharing should not start automatically.
- A contributor explicitly starts sharing.
- The contributor can stop sharing through the application.
- Explain clearly when sharing is active and what location information is visible.

## Freshness states

| State | Described meaning |
|---|---|
| `LIVE` | Updated within the last 30 seconds |
| `STALE` | Updated 30–90 seconds ago |
| `OFFLINE` | Older than 90 seconds or sharing has stopped |

## Volunteer handover and admin priority

The project description specifies that another eligible rider near the route can take over when an active contributor disconnects or stops sharing. A Community Admin's active GPS sharing takes priority over student volunteers.

## Important implementation note

These are project-described behaviors, not an independent audit of the current build. Confirm the actual app behavior, background-location behavior, permissions, and data retention before release.
