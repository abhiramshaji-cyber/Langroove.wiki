### Updating `LoginUI` to Include `onSignUp` and `onForgotPassword`

To integrate the `onSignUp` and `onForgotPassword` functionalities with the router and ensure proper navigation, follow these steps:

#### Step 1: Add `onSignUp` and `onForgotPassword` to the Component Props

In your `LoginUI` component, add the following props that will use the router to navigate to the respective pages.

```tsx
<LoginUI 
  credentials={credentials}
  handleInputChange={handleInputChange}
  handleLogin={handleLogin}
  onSignUp={() => router.push('../SignUp/signup')}
  onForgotPassword={() => router.push('../ForgotPassword/forgotpassword')}
/>
```

This will allow the component to navigate to the sign-up and forgot password pages using `router.push`.

#### Step 2: Update `LoginUIProps` Interface

Next, update the `LoginUIProps` interface to include `onSignUp` and `onForgotPassword` so that these functions can be passed as props.

```ts
interface LoginUIProps {
  credentials: {
    username: string;
    password: string;
  };
  handleInputChange: (field: 'username' | 'password', value: string) => void;
  handleLogin: () => void;
  onSignUp: () => void;
  onForgotPassword: () => void;
}
```

#### Step 3: Pass the Functions in the `LoginUI` Component

Ensure that you pass these props correctly in the `LoginUI` component.

```tsx
export default function LoginUI({ credentials, handleInputChange, handleLogin, onSignUp, onForgotPassword }: LoginUIProps) {
  // Component logic goes here
}
```

#### Step 4: Add Navigation for the Forgot Password Screen

To ensure that the "NewScreen" screen is properly set up in your navigation stack, add the following screen definition in your `Stack.Screen` component:

```tsx
<Stack.Screen
  name="New"
  options={{ title: 'New Screen' }}  // Header is hidden already
/>
```

This ensures that the forgot password screen is registered in the navigation stack and can be accessed when `router.push('../NewScreen/newscreen')` is called.

---

