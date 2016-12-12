# GA

### Google Analytics proxy - [Documentation](http://trimethyl.github.io/trimethyl/module-ga.html)

To use it, you can set the *Google Analytics UA* in the *tiapp.xml*:

```xml
<property type="string" name="ga.ua">UA-XXXXXXXXX></property>
```

Or you can use the `setTrackerUA` method (not the preferred way).

*Trimethyl.Flow* uses this module to track screens name and screen time tracking.

To track other events, just see the module documentation to learn how to track different type of events.


