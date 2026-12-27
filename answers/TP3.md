# TP3 - Answers

## Question 1
The versions installed in `package.json` are:

- `expo-image-picker`: `~58.0.10`
- `expo-location`: `~58.0.24`
- `@react-native-async-storage/async-storage`: `2.2.0`

For the bonus I also installed `expo-file-system`: `~58.0.18`.

## Question 2
Without the `if (loaded)` check, the second `useEffect` would run on the very first render, when `items` is still the empty array `[]`. It would immediately save `"[]"` into AsyncStorage, before `AsyncStorage.getItem` has finished reading the saved list. So the saved items would be overwritten by an empty list and would disappear the next time the app opens.

## Question 3
`result.canceled` is `true` when you close the gallery without choosing a photo (and `result.assets` is `null`). The `if (!result.canceled)` block is skipped, so `photoUri` stays as it was.

## Question 4
The camera belongs to the phone's hardware and the app opens it directly to take a picture, so Android requires the app to ask for the CAMERA permission first (`ImagePicker.requestCameraPermissionsAsync()`). The gallery picker is a system screen: it already has the right to read the gallery, and it only gives the app the single picture the user picked, so the app itself does not need a permission.

## Question 5
The button showed: `📍 48.85660, 2.35220`

The first number, `48.85660`, is the latitude and the second number, `2.35220`, is the longitude. In `add.tsx` the text is built as `${coords.latitude.toFixed(5)}, ${coords.longitude.toFixed(5)}`, so latitude comes first.

## Question 6
The share sheet offers: Quick Share, Chrome, Gemini (Add to Chat) and Google Drive (listed twice, one for Copy to clipboard and one for Drive). The shared text is: `Found on campus: Museum ticket (Louvre)`.

An item saved without a location shows no map link because the "Open the exact spot in Maps" button is only rendered when `item.latitude !== undefined && item.longitude !== undefined`. An item saved without pressing "Use my location" has no `latitude` or `longitude`, so the link is skipped.

## Question 7
After denying the location permission, the app does not crash: it shows an alert saying `Location access was refused.` with an OK button, and the form stays as it was (no coordinates are added).

The lines of `add.tsx` that handle this are in `useMyLocation`:

```ts
const { status } = await Location.requestForegroundPermissionsAsync();
if (status !== 'granted') {
  Alert.alert('Location access was refused.');
  return;
}
```

The `return` stops the function before `Location.getCurrentPositionAsync({})`, so no position is requested when the permission is refused. I restored the permission in the emulator afterwards.

## Final questions

### 1. What is the difference between npx expo install and npm install?
`npx expo install` picks the version of the library that matches the Expo SDK version of the project (the versions Expo knows to work together with the installed `expo` and React Native), and it still downloads the package with npm underneath. `npm install <package>` installs the latest version from npm, which can be newer than what the SDK supports and cause version warnings or a native module that does not match.

### 2. Why does the app ask for a permission before using the camera or the location?
The camera and the location are private things of the user (photos, where the person is). Android and iOS require the app to ask the user for permission at runtime, so an app cannot secretly take photos or track the location without the user agreeing.

### 3. Name two things the app can do that a website on the same phone could not do as easily.
- Open the phone's own camera to take a picture of the item (and use the native gallery picker to choose one).
- Open the Google Maps app on the exact position where the item was found.
- Also open the phone's native share sheet to send the item to any app installed on the phone (WhatsApp, Drive, email, etc.).

## Bonus
Photos from the gallery and the camera are temporary files. I installed `expo-file-system` and in `add.tsx` the `keepPhoto` function creates a `photos/` folder in `FileSystem.documentDirectory` and copies each picked or taken photo there with `copyAsync`/`makeDirectoryAsync`. The item then saves the address of that copy instead of the temporary file, so the photo is kept in the app's own folder even if the system clears its cache. The photos were still there after closing and reopening the app.
