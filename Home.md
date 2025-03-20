# Welcome to Taulukko Messages Wiki

## Overview

Welcome to the Taulukko Messages Wiki page! This page serves as the first step in understanding and utilizing Taulukko Messages, a lightweight, efficient, and embedded JavaScript messaging library. Taulukko Messages facilitates seamless communication between servers and components using a publish/subscribe model, making it an ideal choice for applications in need of a reliable messaging system.

### Key Features

- **Ease of Configuration**: Taulukko Messages simplifies the process of setting up message servers. A straightforward set of options allows for quick and hassle-free configuration.
- **Flexible Publishing and Subscription**: The library supports sending messages to multiple topics. Subscribing to these topics to receive updates is just as easy.
- **Efficient Message Handling**: Taulukko Messages comes equipped with an intuitive message handler system, ensuring that dealing with incoming messages is both efficient and straightforward.
- **High Performance**: With a design focused on handling high volumes of messages with minimal latency, Taulukko Messages is both robust and fast.

### Project Goals

Taulukko Messages was developed with specific goals in mind:
- To provide a simple yet effective way to learn about and implement messaging systems.
- To offer a solution that is easy to integrate and ideal for embedded systems.
- To cater to small-scale projects, eliminating unnecessary complexities.
- To efficiently support the handling of thousands of messages per second.

### Project Limitations

While Taulukko Messages is versatile, it's important for now to note its limitations:
- The library does not support multi-server architectures.
- The server need be runned into a node server. For security reasons isn't possible run into a browser. But Publisher and Subscriber run in both sides.
- It lacks data persistence capabilities; data is lost if the server shuts down.
- Taulukko Messages is designed for vertical scaling and is most effective in projects with a single server and a consistent, manageable client base.

## Getting Started

### Installation

Taulukko Messages can be easily installed via NPM, for server and client:

```bash
npm install taulukko-messages
```
For client only (browser enviroment):

```bash
npm install taulukko-messages-client
```

or

`<script
  src="https://cdn.jsdelivr.net/npm/taulukko-messages-client@0.1.41/dist/bundle/taulukko-messages-client.js"></script>`

### Basic Usage

#### Server Initialization

```javascript
import { Server } from 'taulukko-messages';

async function initServer() {
  const server = Server.create();
  await server.open();
  return server;
}
```

#### Publishing and Subscribing

```javascript
import { Publisher, Subscriber, Message } from 'taulukko-messages';

// Publishing

async function publishMinimalMessage() {
  const publisher = Publisher.create({
    topics: ["topic.simpleMessage"] // Only specify the topic
  });

  await publisher.open();
  await publisher.send("Simple message");
  await publisher.close();
}

// Subscribing
async function subscribeToSingleTopic() {
  const subscriber = Subscriber.create({
    topics: ["topic.simpleMessage"] // Specify only the topic
  });

  await subscriber.open();
  // The subscription remains open to listen for messages
  
  subscriber.on((message:Message)=>{
     console.log(`Received message on ${message.topic}: ${message.data}`);
  });
   
  await subscriber.close();
}

```

For more detailed examples and usage, please refer to the [Usage Examples section](https://github.com/Taulukko/taulukko-messages/wiki/Usage-Examples).


## Examples
* Backend using node [source backend.zip](https://github.com/gandb/templates/releases/download/V0.0.3/backend.zip)
* Frontend Javascript Vanilla [source front-end-vanilla.zip](https://github.com/gandb/templates/releases/latest/download/front-end-vanilla.zip)
* Frontend VyeJS [source front-end-vue.zip](https://github.com/gandb/templates/releases/latest/download/front-end-vue.zip)
* Frontend Angular [source front-end-angular.zip](https://github.com/gandb/templates/releases/latest/download/front-end-angular.zip)


## Contributing

As an open-source project, Taulukko Messages thrives on the invaluable contributions of our community. Your expertise and insights can significantly aid in the project's continued growth and enhancement. We warmly invite you to join our collaborative efforts. To get started, simply fork the repository, implement your changes, and submit a Pull Request. For detailed guidelines and more ways to contribute, please visit our '[Taulukko Messages ‐ Developer's Guide](https://github.com/Taulukko/taulukko-messages/wiki/Taulukko-Messages-%E2%80%90-Developer's-Guide)' page. Your participation and contributions are highly appreciated!

## License

Taulukko Messages is licensed under the Creative Commons MIT License. For more information, see the [LICENSE](https://github.com/Taulukko/taulukko-messages/blob/main/LICENSE) file.

---

For additional queries and information, visit the [GitHub Repository](https://github.com/Taulukko/taulukko-messages).