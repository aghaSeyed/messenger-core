# Messenger

> When it comes to code that works without the internet, I always have a bad feeling.
>
> This one is no exception. It needs a server.

A simple client-server messaging application built with PHP and JavaScript. The project explores basic message exchange between users and a deliberately simple character-shifting algorithm inspired by the Caesar cipher.

## Repositories

The project consists of two separate repositories:

- **[messenger-core](https://github.com/aghaSeyed/messenger-core)** — Backend application responsible for handling messaging requests.
- **[messenger-ui](https://github.com/aghaSeyed/messenger-ui)** — Frontend application providing the messaging interface.

## Architecture

The application follows a client-server architecture:

1. The user writes a message in the frontend.
2. The frontend applies the character-shifting algorithm using a numeric key.
3. The resulting encoded message is sent to the backend.
4. The backend handles the messaging request and message retrieval.
5. The frontend decodes received messages using the corresponding key.
6. The original message is displayed to the user.

## Message Encoding

The project uses a Caesar-inspired character-shifting algorithm.

Rather than implementing the traditional Caesar cipher with alphabetic rotation, it shifts character codes by a specified numeric value.

This is a simple reversible transformation:

- Encoding: character code + shift value.
- Decoding: character code - shift value.

**Important:** This is character encoding, not cryptographic encryption. It provides no meaningful confidentiality or protection against message interception.

## Technology Stack

**Backend**
- PHP
- FastRoute
- Ramsey UUID
- OpenSSL extension

**Frontend**
- JavaScript
- jQuery
- UIKit

## Security Disclaimer

This project is experimental and educational.

The character-shifting algorithm is not secure encryption. It should not be used for sensitive information or real-world secure communication.

For actual secure messaging, use established cryptographic protocols, authenticated encryption, and secure key management.

## Motivation

A small experiment in building a messaging application, separating frontend and backend responsibilities, and playing around with basic encoding algorithms.

No promises of military-grade security
