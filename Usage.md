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

