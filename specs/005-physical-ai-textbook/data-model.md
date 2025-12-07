# Data Model

This document describes the key entities for the Physical AI & Humanoid Robotics Textbook project.

## Textbook

Represents the "Physical AI & Humanoid Robotics" textbook.

- **Attributes**:
    - `id`: Unique identifier for the textbook.
    - `title`: The title of the textbook.
    - `chapters`: A list of chapters in the textbook.

## Chapter

Represents a chapter in the textbook.

- **Attributes**:
    - `id`: Unique identifier for the chapter.
    - `title`: The title of the chapter.
    - `content`: The content of the chapter in Markdown format.

## User

Represents a reader of the textbook.

- **Attributes**:
    - `id`: Unique identifier for the user.
    - `email`: The user's email address.
    - `password`: The user's encrypted password.
    - `profile`: The user's profile, including software and hardware background.

## Chatbot Interaction

Represents an interaction with the RAG chatbot.

- **Attributes**:
    - `id`: Unique identifier for the interaction.
    - `user_id`: The ID of the user who initiated the interaction.
    - `question`: The question asked by the user.
    - `answer`: The answer provided by the chatbot.
    - `timestamp`: The time of the interaction.
