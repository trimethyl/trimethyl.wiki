# Sentry

Logging of exceptions and messages across the app in real time to avoid bugs or have a better understanding of what's going on.

## Configuration

In your Alloy project config.json file, add the following either in `global` which could make sense since it reports the environment or an `env` dependent block.

```json
{
    "T": {
        "sentry": {
            "dsn": "http://000000000000@sentry_server.com/XX",
            "sentry_secret": "XXXXXXXXXXXXXXXXXXXXXXX"
        }
    }
}
```

## Installation

As with other Trimethyl modules, you just initialise it like the code below

```javascript
var Sentry = require('T/sentry');
```

## Usage

Now to monitor exceptions use it like this

```javascript
try {
    // Code here
} catch (e) {
    Sentry.captureException(e); //Note it's not a string but the Error object thrown by the Exception
}
```

Or you can call it manually like this

```javascript
Sentry.captureException(new Error("Error test here"));
```

Other supported methods are the same ones supported by the [Sentry Javascript SDK](https://docs.sentry.io/clients/javascript/) with their options

### Some of the methods are

- setUserContext
- captureMessage
- captureBreadcrumb

Examples for all of the above

```javascript

Sentry.captureBreadcrumb({
	message: 'Item added to shopping cart',
	category: 'action',
	data: {
	 isbn: '978-1617290541',
	 cartSize: '3'
	}
});

Sentry.setUserContext({
	username: "JohnDoe",
	id: "1"
});

Sentry.captureMessage("Done", {
    level: "info"
});

```