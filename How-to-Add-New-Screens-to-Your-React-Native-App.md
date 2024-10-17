This guide provides simple and straightforward steps to add new screens to your React Native app using React Navigation. Follow these instructions to integrate new screens like `ChatScreen`, `FriendListScreen`, and `ProfileScreen` into your app.

---

## Steps to Add a New Screen

### 1. Create the Screen Component

First, create a new file for your screen component in your project directory.

**Example:** To create `ChatScreen`:

```tsx
// ChatScreen.tsx

import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

const ChatScreen: React.FC = () => {
  return (
    <View style={styles.container}>
      <Text>This is the Chat Screen</Text>
    </View>
  );
};

export default ChatScreen;

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
});
```

Repeat this step for each new screen you want to add (`FriendListScreen`, `ProfileScreen`, etc.).

---

### 2. Import the Screen into `App.tsx`

Open your `App.tsx` file and import the new screen components:

```tsx
// App.tsx

import ChatScreen from './ChatScreen';
import FriendListScreen from './FriendListScreen';
import ProfileScreen from './ProfileScreen';
```

---


---

By following these simple steps, you can easily add new screens to your React Native app and integrate them into your navigation flow.

---