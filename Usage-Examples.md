# Usage Examples for Taulukko Messages

Welcome to the 'Usage Examples' section of the Taulukko Messages Wiki. This page provides practical examples to help you get started with Taulukko Messages, demonstrating how to initialize a server, publish messages, and set up subscribers.

# Initializing the Server

To begin using Taulukko Messages, you first need to initialize the server. Below are examples demonstrating how to create and open a messaging server with different configurations.

## Example 1: Minimal Configuration

You can initialize the server with minimal configuration, which will set up the server with default settings:

```javascript
import { Server } from 'taulukko-messages';

async function initServerMinimalConfig() {
  const server = Server.create();
  await server.open();
  return server;
}

// Usage
initServerMinimalConfig().then(server => {
  console.log('Server is running with minimal configuration');
});
```

In this minimal configuration example, the server is created with default settings, including a default port number (7777).

## Example 2: Specifying the Port

You can also specify the port number for the server:

```javascript
import { Server } from 'taulukko-messages';

async function initServerWithPort() {
  const server = Server.create({
    port: 7777 // Specify the port number
  });
  await server.open();
  return server;
}

// Usage
initServerWithPort().then(server => {
  console.log('Server is running on port', server.data().port);
});
```

In this example, the server is explicitly set to start on port `7777`.

## Example 3: Using a Custom Provider

For more advanced configurations, you can initialize the server with a custom provider, such as integrating with an external messaging service:

```javascript
import { Server, CustomProvider } from 'taulukko-messages';

async function initServerWithProvider() {
  const server = Server.create({
    provider: new CustomProvider({ /* provider-specific options */ })
  });
  await server.open();
  return server;
}

// Usage
initServerWithProvider().then(server => {
  console.log('Server is running with a custom provider');
});
```

In this example, `CustomProvider` is a placeholder for your actual provider implementation. The server is initialized with this custom provider, which allows you to integrate with different messaging infrastructures as per your project requirements.

# Publishing Messages

Once the server is set up, you can publish messages to various topics. Below are examples demonstrating different configurations for creating a publisher and sending messages.

## Example 1: Minimal Configuration with a Single Topic

You can initialize a publisher with minimal configuration, specifying only a single topic:

```javascript
import { Publisher } from 'taulukko-messages';

async function publishMinimalMessage() {
  const publisher = Publisher.create({
    topics: ["topic.simpleMessage"] // Only specify the topic
  });

  await publisher.open();
  await publisher.send("Simple message");
  await publisher.close();
}

// Usage
publishMinimalMessage();
```

In this minimal configuration example, the publisher sends a message to the "topic.simpleMessage" topic with default server settings. The default host is localhost and the default port is 7777.

## Example 2: Specifying Server Port and Multiple Topics

You can specify the server port and multiple topics:

```javascript
import { Publisher } from 'taulukko-messages';

async function publishToMultipleTopics() {
  const publisher = Publisher.create({
    server: "taulukko://myserver.com:7778", // Server URL with specified port
    topics: ["topic.first", "topic.second"] // Multiple topics
  });

  await publisher.open();
  await publisher.send("Hello World");
  await publisher.send("Another message");
  await publisher.close();
}

// Usage
publishToMultipleTopics();
```

This example demonstrates sending messages to two different topics on a server running on port `7777`.

## Example 3: Using a Custom Provider

For advanced use cases, initialize the publisher with a custom provider:

```javascript
import { Publisher, CustomPublisherProvider } from 'taulukko-messages';

async function publishWithCustomProvider() {
  const publisher = Publisher.create({
    topics: ["topic.advanced"],
    provider: new CustomPublisherProvider({ /* provider-specific options */ })
  });

  await publisher.open();
  await publisher.send("topic.advanced","Advanced message");
  await publisher.close();
}

// Usage
publishWithCustomProvider();
```

In this example, `CustomPublisherProvider` is a placeholder for your actual provider implementation. The publisher is initialized with this custom provider, which allows you to integrate with different messaging infrastructures as per your project requirements.
 

# Subscribing to Topics

To receive messages, you need to set up a subscriber for one or more topics. Below are examples showing different configurations for creating a subscriber to handle incoming messages.

## Example 1: Minimal Configuration with a Single Topic

Here's how to create a subscriber with minimal configuration, specifying only one topic:

```javascript
import { Subscriber, Message } from 'taulukko-messages';

async function subscribeToSingleTopic() {
  const subscriber = Subscriber.create({
    topics: ["topic.simpleMessage"], // Specify only the topic you want listen
  });

  await subscriber.open();
  subscriber.on((message:Message)=>{
     console.log(`Received message on ${message.topic}: ${message.data}`);
  });
  // The subscription remains open to listen for messages
  // ...
  await subscriber.close();
}

// Usage
subscribeToSingleTopic();
```

In this example, the subscriber listens to the "topic.simpleMessage" topic and logs any received messages. The default host is localhost, and default port is 7777.

## Example 2: Specifying Server Port and Domain

You can specify both the server port and domain for the subscriber:

