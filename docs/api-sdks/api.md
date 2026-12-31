# API v2

This document describes version 2 of the Pirsch API. API version 2 is currently in development. It covers data ingestion and statistics for now. Everything else is still available through [API version 1](/api-sdks/api-v1), which continues to work unchanged.

::: info
All endpoints are relative to `https://api.pirsch.io/api/v2`. Requests and responses use JSON.
:::

## Authentication

API clients authenticate using a client secret, which is sent as a bearer token with every request. There are no access tokens to obtain or refresh.

```
Authorization: Bearer prsh_...
```

Clients are created in the dashboard settings and belong to one of three levels:

| Level | Access | Created in |
|---|---|---|
| Account | All teams and dashboards you have access to. The client never has more permissions than you have yourself. | Account settings |
| Team | All dashboards of the team, including dashboards added later. | Team settings |
| Dashboard | A single dashboard. Clients move with the dashboard when the ownership is transferred. | Dashboard settings → Integration |

The secret is only shown once after the client has been created. Clients can have an optional expiry date and can be deleted at any time, which revokes the secret immediately.

### Roles and Permissions

Each client is assigned a role. A role is a set of permissions, each granting read (`r`) or write (`w`) access to a resource, like `statistics:r` or `ingest:w`. Write access implies read access.

| Role | Description |
|---|---|
| `admin` | All permissions (except for billing). |
| `editor` | Read statistics, settings, and the team, and manage funnels, goals, annotations, links, views, and reports. |
| `viewer` | Read statistics, funnels, goals, annotations, links, views, members, and the team. |
| `ingest` | Send page views, events, and sessions (`ingest:w`) only. |

There is no owner role. The owner of a dashboard or team always has all permissions.

Permissions only apply to the level of the client and below. For example, `account:w` has no effect for a dashboard client. Destructive actions are granted on the level above the resource they affect, so that a client can never delete the resource it belongs to:

* `dashboards:w` (team or account) allows creating and deleting dashboards and their statistics. A dashboard client can't delete its own dashboard, but a team client can delete the dashboards of the team.
* `teams:w` (account) allows creating, renaming, and deleting teams.
* Deleting the account and changing the billing are not possible using the API.

With Pirsch Plus, you can create custom roles with any combination of permissions for your account or team. Custom roles stay usable if the subscription ends, but they can no longer be created or edited.

Dashboard clients and members can use the custom roles of the dashboard owner's account or of the dashboard's team. If the owner changes (ownership transfer) or the dashboard is added to or removed from a team (including deleting the team), custom roles that can no longer be used for the dashboard are copied to the account of the new owner, with the same name, description, and permissions. The clients and members of the dashboard are moved to the copies, so that the previous owner or team can no longer change their permissions. The original roles are not changed. Dashboards that belong to a team can't be transferred to another owner. They must be removed from the team first.

API clients can manage clients, roles, and members (`clients:w`, `roles:w`, `members:w`) only on levels below their own, so that they can never change their own access. For example, a team client can create and delete clients for the dashboards of the team, and an account client for all teams and dashboards, but neither can manage the clients of its own team or account. Clients can't be granted more permissions than the client (or user) creating them has. Deleting the account and changing the billing (`billing:w`) are never possible using the API.

`GET /permissions` lists all resources and the permissions of the predefined roles. `GET /dashboards/{dashboard_id}/roles`, `GET /teams/{team_id}/roles`, and `GET /account/roles` list the roles with the permissions effective on that level (add `?clients=true` for the permissions effective for clients).

## IDs

IDs carry a prefix to identify their type, like `dash_KLV1eJzdGw` for a dashboard. Passing an ID of the wrong type results in an error.

| Prefix | Type |
|---|---|
| `dash_` | Dashboard |
| `team_` | Team |
| `user_` | User account |
| `cli_` | API client |
| `role_` | Custom role |
| `goal_` | Conversion goal |
| `funnel_` | Funnel |

## Errors

Errors are returned with an HTTP status code and a list of errors. The `code` is stable and can be used to handle errors programmatically. The `field` is set for validation errors.

```JSON
{
    "errors": [
        {
            "code": "invalid_request",
            "message": "The metric 'unknown' is invalid.",
            "field": "metrics"
        }
    ]
}
```

