## Logging abstraction
The technical implementation is done by using a logging abstraction from ﻿Common.Logging﻿ which is available as ﻿NuGet package﻿. This package has to be added to all projects that requirelogging and provides a logging infrastructure that can be used in any area of the applicaiton independently of a concrete logging provider like ﻿﻿log4net﻿.

The logger is wired up by adding the following line to all classes that require logging.

    private static readonly ILog log = LogManager.GetLogger<T>();

* The logger instance should be static so that also static members have access to it and it should be readonly to avoid "accidential misue"
* As you have to specify the type in GetLogger<T> it doesn’t make much sense to have a visibily other than private and it ensures at the same time that we really have the proper type logged
* Don't use LogManager.GetCurrentClassLogger() as it was deprecated in more recent versions of Common.Logging because of the performance penalty incurred when consulting the StackTrace to discover the current class
## Exception handling and logging
An exception is a situation that could not be forseen during development. Stick to the following rules when dealing with exceptions:
* Prevent exceptions from happening by applying due care during programming (i.e. null checking, safe casting, concurrency handling...)
* An exception is either directly handled where it occurs or it is rethrown to preserver the StackTrace
* Handle the exception where it makes most sense.
* Create multiple catches to properly handle different situations i.e. distinguish between a failed database connection and a duplicate primary key.
The relationship between exception handling and error logging should be done as followed:
* If an exception is handled in code there is rarely need to log about it
* Consider using lower log levels for transient errors (i.e. when a database connection is not available)
* Include sufficient metadata in the log message to allow proper tracing
## Metrics
Make a clear distinction between logging and metrics. The latter is used to capture arbitrary named metrics of the application that can later be captured by telemetry systems
