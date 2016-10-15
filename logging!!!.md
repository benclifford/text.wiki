I was irked by people writing messages to the console with ! at the end to signify something unexpected happened. (sometimes, even, `success!` because apparently their code actually working was an unexpected situation)

Don't use ! to specify the severity of a log message.

Use structured log system with info, warn, error style log levels.

make sure important messages, but not unimportant messages, find their way to the appropriate human in timely fashion (log analysis)