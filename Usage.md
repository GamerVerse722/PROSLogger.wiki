# Initialization
- When starting with PROSLogger you will have to set the Manager log level and create your instance of a logger
- For people who uses PROSLogger in your api depot you have to make sure you don't set the log level and let the user set the debug level.

```c++
PROSLogger::Manager::setLevel(PROSLogger::LogLevel::DEBUG);
PROSLogger::Logger log("PROSLogger");

// alternative using namespace
using namepsace PROSLogger;

Manager::setLevel(LogLevel::DEBUG);
Logger log("PROSLogger");
```
# Usage of Logger
- When logger is inilatized you will be able to use logger

```c++
log.debug("Debug Level");
// result: [00:00:00] [Debug] [PROSLogger] Debug Level

log.info("Info Level");
// result: [00:00:00] [Info] [PROSLogger] Info Level

log.warn("Warn Level");
// result: [00:00:00] [Warn] [PROSLogger] Warn Level

log.error("Error Level");
// result: [00:00:00] [Error] [PROSLogger] Error Level
```

# Usage of Manager