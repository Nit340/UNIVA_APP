# Running Guide for ThingsBoard Mobile Application

This guide explains how to install dependencies, run code generation, and start the application using either **FVM (Flutter Version Management)** or **Normal Flutter**.

---

## Option 1: Running with FVM (Recommended)

Since the project specifies a target Flutter version (`3.29.0`) in `.fvmrc` to prevent dependency conflicts (e.g., the `intl` package version constraints), using FVM is the recommended approach.

### 1. Install & Setup FVM
Run the following command to install FVM globally on your system:
```powershell
dart pub global activate fvm
```

Install the specific Flutter version for the project (reads `.fvmrc` automatically):
```powershell
C:\Users\LENOVO\AppData\Local\Pub\Cache\bin\fvm install
```
*(Tip: Add `C:\Users\LENOVO\AppData\Local\Pub\Cache\bin` to your Windows **Path** environment variable so you can use `fvm` instead of the full path).*

### 2. Fetch Dependencies
Install the required packages using the FVM-managed Flutter SDK:
```powershell
C:\Users\LENOVO\AppData\Local\Pub\Cache\bin\fvm flutter pub get
```

### 3. Run Code Generation
Run the code generator to build generated files (freezed, JSON serialization, etc.):
```powershell
C:\Users\LENOVO\AppData\Local\Pub\Cache\bin\fvm flutter pub run build_runner build --delete-conflicting-outputs
```

### 4. Run the Project
To run on your default connected device:
```powershell
C:\Users\LENOVO\AppData\Local\Pub\Cache\bin\fvm flutter run
```

---

## Option 2: Running with Normal Flutter (Global SDK)

If you prefer to run the project using your globally installed Flutter SDK (e.g., version `3.38.9` or higher), you will need to update the project dependencies because the newer SDK requires a newer version of the `intl` package.

### 1. Upgrade Conflicting Dependency Constraints
Run the following command to automatically resolve and upgrade incompatible dependencies to match your global SDK version:
```powershell
flutter pub upgrade --major-versions
```
> [!WARNING]
> This command will upgrade about 180 dependency packages (including major packages like Riverpod and Bloc). This is highly likely to introduce breaking API changes that will require you to manually fix compilation errors in the codebase.

### 2. Fetch Updated Dependencies
Ensure all packages are synchronized:
```powershell
flutter pub get
```

### 3. Run Code Generation
Generate the code files:
```powershell
flutter pub run build_runner build --delete-conflicting-outputs
```

### 4. Run the Project
Start the app:
```powershell
flutter run
```
