### Updating `NewScreen` to Include `onActionOne` and `onActionTwo`

To integrate the `onActionOne` and `onActionTwo` functionalities with the router and ensure proper navigation, follow these steps:

#### Step 1: Add `onActionOne` and `onActionTwo` to the Component Props

In your `NewScreen` component, add the following props that will use the router to navigate to the respective pages.

```tsx
<NewScreen 
  data={data}
  handleInputChange={handleInputChange}
  handleSubmit={handleSubmit}
  onActionOne={() => router.push('../ActionOnePage')}
  onActionTwo={() => router.push('../ActionTwoPage')}
/>
```

This will allow the component to navigate to the respective pages using `router.push`.

#### Step 2: Update `NewScreenProps` Interface

Next, update the `NewScreenProps` interface to include `onActionOne` and `onActionTwo` so that these functions can be passed as props.

```ts
interface NewScreenProps {
  data: {
    fieldOne: string;
    fieldTwo: string;
  };
  handleInputChange: (field: 'fieldOne' | 'fieldTwo', value: string) => void;
  handleSubmit: () => void;
  onActionOne: () => void;
  onActionTwo: () => void;
}
```

#### Step 3: Pass the Functions in the `NewScreen` Component

Ensure that you pass these props correctly in the `NewScreen` component.

```tsx
export default function NewScreen({ data, handleInputChange, handleSubmit, onActionOne, onActionTwo }: NewScreenProps) {
  // Component logic goes here
}
```

#### Step 4: Add Navigation for the New Screen

To ensure that the screen is properly set up in your navigation stack, add the following screen definition in your `Stack.Screen` component:

```tsx
<Stack.Screen
  name="actionOne"
  options={{ title: 'Action One' }}  // Header is hidden already
/>
```

This ensures that the new screen is registered in the navigation stack and can be accessed when `router.push('../ActionOnePage')` is called.

---

