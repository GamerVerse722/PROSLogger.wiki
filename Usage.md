# Initialization
- When starting with PROSLogger you will have to set the Manager log level and create your instance of a logger..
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
- When logger is initialized you will be able to use logger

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
- The manager can be used to register events so that when a log happens it runs a function with the logging data.
```c++
struct LoggerEvent {
    LogLevel level;
    std::string groupId;
    std::string message;
    std::string formattedMessage;
};
```
```c++
void logger_subscriber(PROSLogger::LoggerEvent event) {
    std::count << "Received Event from " << event.groupId << " with the message: " << event.message << std::endl;
}

PROSLogger::Manager::subscribe(logger_subscriber);

// alternative method
PROSLogger::Manager::subscribe([&](const PROSLogger::LoggerEvent event) {
    std::count << "Received Event from " << event.groupId << " with the message: " << event.message << std::endl;
});
```