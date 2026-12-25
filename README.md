# MAS Drive Cleaner

Android app that finds duplicate files in your Google Drive and moves the extras to the trash.

- Compares file **content** (MD5 hash from the Drive API), not file names.
- Groups duplicates and shows how much space each group frees.
- Keeps one copy in every group; moves the rest to the Drive trash after you confirm.
- Arabic interface, black and gold.

## Install
Download the APK from the Releases page and install it.

## Sign-in
The app signs in with your Google account and asks for Drive access so it can read the file list and move duplicates to the trash.

## Build
Gradle 8.7, JDK 17, Android SDK 34. Signed with the MAS Trading upload key.
