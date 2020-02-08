# How Telegram bots work

When users send messages, there are several different types of messages a bot can receive
1. Normal text
2. Commands
3. Inline

The frontend of the bot is encapsulated by the **Updator** class. You can then create a **Dispatcher** class from it which receives updates and dispatches them to handlers. Handler classes are the main tools used to add functionalities in the form of replies, which use callback functions to define the responses.  

### 1.1 Using Handlers
As mentioned above, we use Handler classes to define our responses.
```python
start_handler = CommandHandler('start', start)
caps_handler = CommandHandler('caps', caps)
echo_handler = MessageHandler(Filters.text, echo)
inline_caps_handler = InlineQueryHandler(inline_caps)
unknown_handler = MessageHandler(Filters.command, unknown)
```
The first argument contains the string that triggers the handler e.g. /start and the latter is the callback function e.g. def start(update, context). These handlers are then added to the dispatcher to get called when an update is received.
```python
dispatcher.add_handler(start_handler)
dispatcher.add_handler(caps_handler)
dispatcher.add_handler(echo_handler)
dispatcher.add_handler(inline_caps_handler)
# must be added last, else all commands will trigger this handler
dispatcher.add_handler(unknown_handler)
```

### 1.2 Callback functions
