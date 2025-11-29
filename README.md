# Project 6 - TranslateMe

**Name:** Angelo Milonas  
**University:** Florida Atlantic University  
**Z Number:** Z23483713  
**Date of Submission:** November 29, 2025  
**GitHub Repository:** https://github.com/FAU-Fall2025-iOS-Mobile-App/project-6-aamilonas

---

## 📱 App Description

TranslateMe is a translation application built using **SwiftUI**, **MyMemory REST API**, and **Firebase Firestore**.  
Users can translate text between 15 different languages with a simple, intuitive interface. The app features language selection pickers, a swap button to quickly reverse translation direction, and the ability to save translations to a cloud database for future reference.  
All saved translations can be viewed in a dedicated history screen, where users can delete individual entries or clear their entire translation history.

---

## ✅ Required Features

The following **required** functionality is completed:

- [x] Users open the app to a TranslateMe home page with:
  - [x] A place to enter a word, phrase, or sentence
  - [x] A button to translate
  - [x] Another field that is initially empty (for translation result)
- [x] When users tap translate, the word written in the upper field translates in the lower field
- [x] App can translate from one language to another using MyMemory API
- [x] A history of translations can be stored (on a separate screen)
- [x] The history of translations can be erased (individual or all at once)
- [x] App uses:
  - [x] `@State`
  - [x] `@ObservedObject`
  - [x] `@Published`
- [x] Firestore correctly stores:
  - `originalText`
  - `translatedText`
  - `sourceLanguage`
  - `targetLanguage`
  - `timestamp`
- [x] App uses `NavigationStack`

---

## ⭐ Optional Features

The following **optional** features are implemented:

- [x] Added a variety of choices for languages (15 languages supported):
  - English, Spanish, French, German, Italian, Portuguese, Russian, Japanese, Korean, Chinese, Arabic, Hindi, Dutch, Swedish, Polish
- [x] Language picker dropdowns for source and target languages
- [x] Swap button to quickly reverse source and target languages
- [x] Clean UI with rounded corners, color-coded sections, and polished layout
- [x] User label on main screen:  
  **"Angelo Milonas - Z23483713"**
- [x] Swipe-to-delete for individual translation history entries
- [x] "Clear All" button with confirmation alert to delete entire history
- [x] Empty state view when no translations are saved
- [x] Loading indicators during translation and data fetching
- [x] Error handling with user-friendly alert messages

---

## 🧠 Development Process

### **1. Firebase Setup**
- Created Firebase project in Firebase Console
- Registered iOS app with matching Bundle ID
- Added GoogleService-Info.plist to Xcode project
- Installed Firebase SDK via Swift Package Manager (FirebaseCore, FirebaseFirestore)
- Enabled Firestore database in test mode

### **2. Data Models**
- Created `Translation` model conforming to `Identifiable` and `Codable`
- Used `@DocumentID` for automatic Firestore document ID management
- Created `Language` model for language picker options

### **3. API Integration**
- Implemented `TranslationService` to communicate with MyMemory REST API
- Built URL with proper encoding for text and language pair parameters
- Parsed JSON response using `Codable` models
- Added comprehensive error handling with custom error types

### **4. Firestore Manager**
- Created `FirestoreManager` with `@MainActor` for thread-safe UI updates
- Implemented CRUD operations: save, fetch, delete single, delete all
- Used `@Published` properties for reactive UI updates
- Sorted translations by timestamp (newest first)

### **5. UI & User Experience**
- Designed main translation screen with language pickers and swap functionality
- Created separate history view with swipe-to-delete and clear all options
- Added loading indicators and empty state views
- Implemented polished styling with consistent spacing and colors

---

## 🎥 Video Walkthrough

<img src="Project6.GIF" width="400" alt="TranslateMe App Demo">

Demo includes:
- Entering text to translate
- Selecting source and target languages
- Translating text using MyMemory API
- Swapping languages
- Saving translations to Firestore
- Viewing saved translation history
- Deleting individual translations
- Clearing all translation history

---

## 🛠 Technologies Used

- Swift 5.9
- SwiftUI
- Firebase Firestore
- MyMemory REST API
- MVVM-inspired architecture
- URLSession + async/await
- Codable / JSONDecoder
- Observable & Published properties

---

## 🧾 License

```
Copyright 2025 Angelo Milonas

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at:

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
