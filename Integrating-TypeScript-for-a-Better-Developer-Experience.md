## **Why TypeScript?**

TypeScript is a superset of JavaScript that introduces static typing. It allows developers to catch errors during development rather than at runtime, which reduces bugs and enhances code maintainability.

### **Advantages of TypeScript over JavaScript**

1. **Type Safety**
   - Detect type-related errors during development, reducing runtime exceptions.
   - Helps avoid common errors, such as passing the wrong data type to functions.

2. **Improved Developer Experience**
   - Offers better IntelliSense support in IDEs for autocompletion, navigation, and documentation.
   - Makes code easier to read and maintain with clear type annotations.

3. **Scalability**
   - Facilitates collaboration by defining strict contracts through interfaces and types.
   - Ideal for large projects like Langroove, ensuring code consistency across the team.

4. **Error Detection**
   - Catches errors during the compilation phase rather than in production.

5. **Enhanced Refactoring**
   - Refactoring is safer and more reliable due to explicit typing.

6. **Ecosystem Integration**
   - Seamlessly integrates with modern tools, such as ESLint, Jest, and Babel.

---

## **How TypeScript is Useful in Langroove**

Langroove, a language-learning app, involves features like real-time chat, translation, and friend management. TypeScript offers:

- **Strong Typing for API Responses**: Define interfaces for Firebase data and third-party APIs like LibreTranslate.
- **Error-Free Translation Logic**: Catch incorrect data types in translation configurations.
- **Reusable Components with Typing**: Create reusable, strongly typed UI components like `ChatBubble` or `ProfileCard`.
- **Scalable Data Models**: Model user data, friend lists, and chat messages with TypeScript interfaces.
- **Improved Maintainability**: Make feature additions smoother by ensuring new logic adheres to defined type contracts.

---

## **Setting Up TypeScript in an Expo App**

Expo is a powerful framework for React Native, and TypeScript enhances its capabilities by ensuring a robust development environment.

### **Step 1: Initialize an Expo Project**

```bash
npx create-expo-app langroove --template
cd langroove
```

### **Step 2: Install TypeScript and Dependencies**

Add TypeScript and related dependencies to your project:

```bash
npm install --save-dev typescript @types/react @types/react-native
```

### **Step 3: Create a `tsconfig.json`**

Run the following command to generate a `tsconfig.json`:

```bash
npx tsc --init
```

Edit the `tsconfig.json` for a React Native project:

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "jsx": "react",
    "strict": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "exclude": ["node_modules", "babel.config.js", "metro.config.js", "jest.config.js"]
}
```


### **Step 4: Define Types and Interfaces**

Create a `types` folder (e.g., `src/types`) to organize your type definitions:

```ts
// src/types/User.ts
export interface User {
  id: string;
  name: string;
  email: string;
  avatarUrl?: string;
}
```

---

## **Example: Real-Time Chat in TypeScript**

Here’s how TypeScript improves Langroove's real-time chat feature.

### **Defining the Message Interface**

```ts
// src/types/Message.ts
export interface Message {
  id: string;
  senderId: string;
  receiverId: string;
  content: string;
  timestamp: number;
  language: string; // e.g., "en", "fr"
}
```

### **Using the Interface in Components**

```tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { Message } from '../types/Message';

interface ChatBubbleProps {
  message: Message;
}

const ChatBubble: React.FC<ChatBubbleProps> = ({ message }) => (
  <View style={styles.container}>
    <Text style={styles.content}>{message.content}</Text>
    <Text style={styles.timestamp}>{new Date(message.timestamp).toLocaleTimeString()}</Text>
  </View>
);

const styles = StyleSheet.create({
  container: {
    padding: 10,
    margin: 5,
    borderRadius: 10,
    backgroundColor: '#f0f0f0',
  },
  content: {
    fontSize: 16,
  },
  timestamp: {
    fontSize: 12,
    color: '#999',
  },
});

export default ChatBubble;
```

---

## **Using TypeScript with Firebase**

Define user types for Firebase Firestore data:

```ts
// src/types/Firebase.ts
export interface FirebaseUser {
  id: string;
  email: string;
  displayName: string;
  photoURL?: string;
  languagePreferences: {
    learning: string[];
    fluent: string[];
  };
}
```

Use these types in your hooks:

```ts
import { useState, useEffect } from 'react';
import { FirebaseUser } from '../types/Firebase';
import { getDoc, doc } from 'firebase/firestore';
import { firestore } from '../firebaseConfig';

export const useUser = (userId: string) => {
  const [user, setUser] = useState<FirebaseUser | null>(null);

  useEffect(() => {
    const fetchUser = async () => {
      const userDoc = await getDoc(doc(firestore, 'users', userId));
      if (userDoc.exists()) {
        setUser(userDoc.data() as FirebaseUser);
      }
    };
    fetchUser();
  }, [userId]);

  return user;
};
```

---

## **Conclusion**

Integrating TypeScript in Langroove offers:

- **Fewer Bugs**: Strong type-checking catches issues early.
- **Better Collaboration**: Clearly defined types ensure consistency across teams.
- **Scalable Codebase**: Interfaces and enums provide reusable structures.
- **Enhanced User Experience**: Debugging and feature implementation become more efficient.

By adopting TypeScript, Langroove ensures a stable, maintainable, and scalable codebase while delivering a high-quality experience for language learners.