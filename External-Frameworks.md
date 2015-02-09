# easylogging
easylogging is a c++ logging framework we use in our code. It is initialized just once by a makro (INITIALIZE_EASYLOGGINGPP) in kinjo.cpp. To log events in the project you have to include `<easylogging/easylogging++.h>` and then write something like
`LOG(INFO) << "log message";`
This example would use the default logger. To specify another one, you can create it with
	`el::Logger* anotherLogger = el::Loggers::getLogger("nameOfLogger");`
and use it with
	`anotherLogger->info("log message");`
or
	`CLOG(INFO, "nameOfLogger") << "log message 2";`
which does the same.
Further informations you find at their project site [https://github.com/easylogging/easyloggingpp](https://github.com/easylogging/easyloggingpp).