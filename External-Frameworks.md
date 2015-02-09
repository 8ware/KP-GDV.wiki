# easylogging
easylogging is a c++ logging framework we use in our code.<br> 
It is initialized just once by a makro (INITIALIZE_EASYLOGGINGPP) in kinjo.cpp. To log events in the project you have to include <br>
`<easylogging/easylogging++.h>`<br> 
and then write something like
`LOG(INFO) << "log message";`<br>
This example would use the default logger. To specify another one, you can create it with <br>
	`el::Logger* anotherLogger = el::Loggers::getLogger("nameOfLogger");`<br>
and use it with <br>
	`anotherLogger->info("log message");` or <br>
	`CLOG(INFO, "nameOfLogger") << "log message 2";`<br>
(Both lines of code do the same thing) <br>
Further informations you find at their project site [https://github.com/easylogging/easyloggingpp](https://github.com/easylogging/easyloggingpp).