| Status | Code | Description |
|---|---|---|
| 400 | `invalid_request` | The request is invalid. |
| 401 | `unauthorized` | The client secret is missing or invalid. |
| 402 | `requires_plus` | The feature requires Pirsch Plus. |
| 403 | `forbidden` | The permission for this action is missing. |
| 403 | `request_denied` | Data is not accepted, for example, if the dashboard owner has no active subscription or exceeded the limit. |
| 404 | `not_found` | The resource doesn't exist, or the client has no access to it. |
| 429 | `rate_limited` | Too many requests. See the `X-RateLimit-*` and `Retry-After` headers. |
| 500 | `internal_error` | An unexpected error occurred. The response contains a `time` you can provide when reporting the error. |
| 503 | `timeout` | The statistics query took too long (60 seconds, or 20 seconds without authentication). Try again with a shorter period or fewer filters. |

API version 2 only changes in a backwards compatible way. New fields and endpoints may be added, so make sure to ignore unknown fields in responses.

## Rate Limits

Requests are limited per client (600 per minute by default). The limit can be changed for each client. Ingestion endpoints are only limited if a limit has been set for the client.

## Dashboards

`GET /dashboards`

Lists all dashboards the client has access to, including the permissions on each dashboard.

::: details EXAMPLE RESPONSE
```JSON
[
    {
        "id": "dash_KLV1eJzdGw",
        "hostname": "example.com",
        "display_name": "Example",
        "timezone": "Europe/Berlin",
        "team_id": "team_8BQdZRvdqM",
        "permissions": ["statistics:r", "ingest:w"]
    }
]
```
:::

`GET /dashboards/{dashboard_id}` returns a single dashboard including the number of members (requires `dashboard:r`). `GET /dashboards/{dashboard_id}/permissions` returns the permissions on a single dashboard.

### Conversion Goals

`GET /dashboards/{dashboard_id}/goals`

Lists the conversion goals of the dashboard (requires `goals:r`). The `pattern` is the regular expression used to filter the path and can be used with the `matches` filter operator.

::: details EXAMPLE RESPONSE
```JSON
[
    {
        "id": "goal_Y7WgW56dl6",
        "name": "Visited sign up",
        "path_pattern": "/signup",
        "pattern": "(?i)^/signup$",
        "visitor_goal": 10000,
        "cr_goal": 5,
        "custom_metric_total_goal": null,
        "custom_metric_avg_goal": null,
        "tags": []
    }
]
```
:::

### Funnels

`GET /dashboards/{dashboard_id}/funnels`

