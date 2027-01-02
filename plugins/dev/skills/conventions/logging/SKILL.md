---
name: logging
description: Use when adding, changing or reviewing a log line, log level, metric or span attribute in any language, choosing between them, or deciding what a high-volume path may emit.
metadata:
  covers-text: {"**/*.rs": ["tracing::", "log::", "trace!(", "debug!(", "info!(", "warn!(", "error!(", "span!(", "event!(", "#[instrument", ".record(", "counter!(", "gauge!(", "histogram!("], "**/*.py": ["logging.", "logger.", "log.debug(", "log.info(", "log.warning(", "log.error(", "log.exception(", "structlog", "set_attribute(", "create_counter(", "create_histogram("], "**/*.cs": ["ILogger", "_logger.", "logger.", "Log.", "[LoggerMessage", "SetTag(", "CreateCounter", "CreateHistogram"], "**/*.ts": ["console.", "logger.", "log.", "createCounter(", "createHistogram(", "span.setAttribute"], "**/*.tsx": ["console.", "logger.", "log.", "createCounter(", "createHistogram(", "span.setAttribute"], "**/*.js": ["console.", "logger.", "log.", "createCounter(", "createHistogram(", "span.setAttribute"], "**/*.jsx": ["console.", "logger.", "log.", "createCounter(", "createHistogram(", "span.setAttribute"], "**/*.mjs": ["console.", "logger.", "log.", "createCounter(", "createHistogram(", "span.setAttribute"], "**/*.cpp": ["spdlog", "LOG("], "**/*.go": ["log.", "slog.", "logger."], "**/*.java": ["log.", "logger.", "LOG.", "Logger"], "**/*.kt": ["log.", "logger.", "LOG.", "Logger"]}
  loads-on: {write: src/export.rs, text: "tracing::info!(\"exported\");"}
  not-on: {write: src/export.rs, text: "let a = 1;"}
---

# Logging

Owns what is logged, at what level, and where routine detail goes instead.

- Log only the abnormal: real errors with their context, and facts that happen once per process, such as startup configuration or a migration running. When unsure, leave the line out.
- Leave the expected path unlogged: a guard that skips an item, a branch hit on every request, a routine success.
- Give a high-volume path, such as a loop, handler or per-request branch, a metric counter for per-item visibility instead of routine lines.
- Log a line kept only for debugging at debug level, and put per-operation detail on the current trace span as an attribute.
- Leave an unhandled exception that reaches the global handler to the instrumentation that records it.

## Check

For each new log line, name the abnormal event or once-per-process fact it records, and flag any on a hot path or narrating the normal path.
