# LAGRA — Lightweight And Generic Robust Logger

## Overview

LAGRA is a simple, efficient, and dependency-free logging library written in Go. It provides thread-safe logging with support for multiple log levels, colored terminal output, buffered asynchronous file logging, and custom log file paths. Designed to be minimalistic yet powerful, LAGRA is compatible with Windows, Linux, and macOS terminals supporting ANSI escape codes.

---

## Features

* **Multiple log levels:** INFO, WARN, ERROR.
* **Optional colored output:** configurable ANSI color output for terminal readability.
* **Buffered asynchronous file logging:** logs are buffered and flushed periodically to avoid blocking.
* **Thread-safe:** safe for concurrent use by multiple goroutines.
* **Custom log file paths:** ability to specify different log files per message.
* **No external dependencies:** uses only Go standard library.
* **Cross-platform:** supports Windows (via ANSI), Linux, and macOS terminals.
* **Graceful shutdown:** ensures logs are flushed on logger closure.

---

## Installation

LAGRA is provided as a Go package. You can include it in your project by copying the source or managing it as a module:

```bash
go get github.com/simplyYan/LAGRA
```

*(Adjust import paths according to your repository)*

---

## Usage

### Basic example

```go
package main

import (
	"log"

	"github.com/simplyYan/LAGRA"
)

func main() {
	// Initialize logger with file output and colored terminal output
	logger, err := lagra.NewLagra(lagra.LagraConfig{
		LogFile:    "application.log",
		EnableColor: true,
	})
	if err != nil {
		log.Fatalf("Failed to create logger: %v", err)
	}
	defer logger.Close()

	logger.Info("Application started successfully.")
	logger.Warn("Disk space running low.")
	logger.Error("Failed to connect to database.")
}
```

### Output

* Colored logs in the terminal (if enabled).
* Plain logs appended to `application.log`.
* Logs include timestamp with millisecond precision, log level, and message.

---

## API Reference

### Types

```go
type LogType string
```

Predefined log types:

* `Info`  — informational messages
* `Warn`  — warning messages
* `Error` — error messages

---

### Configuration

```go
type LagraConfig struct {
	LogFile    string // Path to the log file
	EnableColor bool   // Enable colored output in terminal (default false)
}
```

---

### Main Logger struct

```go
type Lagra struct { ... }
```

* Manages log buffering, file handle, and configuration.
* Handles concurrency and periodic flushing.

---

### Functions

#### `NewLagra(config LagraConfig) (*Lagra, error)`

Creates a new logger instance.

* Opens or creates the specified log file.
* Starts a background goroutine to flush buffered logs every 10 seconds.
* Returns error if file cannot be opened.

#### `(*Lagra) Close()`

Flushes remaining logs and closes the file handle. Call before application shutdown.

#### `(*Lagra) Info(message string)`

Logs an INFO-level message.

#### `(*Lagra) Warn(message string)`

Logs a WARN-level message.

#### `(*Lagra) Error(message string)`

Logs an ERROR-level message.

#### `(*Lagra) InfoWithCustomFile(message, customLogPath string)`

Logs INFO message to a custom log file path.

#### `(*Lagra) WarnWithCustomFile(message, customLogPath string)`

Logs WARN message to a custom log file path.

#### `(*Lagra) ErrorWithCustomFile(message, customLogPath string)`

Logs ERROR message to a custom log file path.

---

## Internals

### Thread Safety

* Uses a `sync.Mutex` to protect access to the log buffer and file.
* Uses `atomic` counter to limit buffered log size before flushing.

### Buffered Logging

* Logs are buffered in memory (slice of strings).
* When buffer reaches 100 entries or every 10 seconds, it flushes to disk.
* Buffered approach minimizes I/O overhead and improves performance.

### Colored Terminal Output

* Uses ANSI escape codes directly to color log messages:

  * INFO: Green
  * WARN: Yellow
  * ERROR: Red
* Color output is controlled by the `EnableColor` flag.
* Colors are only printed to terminal; file output is plain text.

### Cross-platform

* ANSI escape codes are supported on Linux and macOS terminals natively.
* On Windows, modern terminals support ANSI sequences (Windows 10+).
* No external libraries required for color.

---

## Example Output

Terminal (with color enabled):

```
15:04.05.927 - 23/05/2025 - INFO  - Application started successfully.
15:04.05.929 - 23/05/2025 - WARN  - Disk space running low.
15:04.05.930 - 23/05/2025 - ERROR - Failed to connect to database.
```

Log file (`application.log`):

```
15:04.05.927 - 23/05/2025 - INFO  - Application started successfully.
15:04.05.929 - 23/05/2025 - WARN  - Disk space running low.
15:04.05.930 - 23/05/2025 - ERROR - Failed to connect to database.
```

---

## FAQ

**Q: Can I disable colored output?**
A: Yes, set `EnableColor: false` in the config.

**Q: What happens if the log file cannot be opened?**
A: `NewLagra` returns an error and the logger is not created.

**Q: Is LAGRA safe for concurrent logging from multiple goroutines?**
A: Yes, internal locking ensures safe concurrent access.

**Q: Can I change the log file path after initialization?**
A: No, the log file path is fixed at initialization. Use the custom file logging methods to log to other files.

---
