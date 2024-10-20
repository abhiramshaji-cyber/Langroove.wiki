chats (collection)
 └── chatId (document)
      ├── participants: ["Zb3U9omAYDRtROylSIb6MlPiZTj2", "ayYFbh8Frccb80et49oTYFNgXj63"]
      ├── isGroupChat: false
      ├── lastMessage: {messageId: "abc123", text: "Hey!", createdAt: timestamp}
      └── messages (subcollection)
           └── messageId (document)
                ├── text: "Hello!"
                ├── senderId: "Zb3U9omAYDRtROylSIb6MlPiZTj2"
                ├── recipientId: "ayYFbh8Frccb80et49oTYFNgXj63"
                ├── createdAt: timestamp
                └── readBy: ["Zb3U9omAYDRtROylSIb6MlPiZTj2"]
