### Structure:

- **`chats` (collection)**  
  - **`chatId` (document)**: Unique chat ID, formed by combining two user IDs (e.g., `Zb3U9omAYDRtROylSIb6MlPiZTj2_ayYFbh8Frccb80et49oTYFNgXj63`).
    - **`messages` (subcollection)**: Contains all messages for this specific chat.
      - **`messageId` (document)**: A unique message.
        - `text`: The content of the message (e.g., `"Hello"`).
        - `sender`: The ID of the user who sent the message (e.g., `"Zb3U9omAYDRtROylSIb6MlPiZTj2"`).
        - `recipient`: The ID of the message recipient (e.g., `"ayYFbh8Frccb80et49oTYFNgXj63"`).
        - `createdAt`: Timestamp of when the message was sent.