Lists the funnel definitions of the dashboard (requires `funnels:r`). The `filter` of each step can be passed to the steps of a [funnel request](#funnels-1) as is. The `fields` are the step definition as configured in the dashboard. Funnels require Pirsch Plus. Without it, an empty list is returned.

::: details EXAMPLE RESPONSE
```JSON
[
    {
        "id": "funnel_Mdz7x8Wn1b",
        "name": "Sign Up",
        "tags": ["marketing"],
        "consecutive": false,
        "reverse": false,
        "steps": [
            {
                "name": "Home",
                "filter": [
                    {"operator": "or", "filter": [{"dimension": "path", "operator": "is", "values": ["/"]}]}
                ],
                "fields": {"path": ["/"]}
            },
            {
                "name": "Sign Up",
                "filter": [
                    {"operator": "or", "filter": [{"dimension": "event", "operator": "is", "values": ["Sign Up"]}]}
                ],
                "fields": {"event_name": ["Sign Up"]}
            }
        ]
    }
]
```
:::

## Sending Data

The ingestion endpoints accept up to 1,000 items per request. Items are processed in order of their `time` (if set). The data can be sent to up to 10 dashboards at once (for example, for roll-up views). If no dashboard is set, the dashboard the client belongs to is used.

All dashboards require the `ingest:w` permission, otherwise the request fails as a whole. If a URL contains a hostname, it must match the dashboard hostname or one of its [additional domains](/advanced/domains-rollup). Data is not accepted if the owner of a dashboard doesn't have an active subscription.

The response contains the result for each dashboard.

::: details EXAMPLE RESPONSE
```JSON
{
    "results": [
        {
            "dashboard_id": "dash_KLV1eJzdGw",
            "accepted": 9,
            "filtered": 0,
            "rejected": 1,
            "errors": ["The hostname of the URL doesn't match the dashboard hostname or one of its additional domains."]
        }
    ]
}
```
:::

`filtered` counts requests that have been filtered (for example, bots or traffic filters). `rejected` counts invalid requests.

### Page Views

`POST /ingest/page-views`

::: details EXAMPLE REQUEST
```JSON
{
    "dashboards": ["dash_KLV1eJzdGw"],
    "page_views": [
        {
            "url": "https://example.com/full/url?including=parameters",
            "ip": "123.456.789.0",
            "user_agent": "User-Agent header",
            "accept_language": "Accept-Language header",
            "accept_encoding": "Accept-Encoding header",
            "sec_ch_ua": "Sec-CH-UA header (optional)",
            "sec_ch_ua_mobile": "Sec-CH-UA-Mobile header (optional)",
            "sec_ch_ua_platform": "Sec-CH-UA-Platform header (optional)",
            "sec_ch_ua_platform_version": "Sec-CH-UA-Platform-Version header (optional)",
            "sec_ch_width": "Sec-CH-Width header (optional)",
            "sec_ch_viewport_width": "Sec-CH-Viewport-Width header (optional)",
            "title": "Page title (optional)",
            "referrer": "Referer header (optional)",
            "screen_width": 1920,
            "screen_height": 1080,
            "tags": {"author": "John"},
            "time": "2026-12-28T10:00:00Z",
            "disable_bot_filter": false
        }
    ]
}
```
:::

The `url`, `ip`, `user_agent`, `accept_language`, and `accept_encoding` are required. The headers are used to identify bots, so make sure to pass the headers sent by the client. Unlike API version 1, API version 2 doesn't set defaults if they are missing and rejects the request instead. Tags require Pirsch Plus. The `time` is optional and defaults to the current time.

### Events

`POST /ingest/events`

Events have the same fields (and required fields) as page views, plus the event name, duration, and metadata.

::: details EXAMPLE REQUEST
```JSON
{
    "dashboards": ["dash_KLV1eJzdGw"],
    "events": [
        {
            "event_name": "Sign Up",
            "event_duration": 42,
            "event_meta": {"plan": "Plus", "price": 99.5},
            "non_interactive": false,
            "url": "https://example.com/signup",
            "ip": "123.456.789.0",
            "user_agent": "User-Agent header",
            "accept_language": "Accept-Language header",
            "accept_encoding": "Accept-Encoding header"
        }
    ]
}
```
:::

### Sessions

`POST /ingest/sessions`

Extends sessions to prevent them from being counted as bounced. The `ip`, `user_agent`, `accept_language`, and `accept_encoding` are required.

::: details EXAMPLE REQUEST
```JSON
{
    "dashboards": ["dash_KLV1eJzdGw"],
    "sessions": [
        {
            "url": "https://example.com/page",
            "ip": "123.456.789.0",
            "user_agent": "User-Agent header",
            "accept_language": "Accept-Language header",
            "accept_encoding": "Accept-Encoding header"
        }
    ]
}
```
:::

### JavaScript

`pa.js` uses the browser endpoints `/ingest/browser/page-view`, `/ingest/browser/event`, and `/ingest/browser/session`. They identify the dashboard using the identification code and the hostname of the URL and don't require a client.

The script uses API version 2 by default. If `data-hit-endpoint`, `data-event-endpoint`, or `data-session-endpoint` are set (for example, to [proxy requests](/advanced/proxy)), the script keeps using API version 1 for these requests, so existing setups continue to work without changes. The browser endpoints only use the `referrer` field of the request body. The `Referer` header is ignored, as it contains the current page for requests sent by the script. To send data to multiple dashboards, use the `data-domain` attribute as described for [rollup views](/advanced/domains-rollup).

## Statistics

All statistics endpoints require the `statistics:r` permission and return statistics for a single dashboard.

### Period

The period limits the statistics to a date range. Dates are passed as `YYYY-MM-DD` or as RFC 3339 timestamps to filter by time. The timezone and the first day of the week default to the dashboard settings. If no period is set, the last seven days are used.

```JSON
{
    "from": "2026-12-01",
    "to": "2026-12-28",
    "timezone": "Europe/Berlin",
    "start_week_on_sunday": false,
    "compare": {
        "from": "2026-11-01",
        "to": "2026-11-28"
    }
}
```

The period is limited to the dates statistics are available for. The effective period is returned with every response.

### Dimensions and Metrics

Dimensions group the results, metrics are the values calculated for each group. Both can be passed as a name, or as an object for those requiring additional parameters.

**Dimensions:** `bounced`, `browser`, `browser_version`, `channel`, `city`, `country`, `day`, `duration`, `entry_path`, `entry_title`, `event`, `event_meta`, `event_meta_key`, `event_meta_value`, `event_path`, `exit_path`, `exit_title`, `hostname`, `hour`, `language`, `minute`, `month`, `os`, `os_version`, `page_views`, `path`, `platform`, `referrer`, `referrer_icon`, `referrer_name`, `region`, `screen_class`, `session_events`, `session_id`, `start`, `tag_key`, `tag_value`, `tags`, `time`, `time_on_page`, `title`, `utm_campaign`, `utm_content`, `utm_medium`, `utm_source`, `utm_term`, `visitor_id`, `week`, `weekday`, `year`

**Metrics:** `avg_session_duration`, `avg_time_on_page`, `bounce_rate`, `bounced`, `bounces`, `cr`, `duration`, `entries`, `entry_rate`, `events`, `exit_rate`, `exits`, `extended`, `page_views`, `relative_views`, `relative_visitors`, `sessions`, `start`, `time`, `visitors`, and the attributes `browser`, `browser_version`, `channel`, `city`, `country`, `entry_path`, `entry_title`, `exit_path`, `exit_title`, `hostname`, `language`, `os`, `os_version`, `platform`, `referrer`, `referrer_icon`, `referrer_name`, `region`, `screen_class`, `utm_campaign`, `utm_content`, `utm_medium`, `utm_source`, `utm_term` (use `{"name": "browser", "any": true}` to select any value per group).

| Field | Parameters |
|---|---|
| `tag_value` | `key` (required) |
| `event_meta_value` | `path` (required), `type` (`string`, `int`, `float`), `column` |
| `event_meta` | `path`, `type`, `function` (`sum`, `avg`, `median`), `column` |
| `session_events` | `event` |
| `country`, `region`, `referrer`, `event_meta_key` | `any` |
| `bounced`, `start` (metric) | `min` |
| `extended`, `duration`, `page_views`, `time` (metric) | `max` |

A report can have up to 50 dimensions and 50 metrics. The platform is returned (and filtered) as `desktop`, `mobile`, or `unknown`. Visitor IDs are returned as strings to keep their precision and can be filtered as strings.

### Filter

Filters have a dimension, an operator, and one or more values (up to 1,000). They are combined using AND. Use groups to combine filters using `or`, `and`, or `not`. Groups can be nested up to five levels.

Operators: `is`, `is_not`, `contains`, `contains_not`, `matches`, `matches_not` (regular expressions), `greater`, `greater_or_equal`, `less`, `less_or_equal` (numeric dimensions only).

```JSON
[
    {"dimension": "path", "operator": "contains", "values": ["/blog"]},
    {
        "operator": "or",
        "filter": [
            {"dimension": "country", "operator": "is", "values": ["de", "at"]},
            {"dimension": {"name": "tag_value", "key": "author"}, "operator": "is", "values": ["John"]}
        ]
    },
    {"dimension": "platform", "operator": "is", "values": ["mobile"]}
]
```

### Reports

`POST /dashboards/{dashboard_id}/report`

Returns metrics grouped by dimensions. The values of each result are in the same order as the requested dimensions and metrics. If a comparison period has been set, the metrics for it are returned in `compare_metrics`. The results are limited to 10,000 entries by default.

::: details EXAMPLE REQUEST
```JSON
{
    "period": {"from": "2026-12-01", "to": "2026-12-28"},
    "metrics": ["visitors", "page_views", "bounce_rate"],
    "dimensions": ["path"],
    "filter": [
        {"dimension": "country", "operator": "is", "values": ["de"]}
    ],
    "order_by": [
        {"metric": "visitors", "direction": "desc"},
        {"dimension": "path", "direction": "asc"}
    ],
    "pagination": {"offset": 0, "limit": 10},
    "options": {"include_imported": true}
}
```
:::

::: details EXAMPLE RESPONSE
```JSON
{
    "period": {
        "from": "2026-12-01T00:00:00Z",
        "to": "2026-12-28T00:00:00Z",
        "timezone": "Europe/Berlin",
        "include_time": false
    },
    "dimensions": ["path"],
    "metrics": ["visitors", "page_views", "bounce_rate"],
    "results": [
        {"dimensions": ["/"], "metrics": [2042, 2512, 0.43]},
        {"dimensions": ["/pricing"], "metrics": [368, 410, 0.31]}
    ]
}
```
:::

### Funnels

`POST /dashboards/{dashboard_id}/funnel`

Calculates a funnel for two or more steps (up to 20). Each step is a list of filters. Set `consecutive` to only count visitors completing the steps directly after each other, and `reverse` to walk the steps backwards in time. Funnels require Pirsch Plus.

::: details EXAMPLE REQUEST
```JSON
{
    "period": {"from": "2026-12-01", "to": "2026-12-28"},
    "steps": [
        [{"dimension": "path", "operator": "is", "values": ["/"]}],
        [{"dimension": "path", "operator": "is", "values": ["/pricing"]}],
        [{"dimension": "event", "operator": "is", "values": ["Sign Up"]}]
    ],
    "consecutive": false,
    "reverse": false
}
```
:::

::: details EXAMPLE RESPONSE
```JSON
{
    "period": {"from": "2026-12-01T00:00:00Z", "to": "2026-12-28T00:00:00Z", "timezone": "UTC", "include_time": false},
    "steps": [
        {"step": 1, "visitors": 2389, "relative_visitors": 1, "previous_visitors": 0, "relative_previous_visitors": 0, "dropped": 0, "drop_off": 0},
        {"step": 2, "visitors": 158, "relative_visitors": 0.066, "previous_visitors": 2389, "relative_previous_visitors": 1, "dropped": 2231, "drop_off": 0.934}
    ]
}
```
:::

### Next Steps (Visitor Journey)

`POST /dashboards/{dashboard_id}/funnel/next`

Returns the page views and events following the last step (or preceding the first step if `reverse` is set). This is used for the visitor journey and requires at least one step. The actions can be searched and are limited to 100 entries by default. This endpoint requires Pirsch Plus.

::: details EXAMPLE REQUEST
```JSON
{
    "period": {"from": "2026-12-01", "to": "2026-12-28"},
    "steps": [
        [
            {"dimension": "entry_path", "operator": "is", "values": ["/"]},
            {"dimension": "path", "operator": "is", "values": ["/"]}
        ]
    ],
    "consecutive": true,
    "search": "",
    "pagination": {"limit": 5}
}
```
:::

::: details EXAMPLE RESPONSE
```JSON
{
    "period": {"from": "2026-12-01T00:00:00Z", "to": "2026-12-28T00:00:00Z", "timezone": "UTC", "include_time": false},
    "visitors": 2035,
    "no_further_action": 1567,
    "actions": [
        {"event": "Logged in", "visitors": 123},
        {"path": "/pricing", "visitors": 95}
    ]
}
```
:::

### Public Dashboards and Access Links

Statistics of public dashboards can be read without authentication. For dashboards shared using an access link, pass the code from the link as the `access` query parameter. Both only grant read access.

Requests without authentication have lower limits for reports and funnels and time out after 20 seconds:

| Limit | Authenticated | Without authentication |
|---|---|---|
| Dimensions | 50 | 30 |
| Metrics | 50 | 32 |
| Order by fields | 10 | 6 |
| Filter nesting | 5 | 3 |
| Filters (including groups) | 200 | 100 |
| Values per filter | 1,000 | 150 |
| Results per page | 10,000 | 10,000 |
| Funnel steps | 20 | 20 |
