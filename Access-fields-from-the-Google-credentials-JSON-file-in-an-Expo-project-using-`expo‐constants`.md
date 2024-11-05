### Step 1: Update `app.json` to Include Credentials Path

In your `app.json` file, add the path to your Google credentials file under the `extra` section:

```json
{
  "expo": {
    "name": "Langroove",
    "slug": "Langroove",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "scheme": "myapp",
    "userInterfaceStyle": "automatic",
    "splash": {
      "image": "./assets/images/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTablet": true
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      }
    },
    "web": {
      "bundler": "metro",
      "favicon": "./assets/images/favicon.png"
    },
    "plugins": [],
    "experiments": {
      "typedRoutes": true
    },
    "extra": {
      "googleCredentialsPath": "./credentials/google-credentials.json"
    }
  }
}
```

### Step 2: Accessing the Credentials in Code

To access and read fields from the credentials file, use the `expo-constants` module to retrieve the file path and the `FileSystem` module to read the file contents.

#### 1. Import `expo-constants` and `expo-file-system`:

```javascript
import Constants from 'expo-constants';
import * as FileSystem from 'expo-file-system';
```

#### 2. Read and Parse the JSON File:

Define an asynchronous function to read and parse the JSON file. Here’s how you can do it:

```javascript
async function loadGoogleCredentials() {
  try {
    const googleCredentialsPath = Constants.manifest.extra.googleCredentialsPath;
    const fileUri = FileSystem.documentDirectory + 'google-credentials.json';

    // Copy the credentials file to the local file system for access
    await FileSystem.copyAsync({
      from: googleCredentialsPath,
      to: fileUri,
    });

    // Read the credentials file
    const credentialsContent = await FileSystem.readAsStringAsync(fileUri);
    const credentials = JSON.parse(credentialsContent);

    // Access specific fields
    const projectId = credentials.project_id;
    const clientEmail = credentials.client_email;
    const privateKey = credentials.private_key;

    console.log("Project ID:", projectId);
    console.log("Client Email:", clientEmail);
    console.log("Private Key:", privateKey);

    return credentials; // return the parsed credentials object if needed

  } catch (error) {
    console.error("Error loading Google credentials:", error);
  }
}
```

### Step 3: Accessing the Credentials Fields in Your App

Once you've loaded the credentials, you can use specific fields within your app. Here’s an example of how to call `loadGoogleCredentials` and use the data:

```javascript
async function initializeTranslationService() {
  const credentials = await loadGoogleCredentials();
  
  if (credentials) {
    const { project_id, client_email, private_key } = credentials;

    // Use these fields for setting up Google API or translation service
    console.log("Google Project ID:", project_id);
    console.log("Service Account Email:", client_email);
  }
}

// Call the initialization function when your app starts
initializeTranslationService();
```

### Summary of Key Steps
- **Define the credentials path** in `app.json` under `extra`.
- **Use `expo-constants`** to retrieve the credentials path and **`expo-file-system`** to read the file.
- **Extract required fields** from the JSON object (like `project_id`, `client_email`, etc.) for use in API requests.

This setup allows you to securely and efficiently access sensitive credentials within an Expo project.