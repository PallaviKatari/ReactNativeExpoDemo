MyLoginDemo
A simple React Native Expo demo project with a logo and login screen, based on the Expo tabs template.
Folder Structure

npx create-expo-app MyLoginDemo
cd MyLoginDemo
npm start

MyLoginDemo/
├─ app/
│  ├─ tabs/
│  │  └─ index.tsx       # Main entry screen of the tabs template (replaced with LoginScreen)
│  └─ ...                # Other app router folders/screens if present
├─ assets/               # Images, fonts, and static assets
├─ node_modules/         # Installed npm dependencies
├─ app.json              # Expo configuration
├─ package.json          # Project dependencies and scripts
└─ tsconfig.json         # TypeScript configuration

Explanation:

app/ – Main folder for screens and routes in Expo’s new App Router system. Each folder inside corresponds to a route.
tabs/ – By default, the tabs template creates a bottom tab navigator. index.tsx is the main screen for the first tab.
assets/ – Store static files like images or fonts.
app.json – Configures your Expo app (name, slug, entry point, platforms).
package.json – Lists dependencies and npm scripts.
tsconfig.json – TypeScript configuration for type checking.

Steps to Replace the Tab Screen with a Login Screen
Open tabs/index.tsx
This is the default screen in the tabs template.
Replace its content with the login screen code:

import React, { useState } from 'react';
import { View, TextInput, Button, Image, StyleSheet, Alert } from 'react-native';

export default function LoginScreen() {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');

  const handleLogin = () => {
    Alert.alert('Login Info', `Username: ${username}\nPassword: ${password}`);
  };

  return (
    <View style={styles.container}>
      <Image
        source={{ uri: 'https://reactnative.dev/img/tiny_logo.png' }}
        style={styles.logo}
      />
      <TextInput
        style={styles.input}
        placeholder="Username"
        value={username}
        onChangeText={setUsername}
      />
      <TextInput
        style={styles.input}
        placeholder="Password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />
      <Button title="Login" onPress={handleLogin} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
    backgroundColor: '#f2f2f2',
  },
  logo: {
    width: 100,
    height: 100,
    marginBottom: 40,
  },
  input: {
    width: '100%',
    height: 50,
    borderColor: '#ccc',
    borderWidth: 1,
    marginBottom: 20,
    paddingHorizontal: 15,
    borderRadius: 10,
    backgroundColor: '#fff',
  },
});

Save the file.

Start the project:

npm install        # Install dependencies if not done yet
npm start          # Start Expo development server

Open in Expo Go on your mobile device or in the web simulator.

You will see the login screen with a logo, username/password inputs, and a login button.

Notes:

In the original tabs template, tabs/index.tsx is part of a bottom tab navigator. Replacing it with a login screen removes the tab UI, which is fine for a demo.
If you want to navigate to the tab navigator after login, you can wrap the login screen in a stack navigator and push to the tabs screen upon successful login.

You can replace the logo URL with your own asset in assets/ if needed:

<Image source={require('../../assets/logo.png')} style={styles.logo} />
