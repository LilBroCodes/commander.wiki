# 🧭 Getting Started

Welcome to **Commander**, a powerful and extensible command registration library for Spigot-based Minecraft plugins. Commander provides a clean, tree-based structure for building commands, with automatic help generation, argument parsing, tab completion, and subcommand routing.

This guide will walk you through creating and registering your first command using Commander.

---

## 📦 Installation

> See [README.md](https://github.com/LilBroCodes/commander/?tab=readme-ov-file#-installation)

---

## 🛠️ Creating a Basic Command

To use Commander, extend the `CommanderCommand` class and define your command structure using a `CommandGroupNode` as the root node.

```java
public class MyFirstCommand extends CommanderCommand {
    public MyFirstCommand() {
        super(new CommandGroupNode("hello", "Base hello command", "MyPlugin"), true);
    }

    @Override
    public void initialize(ExecutorNode<CommandGroupNode> rootNode) {
        // Here you'll add your subcommands
    }
}
```

# 🚀 Registering the Command

To hook your command into your plugin, call the register() method in your plugin’s onEnable() method.

```java
@Override
public void onEnable() {
    new MyFirstCommand().register(this, "hello");
}
```

Make sure the command is defined in your plugin.yml:

```yaml
commands:
  hello:
    description: Root hello command
```

# 📂 Project Structure Overview

Here's how a minimal project might be structured:

```
src/
└── my/plugin/
    ├── MyPlugin.java
    └── command/
        └── MyFirstCommand.java
```
# 🧩 How It Works
- CommanderCommand: Your entry point. Register and define your command tree here.
- CommandGroupNode: A command group or “folder” that holds subcommands.
- ExecutorNode: The base class for all nodes. You usually won’t use this directly.
- register(): Binds your command to Bukkit’s system and connects executors and tab completers.

# 🧪 Example Output

Once registered, a command like /hello with no arguments will return:
```
Missing subcommand. Try /hello help
```
That’s because CommandGroupNode expects subcommands — we’ll add those in the Command Structure section next.
