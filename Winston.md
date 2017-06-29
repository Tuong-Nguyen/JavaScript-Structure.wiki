## Logger
A logger which can log to different transports (console, file, database (plugins), ...)

- Log levels:

```javascript
{ error: 0, warn: 1, info: 2, verbose: 3, debug: 4, silly: 5 }
```

## Display log:

```javascript
winston.cli();
```

## Querying Log (Loggly-like): 
Winston can query the log for filtering log messages.
