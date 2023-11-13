# Architecture Overview for NezvidaneBot

## Communication Medium
**Telegram Bot API:**  NezvidaneBot is built as a Telegram bot, utilizing the Telegram Bot API for communication. This establishes a chat-based interaction with users through the Telegram platform.

## Bot Framework
**pipbot Framework:** The cutting-edge pipbot framework is the backbone of NezvidaneBot. It provides the foundation for building interactive and dynamic features, enabling the seamless integration of various functionalities.

## User Interaction
**Command-Driven Design:** NezvidaneBot adopts a command-driven architecture, where users trigger specific commands to initiate actions or receive information. This ensures a straightforward and intuitive user experience.

## Data Storage
**Excel Tables:** The database for NezvidaneBot is implemented using Excel tables. These tables store crucial information such as user details, quest data, and virtual currency transactions.

## RESTful Architecture
**REST API:** NezvidaneBot follows a RESTful architecture for communication between the bot and the server. This involves using standard HTTP methods (GET, POST, PUT, DELETE) to perform operations on resources (data stored in Excel tables). In addition to typical CRUD (Create, Read, Update, Delete) operations, the REST API in NezvidaneBot extends its functionality to include the creation of notifications for users.

## Microservices Architecture
**Functionality Modules:** NezvidaneBot is designed with modular functionality, resembling a microservices architecture. Each key feature (Registration, Educational Materials, Daily Quests, Virtual Currency System) operates independently, enhancing scalability and maintainability.

## Personalization Algorithms
**Advanced Algorithms:** The bot utilizes advanced algorithms to analyze participant preferences and skill levels. This data-driven approach powers the customization of educational materials, ensuring personalized content for each camper.

## Real-Time Events
**Event-Driven Approach:** NezvidaneBot leverages an event-driven approach, particularly evident in the unveiling of Daily Quests at midnight. This adds an element of surprise and engagement to the camping experience.


![image](https://github.com/Vangik/crispy-octo-system/assets/80642100/61e89265-fc64-4099-bc7e-696ddd851c25)
