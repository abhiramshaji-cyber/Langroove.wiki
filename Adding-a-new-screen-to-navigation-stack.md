Here is the formatted content for a GitHub wiki page:

---

### Updating `LoginUI` to Include `onSignUp` and `onForgotPassword`

To integrate the `onSignUp` and `onForgotPassword` functionalities with the router, follow these steps:

#### Step 1: Add `onSignUp` and `onForgotPassword` to the component props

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

Finally, ensure that you pass these props correctly in the `LoginUI` component.

```tsx
export default function LoginUI({ credentials, handleInputChange, handleLogin, onSignUp, onForgotPassword }: LoginUIProps) {
  // Component logic goes here
}
```

---

This will guide other contributors on how to integrate the router functions for sign-up and forgot password pages into the `LoginUI` component.

