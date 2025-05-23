# 📄 **LAGRA Logger - Documentation**

LAGRA is a **lightweight, fast, and extensible Go logging library** inspired by high-performance loggers like Zerolog. It supports **structured logging**, **colorized output**, **JSON**, **log levels**, **asynchronous logging**, **custom hooks**, and more.

---

## 🚀 **Features**

✅ Minimal and fast <br>
✅ Log levels filtering (Info, Warn, Error) <br>
✅ Colorized terminal output (customizable) <br>
✅ JSON log formatting <br>
✅ Contextual fields in all logs <br>
✅ Custom timestamp format <br>
✅ Hooks for additional processing <br>
✅ Optional asynchronous logging <br>
✅ File logging support <br>

---

## 📦 **Installation**

Since it's your own project, simply import it:

```go
import "github.com/simplyYan/LAGRA"
```

---

## ⚙️ **Configuration**

All options are set through the `LagraConfig` struct:

```go
type LagraConfig struct {
	LogFile       string            // Path to log file, "" for no file logging.
	EnableColor   bool              // Colorize terminal output.
	MinLevel      LogType           // Minimum log level to output.
	ContextFields map[string]string // Key-value pairs to attach to all logs.
	JSONFormat    bool              // Output logs in JSON.
	TimeFormat    string            // Timestamp format using Go's time layout.
	CustomColors  map[LogType]string// ANSI escape codes for custom colors.
	Async         bool              // Enable asynchronous logging.
}
```

---

## ✅ **Log Levels**

```go
const (
	Info  LogType = "INFO"
	Warn  LogType = "WARN"
	Error LogType = "ERROR"
)
```

The logger will only output logs at or above the configured `MinLevel`.

---

## 🏗️ **Initialization**

```go
lagra, err := lagra.NewLagra(lagra.LagraConfig{
	LogFile:       "app.log",
	EnableColor:   true,
	MinLevel:      lagra.Info,
	ContextFields: map[string]string{"app": "LAGRA", "env": "production"},
	JSONFormat:    false,
	TimeFormat:    "2006-01-02 15:04:05",
	Async:         true,
})
if err != nil {
	log.Fatal(err)
}
```

✅ If `Async` is `true`, logs are processed in a separate goroutine.
✅ Use `Close()` to safely shut down the logger.

---

## 📤 **Logging**

Use the provided methods for different log levels:

```go
lagra.Info("Application started")
lagra.Warn("Cache miss")
lagra.Error("Failed to connect to DB")
```

Each method automatically handles log formatting, colorization, context, and output.

---

## 🎨 **Color Customization**

To override default colors:

```go
lagra.CustomColors: map[lagra.LogType]string{
	lagra.Info:  "\033[34m", // Blue
	lagra.Warn:  "\033[35m", // Magenta
	lagra.Error: "\033[31m", // Red
}
```

If `EnableColor` is false, output will be plain text.

---

## 🔗 **Hooks**

Attach custom hooks to execute logic every time a log is emitted:

```go
lagra.AddHook(func(level lagra.LogType, msg string) {
	// Example: send log to a remote service
	fmt.Println("HOOK:", level, msg)
})
```

Multiple hooks are supported and executed in the order they were added.

---

## 📝 **Output Formats**

### **1. Plain Text (Default)**

```
2025-05-23 14:30:00 [INFO] Application started
```

With colors if `EnableColor = true`.

---

### **2. JSON Format**

If `JSONFormat` is `true`, logs will look like:

```json
{
  "time": "2025-05-23 14:30:00",
  "level": "INFO",
  "message": "Application started",
  "app": "LAGRA",
  "env": "production"
}
```

✅ Useful for structured logging and log aggregation systems like ELK stack.

---

## ⏱️ **Custom Time Format**

Use Go's `time.Format` layout:

```go
TimeFormat: "2006-01-02 15:04:05"
```

For ISO8601:

```go
TimeFormat: time.RFC3339
```

---

## 📂 **File Logging**

If `LogFile` is set, logs are also written to the specified file.

Example:

```go
LogFile: "app.log"
```

✅ Supports concurrent writes in async mode.

---

## ⚡ **Asynchronous Logging**

If `Async = true`:

* Logs are pushed to a buffered channel.
* Background goroutine processes and writes logs.
* Improves performance in high-throughput systems.

**Make sure to call:**

```go
lagra.Close()
```

To gracefully stop the goroutine and close files.

---

## ❌ **Closing the Logger**

Always close LAGRA when shutting down your application:

```go
lagra.Close()
```

This ensures all buffered logs are flushed.

---

## ❓ **Example Usage**

```go
package main

import (
	"fmt"
	"github.com/simplyYan/LAGRA"
)

func main() {
	logger, _ := lagra.NewLagra(lagra.LagraConfig{
		LogFile:       "logfile.log",
		EnableColor:   true,
		MinLevel:      lagra.Info,
		ContextFields: map[string]string{"service": "auth"},
		JSONFormat:    false,
		TimeFormat:    "2006-01-02 15:04:05",
		Async:         true,
	})

	logger.AddHook(func(level lagra.LogType, msg string) {
		fmt.Println("Custom Hook ->", level, msg)
	})

	logger.Info("Server started")
	logger.Warn("Memory usage high")
	logger.Error("Server crashed")

	logger.Close()
}
```

---

## 🛠️ **How to Contribute**

* Fork the repository
* Add new features or improvements
* Submit a pull request with description and examples

---

## 🙋 **Support**

For questions or suggestions, feel free to reach out or open an issue in your project's repository.

---

## 🏁 **Summary**

LAGRA provides an **elegant balance** between simplicity and power:

✅ Structured logs
✅ Fast performance
✅ Highly configurable
✅ Suitable for both CLI tools and web services

---

**Happy logging with LAGRA!** 🚀🖊️