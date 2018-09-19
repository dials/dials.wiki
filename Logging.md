Here are some general comments on Python logging, based on using Graylog for a while, and some observations on how we use logging in DIALS.

### 1) It is better to have longer messages than it is to have multiple messages.
This makes no difference when your logging goes to screen or into a file. Unless you have multiple log messages coming in in parallel. Then their order is not guaranteed and they may overlap. So for thread-safe code do not split up messages. It also makes it difficult to retrospectively find out what was going on. The same holds for when messages are stored on a log server, where there are always many things happening at the same time.
It is perfectly acceptable to put newlines into log messages. Please do not use eg. ```logger.info("")``` to force an empty line. Those messages convey literally no information and waste resources.

### 2) When logging in exception handlers you should always use ```exc_info=True``` or ```logger.exception()```
Again this makes no difference when your logger prints to the console. However when the log information ends up in a more sophisticated place - for example when your code is run within zocalo - adding the ```exc_info=True``` keyword means that I get all the exciting extra information that an exception carries with it. For example a stack trace. Incredibly useful.

```logger.exception(string)``` is simply a shortcut for ```logger.error(string, exc_info=True)```. I find ```exc_info=True``` to be the more useful of the two because most of the time our exceptions are not errors.