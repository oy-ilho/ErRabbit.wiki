#Scenario description

it is really common to use System.out.* to print logs and console data or even the usage of common language methods like Throwable.printStackTrace() during try/catch -> exception, which writes the stack trace to System.err PrintStream. 

Once ErRabbit is integrated to ready Lo4j outputs, we are offering an approach to make the integration with your codebase as soft as possible.

#Solution

We figured out a solution creating a wrapper class and calling it on application startup. It will redirect all calls from System PrintStream to SystemToLog4jWrapper.

***

## Steps

**1. Create an OutputStream implementation**

```java
import java.io.IOException;
import java.io.OutputStream;

import org.apache.log4j.Level;
import org.apache.log4j.Logger;

public class LoggerStream extends OutputStream {

    private final Logger logger;
    private final Level logLevel;
    private final OutputStream outputStream;

    public LoggerStream(Logger logger, Level logLevel, OutputStream outputStream) {

        super();
        this.logger = logger;
        this.logLevel = logLevel;
        this.outputStream = outputStream;
    }

    @Override
    public void write(byte[] b) throws IOException {

        outputStream.write(b);
        String string = new String(b);
        if (!string.trim().isEmpty())
            logger.log(logLevel, string);
    }

    @Override
    public void write(byte[] b, int off, int len) throws IOException {

        outputStream.write(b, off, len);
        String string = new String(b, off, len);
        if (!string.trim().isEmpty())
            logger.log(logLevel, string);
    }

    @Override
    public void write(int b) throws IOException {

        outputStream.write(b);
        String string = String.valueOf((char) b);
        if (!string.trim().isEmpty())
            logger.log(logLevel, string);
    }
}
```

**2. Set System.out.* methods to use the LoggerStream implementation**
```java
import java.io.PrintStream;

import org.apache.log4j.Level;
import org.apache.log4j.Logger;

public class SystemToLog4jWrapper {

    public static void setOut() {
        System.setOut(new PrintStream(new LoggerStream(Logger.getLogger("out"), Level.INFO, System.out)));
    }

    public static void setErr() {
        System.setErr(new PrintStream(new LoggerStream(Logger.getLogger("err"), Level.ERROR, System.err)));
    }

}

```

**3 - Init the wrapper during application startup** [1]
```java
public void contextInitialized(ServletContextEvent evt) {
      // .... 
      SystemToLog4jWrapper.setOut();
      SystemToLog4jWrapper.setErr();
     // .... other methods
}
```

* [1] This example is calling the Wrapper methods inside ServletContextListener.contextInitialized because it is a servlet web application. You can make a similar approach with frameworks like Google Guice, Spring MVC or Spring boot. Just find where your context initializes and load the wrappers out there. 

That's all.

****
Feel free to open an issue and point this article If you have a related question.

**Regards,**

**ErRabbit Team**

Written by @Mauricio Carvalho https://github.com/maurcarvalho)