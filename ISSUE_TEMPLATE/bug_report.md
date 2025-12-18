---
name: Bug Report
about: Create a report to help us improve a library
title: "[BUG] A brief, descriptive title"
labels: bug
assignees: ''

---

**Describe the bug**
A clear and concise description of what the bug is. Please include the module and class where the bug occurs if you know it (e.g., `ice-floe-core`, `ContextualSequence`).

**To Reproduce**
Please provide a minimal, self-contained code snippet that demonstrates the problem. This is the most important part of the bug report. A failing unit test is the absolute best way to demonstrate a bug.

```java
// Your minimal, reproducible code example here
// For example:
Sequence<String, Integer> sequence = Sequence.Builder.of(String.class)
    // ... your sequence that causes the bug
    .build();

// The input that triggers the bug
String input = "...";

// The call that fails
sequence.apply(input);
```

**Expected behavior**
A clear and concise description of what you expected to happen.

**Observed behavior**
Please describe what actually happened. Include the full stack trace if an exception was thrown.

```
(Paste your stack trace here)
```

**Environment (please complete the following information):**
 - **Ice Floe Version:** [e.g., 1.0-SNAPSHOT]
 - **Java Version:** [e.g., 21.0.1]
 - **Maven Version:** [e.g., 3.8.6]
 - **OS:** [e.g., Windows 10, Ubuntu 22.04]

**Additional context**
Add any other context about the problem here. For example, are you using this in a multi-threaded environment? Are you integrating with a specific framework?