```javascript
import { Subscriber, Message } from 'taulukko-messages';

async function subscribeWithServerDetails() {
  const subscriber = Subscriber.create({
    server: "taulukko://myserver.com:7778", // Specify server URL and port
    topics: ["topic.specificTopic"],
    handler: (message: Message) => {
      console.log(`Received message on ${message.topic}: ${message.data}`);
    }
  });

  await subscriber.open();
  // The subscription remains open to listen for messages
  // ...
  await subscriber.close();
}

// Usage
subscribeWithServerDetails();
```

This example demonstrates subscribing to a topic on a specific server URL and port.

## Example 3: Subscribing to Multiple Topics with a Custom Provider

For more advanced use cases, you can subscribe to multiple topics using a custom provider:

```javascript
import { Subscriber, Message, CustomSubscriberProvider } from 'taulukko-messages';

async function subscribeWithCustomProvider() {
  const subscriber = Subscriber.create({
    topics: ["topic.one", "topic.two"],
    provider: new CustomSubscriberProvider({ /* provider-specific options */ }),
    handler: (message: Message) => {
      console.log(`Received message on ${message.topic}: ${message.data}`);
    }
  });

  await subscriber.open();
  // The subscription remains open to listen for messages on multiple topics
  // ...
  await subscriber.close();
}

// Usage
subscribeWithCustomProvider();
```

In this advanced example, `CustomSubscriberProvider` is a placeholder for your actual provider implementation. The subscriber is initialized to listen to multiple topics using this custom provider, which allows you to integrate with different messaging infrastructures as per your project requirements.

# Log Configurations

## Changing the Log Level

To customize the verbosity of the logging output in Taulukko Messages, you can adjust the log level through the logLevel parameter. This allows you to control the amount and type of information you receive in your logs, which can be crucial for debugging and monitoring your messaging system.

Here's how you can set the log level:

 
```javascript

import { globalConfiguration, LogLevel } from "taulukko-messages';

...
globalConfiguration.log.level =  LogLevel.DEBUG;
...
  
```
 
### Log Levels

Taulukko Messages supports several log levels, allowing you to control the detail of logging information. The log levels follow the protocol RFC5424 https://datatracker.ietf.org/doc/html/rfc5424#autoid-67 . The levels, in order of severity, are:

 * DEBUG=7, Highly detailed traces for thorough diagnostics.
 * INFO=6, General operational messages that provide a summary and highlight progress.
 * NOTICE=5, Operational messages need be attention.
 * WARNING=4, Possible error messages, could indicate failures in specific operations.
 * ERROR=3, Error messages that indicate failures in specific operations.
 * CRITICAL=2, Critical issues that require immediate attention.
 * ALERT=1, The system can be stopped any moment.
 * EMERGENCY=0, The system stopped
 
Notes: 
* Higher numeric values represent more detailed logging information.
* The log level is global for all API

Developper Notes:
* Can be confuse separate what is more critical by the log level name (a warning or alert for example), so we recommend use the numbers, lesser numbers are more critical.

This feature is particularly useful in scenarios where you need more detailed logs for troubleshooting or less verbosity for production environments.

### Log Pattern
The default pattern for the log header is `"YYYY-MM-DD HH:mm:ss.SSS [LOGLEVEL] - "`, so a typical log line would be:

`2024-03-10 10:30:52.089 INFO - Publisher open`

To change the pattern, you can modify the `globalConfiguration`:

```javascript
globalConfiguration.log.pattern = "DDMMYYYYHHmmssSSSS [LOGLEVEL]";
```

The message always comes at the end, and there's no need to include it in the pattern.

Below are the supported tokens:

- **Year**: `YYYY` (4 digits), `YY` (2 digits)
- **Month**: `MM` (month with 2 digits)
- **Day**: `DD` (day of the month with 2 digits)
- **Hour**: `HH` (24-hour format), `hh` (12-hour format)
- **Minute**: `mm` (minutes with 2 digits)
- **Second**: `ss` (seconds with 2 digits)
- **Fractional Second**: `S` (tenths of a second), `SS` (hundredths of a second), `SSS` (milliseconds), up to `SSSSSS` (microseconds)
- **AM/PM**: `A` (uppercase), `a` (lowercase)

Note: Ensure that the pattern string in `globalConfiguration.log.pattern` is correctly formatted to match the desired output. 

Certainly! Here's the improved and corrected English version, formatted in Markdown:

### ShowInConsole

Another useful configuration is:

```javascript
globalConfiguration.log.showInConsole = true;
```

The default value is `false`, but when set to `true`, all logs will also appear in the standard output.

Note: If file output is not configured or is disallowed (e.g., website log), all output will be directed to the standard output. Remember to set `showInConsole` according to your logging requirements.


# Conclusion

These examples provide a basic overview of how to use Taulukko Messages for server initialization, message publishing, and subscribing to topics. For more advanced usage and customization, please refer to our [Documentation](https://github.com/Taulukko/taulukko-messages/wiki/Documentation).

Feel free to experiment with different configurations and setups to best suit your application's needs.