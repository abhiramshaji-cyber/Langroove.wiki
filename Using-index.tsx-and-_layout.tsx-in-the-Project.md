This Wiki explains how the `index.tsx` and `_layout.tsx` files are used in a project:

---

## Using `index.tsx` and `_layout.tsx` in the Project

### Introduction
This project follows the structure set up by Expo Router, using the `index.tsx` and `_layout.tsx` files to define the core navigation and layout for the app. These files form the foundational components for the user interface and routing within the project.

This guide will walk you through how these files are used and how to modify them as you continue developing your application.

---

### 1. **`index.tsx`: Setting Up the Main Screen**

The `index.tsx` file defines the default view for the main screen of the application. This file is placed in the `/app` directory and is loaded automatically when the app starts.

#### Code Example
```tsx
import { Text, View } from "react-native";

export default function Index() {
  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
      }}
    >
      <Text>Edit app/index.tsx to edit this screen.</Text>
    </View>
  );
}
```

#### How It Works:
- **View Container**: The `View` component is used to structure the layout of the screen. In this case, it centers all of its content both vertically and horizontally using `justifyContent` and `alignItems`.
  
- **Text Component**: The `Text` component displays a placeholder message: "Edit app/index.tsx to edit this screen." You can customize this text or replace it with any other UI elements.

#### Modifications:
- To customize the main screen, you can edit the code inside `index.tsx`. You can add more components like buttons, images, or additional text here, depending on your app's requirements.
  
- Example of a modified `index.tsx`:
  ```tsx
  import { Text, View, Button } from "react-native";

  export default function Index() {
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
        <Text>Welcome to My App</Text>
        <Button title="Get Started" onPress={() => console.log("Button Pressed")} />
      </View>
    );
  }
  ```

---

### 2. **`_layout.tsx`: Setting Up Navigation Structure**

The `_layout.tsx` file manages the overall layout and navigation flow of the app. It leverages the Expo Router’s `Stack` component to provide stack-based navigation between screens.

#### Code Example
```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" />
    </Stack>
  );
}
```

#### How It Works:
- **Stack Navigation**: The `Stack` component from Expo Router is responsible for managing navigation between different screens in the app. It creates a stack of screens where users can navigate back and forth between them.

- **Screen Definition**: The line `<Stack.Screen name="index" />` defines that the `index.tsx` file (located in `/app/index.tsx`) will be the default screen shown when the app starts.

#### Adding New Screens:
- To add more screens to your app, you can follow the same pattern. Create new files inside the `/app` directory and register them in `_layout.tsx`.
  
- Example of adding a new screen called `Profile`:
  1. Create a new file `/app/profile.tsx`:
     ```tsx
     import { Text, View } from "react-native";

     export default function Profile() {
       return (
         <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
           <Text>This is the Profile Screen</Text>
         </View>
       );
     }
     ```

  2. Update `_layout.tsx` to include the new screen:
     ```tsx
     import { Stack } from "expo-router";

     export default function RootLayout() {
       return (
         <Stack>
           <Stack.Screen name="index" />
           <Stack.Screen name="profile" />
         </Stack>
       );
     }
     ```

#### Managing Navigation:
- With stack navigation, each new screen is added to the top of the stack, allowing users to move back and forth between screens.
- Expo Router makes it easy to add additional routes by simply adding new screens to the stack in `_layout.tsx`.

---

### 3. **Summary: Using the Files Together**

- **`index.tsx`**: This file serves as the entry point of the application and defines the main screen's content. It is the first screen the user sees when launching the app. It’s easy to edit and customize this screen by modifying the `index.tsx` file.
  
- **`_layout.tsx`**: This file handles the navigation and layout of the application using the Expo Router. It defines the stack-based navigation, allowing users to move between different screens. More screens can be added by simply creating new components in the `/app` directory and adding them to the stack in `_layout.tsx`.

By understanding how `index.tsx` and `_layout.tsx` work together, you can easily extend and scale your project, adding more screens and navigation structures as needed.

---

### Further Customizations

- **Screen Styling**: Customize the appearance of your screens by applying styles to `View` components and other UI elements.
  
- **Navigation Options**: You can configure more complex navigation patterns, such as tab-based or drawer-based navigation, by using other components from Expo Router.

Refer to the [Expo Router documentation](https://expo.dev/router) for more advanced navigation setups and examples.

---

By following the structure outlined in this guide, you can build out your app’s UI and navigation flow effectively, using `index.tsx` for the main screen and `_layout.tsx` for navigation management.

---