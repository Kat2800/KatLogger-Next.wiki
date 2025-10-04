### This page explains what the RAT controller commands are, how to use them, and what they're for.

# Controller Command Reference

A quick guide to managing and interacting with agents.

---

## 🔹 Agent Selection
| Command | Description |
|---------|-------------|
| `agent {id1} {id2} ...` | Select specific agents by ID. Use `all` to select all agents. |
  
---

## 🔹 Agent Management
| Command | Description |
|---------|-------------|
| `list` | Display a list of all available agents. |

---

## 🔹 Logging
| Command | Description |
|---------|-------------|
| `katlogger` | Start continuous logging from the currently selected agents. |

---

## 🔹 Commands
| Command | Description |
|---------|-------------|
| `raw {command}` | Send a raw command to selected agents. <br> **Example:** `raw start program.exe` |

---

## 🔹 Help & Exit
| Command | Description |
|---------|-------------|
| `help` | Show a menu with all available commands. |
| `exit` or `quit` | Exit the controller. |

---

*Tip:* Always check which agents are selected before running commands to avoid unintended actions.
