# You will need:
- A server that hosts your binary files in a predictable manner
- A server that returns the latest (semantic) version of your app
- A way to extract the current version of your application. 
   - We recommend https://pub.dev/packages/package_info_plus or having a `constants.dart` file.


In this example, we will use GitHub as the server that returns the latest release and stores the binaries.

> Updat is not a fully automated update solution for your flutter apps. Updat is not an installer, we recommend you use a DMG for mac, AppImage for Linux, and MSIX for Windows.

# Using the manager

`UpdatWindowManager` is designed to make automatic update handling simple. The update is (by default) automatically downloaded and the user is notified that the update is ready. Then, the user may decide to install or dismiss the update. Even if the update is dismissed the installer will then launch just before the app is closed. This widget is ideal to use with silent installes such as `msi` on Windows as the update will start without user interaction in the bakground.

To use `UpdatWindowManager`simply set it up by placing it in the root of your application, right after `MaterialApp` or `CupertinoApp`.

```dart
UpdatWindowManager(
currentVersion: currentVersion, // In this case we are importing it form a constants file.
getLatestVersion: () async {
   // Github gives us a super useful latest endpoint, and we can use it to get the latest stable release
   final data = await http.get(Uri.parse(
      "https://api.github.com/repos/aguilaair/updat/releases/latest",
   ));

   // Return the tag name, which is always a semantically versioned string.
   return jsonDecode(data.body)["tag_name"];
},
getBinaryUrl: (version) async {
   // Github also gives us a great way to download the binary for a certain release (as long as we use a consistent naming scheme)

   // Make sure that this link includes the platform extension with which to save your binary.
   // If you use https://exapmle.com/latest/macos for instance then you need to create your own file using `getDownloadFileLocation`
   return "https://github.com/aguilaair/updat/releases/download/$version/updat-${Platform.operatingSystem}-$version.$platformExt";
},
appName: "Updat Example", // This is used to name the downloaded files.
getChangelog: (_, __) async {
   // That same latest endpoint gives us access to a markdown-flavored release body. Perfect!
   final data = await http.get(Uri.parse(
      "https://api.github.com/repos/aguilaair/updat/releases/latest",
   ));
   return jsonDecode(data.body)["body"];
}),
```

# Setting up the Widget

Let's start by placing the `Updat` widget wherever you want in your application. I recommend you do this in an the root of your application, either in a stack or in your AppBar.

 ```dart
UpdatWidget(
currentVersion: currentVersion, // In this case we are importing it form a constants file.
getLatestVersion: () async {
   // Github gives us a super useful latest endpoint, and we can use it to get the latest stable release
   final data = await http.get(Uri.parse(
      "https://api.github.com/repos/aguilaair/updat/releases/latest",
   ));

   // Return the tag name, which is always a semantically versioned string.
   return jsonDecode(data.body)["tag_name"];
},
getBinaryUrl: (version) async {
   // Github also gives us a great way to download the binary for a certain release (as long as we use a consistent naming scheme)

   // Make sure that this link includes the platform extension with which to save your binary.
   // If you use https://exapmle.com/latest/macos for instance then you need to create your own file using `getDownloadFileLocation`
   return "https://github.com/aguilaair/updat/releases/download/$version/updat-${Platform.operatingSystem}-$version.$platformExt";
},
appName: "Updat Example", // This is used to name the downloaded files.
getChangelog: (_, __) async {
   // That same latest endpoint gives us access to a markdown-flavored release body. Perfect!
   final data = await http.get(Uri.parse(
      "https://api.github.com/repos/aguilaair/updat/releases/latest",
   ));
   return jsonDecode(data.body)["body"];
}),
```

To get the platform-specific binary we are using this switch, make sure to modify it to fit your installers:

```dart
String get platformExt {
  switch (Platform.operatingSystem) {
    case 'windows':
      {
        return 'msix';
      }

    case 'macos':
      {
        return 'dmg';
      }

    case 'linux':
      {
        return 'AppImage';
      }
    default:
      {
        return 'zip';
      }
  }
}
```

That's it! Once you've set that up and Updat detects a new version it will become visible and your users can update whenever they want!