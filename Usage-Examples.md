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

## Publishing Messages

Once the server is set up, you can publish messages to various topics. Here's how to create a publisher and send messages:

```javascript
import { Publisher } from 'taulukko-messages';

async function publishMessage() {
  const publisher = Publisher.create({
    server: "taulukko://localhost:7777", // Server URL
    topics: ["topic.helloWorld"] // Topics to publish
  });

  await publisher.open();
  await publisher.send("Hello World");
  await publisher.close();
}

// Usage
publishMessage();
```

This example shows how to send a "Hello World" message to the "topic.helloWorld" topic.

## Subscribing to Topics

To receive messages, set up a subscriber for one or more topics. Here's an example of how to subscribe to a topic and handle incoming messages:

```javascript
import { Subscriber, Message } from 'taulukko-messages';

async function subscribeToTopic() {
  const subscriber = Subscriber.create({
    server: "taulukko://localhost:7777", // Server URL
    topics: ["topic.helloWorld"], // Topics to subscribe
    handler: (message: Message) => {
      console.log(`Received message on ${message.topic}: ${message.data}`);
    }
  });

  await subscriber.open();
  // Keep the subscription open to listen for messages
  // ...
  await subscriber.close();
}

// Usage
subscribeToTopic();
```

In this example, the subscriber listens to the "topic.helloWorld" topic and logs any received messages to the console.

## Conclusion

These examples provide a basic overview of how to use Taulukko Messages for server initialization, message publishing, and subscribing to topics. For more advanced usage and customization, please refer to our [Documentation](https://github.com/Taulukko/taulukko-messages/wiki/Documentation).

Feel free to experiment with different configurations and setups to best suit your application's needs.