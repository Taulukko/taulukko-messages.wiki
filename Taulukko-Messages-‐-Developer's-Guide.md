Welcome to the Taulukko Messages project, an open-source initiative designed to create a embedded messaging system. This page is dedicated to developers who wish to contribute and support this project. Here, you'll find detailed information about key aspects of the project's architecture and how you can get involved.

# Subscriber-Publisher Model with Embedded Server
The Taulukko Messages project utilizes a subscriber-publisher model focused on simplify for the end user, which is fundamental to understanding its messaging framework. 
![server subscriber publisher](https://raw.githubusercontent.com/Taulukko/taulukko-messages/main/doc/diagrams/server-subscriber-publisher.png)

When a new publisher or subscriber connect in the server, an internal process start:
![diagram sequence](https://raw.githubusercontent.com/Taulukko/taulukko-messages/main/doc/diagrams/diagram-sequence-open.jpg)

The same when is closed:
![diagram sequence](https://raw.githubusercontent.com/Taulukko/taulukko-messages/main/doc/diagrams/diagram-sequence-close.jpg)

Each module, or service, in the taulukko-message has your own state machine and use the follow state map:
![state machine process](https://raw.githubusercontent.com/Taulukko/taulukko-messages/main/doc/diagrams/state-machine-process.png)


