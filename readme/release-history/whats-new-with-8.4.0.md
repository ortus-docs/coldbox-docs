---
description: Upcoming release
---

# What's New With 8.4.0

ColdBox 8.4.0 is a focused security release: a new router setting closes off direct, unrouted handler execution via a client-supplied `?event=`/`form.event`.

## Major Highlights

### 🔒 Close Unrouted Event Execution: `allowEventOverrides()`

By default, if no route matches a request, ColdBox falls back to letting `url.event` or `form.event` pick the handler action to run. That is convenient during development, but once an application defines routes for every URL it serves, the same fallback lets a client reach **any** handler action directly, bypassing routing (and anything, like route middleware, that only runs for matched routes).

`Router.allowEventOverrides( false )` turns that fallback off. A client-supplied `event` field is stripped before route matching runs, so only a matched route, or the application's configured default event, can select the event to execute.

```javascript
// config/Router.bx|cfc
function configure(){
    allowEventOverrides( false );
}
```

{% hint style="info" %}
Defaults to **true**, ColdBox's historical behavior, so upgrading changes nothing until you opt in. Turn it off once your routes cover every URL you intend to serve.
{% endhint %}

See [Application Router](../../the-basics/routing/application-router.md#configuration-methods) and [Security Best Practices](../../digging-deeper/security/best-practices.md#secure-by-default).

## Release Notes

{% tabs %}
{% tab title="ColdBox" %}

### Added

`Router.allowEventOverrides( boolean allow = true )` stops a client-supplied `url.event`/`form.event` from selecting the event to run when no route matches the request. Defaults to `true`, so upgrading changes nothing until you opt in ([#744](https://github.com/ColdBox/coldbox-platform/pull/744))

{% endtab %}
{% endtabs %}
