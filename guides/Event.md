# Event

### Event manager based on [Backbone.Events](http://backbonejs.org/#Events) - [Documentation](http://trimethyl.github.io/trimethyl/module-event.html)

All events generated from Trimethyl use `Event` instead of `Ti.App.fireEvent/addEventListener`.

This article will explain you why we don't use [Ti.App.fireEvent](http://www.tidev.io/2014/09/10/the-case-against-ti-app-fireevent-2/).

#### Attach events

```js
Event.on("custom_event", function(e) {
   console.log(e);
});
```

#### Fire events

```js
Event.trigger("custom_event", { id: 1, foo: "bar" });
```

#### Remove events

```js
Event.off("custom_events");
```