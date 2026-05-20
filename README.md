# 🛠️ Namma Kelsa (ನಮ್ಮ ಕೆಲಸ)

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-M3-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Supabase](https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Namma Kelsa** (Kannada for *"Our Work"*) is an Android application built to connect local service workers with customers in nearby communities.

It combines real-time location discovery, role-based profiles, portfolio sharing, and secure authentication so workers and customers can find the best match quickly.

---

## 🚀 What this app does

* Lets customers search for nearby workers such as electricians, plumbers, carpenters, and painters.
* Lets workers create professional profiles with skills, rate information, location, and portfolio images.
* Uses location services and OpenStreetMap to display workers on a map.
* Uses Supabase for authentication, database storage, file uploads, and realtime sync.
* Supports Google Sign-In and stores user sessions locally.

---

## ✨ Main Features

### 👥 Role-Based Access
* Customers and workers choose their role at login.
* Each role sees a tailored experience and navigation flow.

### 🔐 Secure Authentication
* Authentication managed by **Supabase Auth**.
* Google Sign-In support.
* Session persistence via **Jetpack DataStore**.

### 📍 Maps and Location
* Map display using **OSMDroid** and OpenStreetMap.
* Nearby worker discovery based on device location.
* Runtime permission handling with Google Accompanist.

### 🖼️ Worker Portfolio
* Workers can upload portfolio images to **Supabase Storage**.
* Portfolio images display in a responsive gallery.

### 🧭 Modern Android Stack
* UI built with **Jetpack Compose** and **Material 3**.
* Dependency injection with **Dagger Hilt**.
* Asynchronous flows with **Kotlin Coroutines** and **Flow**.
* Networking with **Ktor Client** and **kotlinx.serialization**.

---

## 🏗️ Architecture

This app follows modern Android architecture patterns with a clean separation of concerns:

* **UI layer**: Jetpack Compose composables and navigation.
* **ViewModel layer**: State management and business logic.
* **Repository layer**: Handles Supabase API calls and data persistence.
* **Dependency injection**: Provided through Hilt modules.

---

## 📁 Project Structure

```text
com.example.namma_kelsa
│
├── NammaKelsaApplication.kt  # Hilt Application class
├── MainActivity.kt           # App entry point
│
├── data/                     # Repositories and data models
│   ├── AuthRepository.kt
│   └── Models.kt
│
├── di/                       # Hilt modules and providers
│   ├── SupabaseModule.kt
│   └── StorageModule.kt
│
└── ui/                       # Compose screens and navigation
    ├── MainNavigation.kt
    ├── NavGraph.kt
    ├── Screen.kt
    ├── auth/
    │   ├── LoginScreen.kt
    │   ├── UserTypeScreen.kt
    │   └── AuthViewModel.kt
    ├── customer/
    │   ├── CustomerHomeScreen.kt
    │   ├── CustomerAccountScreen.kt
    │   └── WorkerDetailScreen.kt
    └── splash/
        ├── SplashState.kt
        └── SplashViewModel.kt
```

---

## 🗄️ Supabase Database Schema

The app expects two main tables in Supabase:

### `profiles`

Stores common user data for both customers and workers.

```sql
create table public.profiles (
  id uuid references auth.users not null primary key,
  email text not null,
  full_name text,
  user_type text check (user_type in ('customer', 'worker')),
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

alter table public.profiles enable row level security;

create policy "Allow public read access" on public.profiles
  for select using (true);

create policy "Allow individual updates" on public.profiles
  for update using (auth.uid() = id);
```

### `worker_profiles`

Stores worker-specific metadata and portfolio information.

```sql
create table public.worker_profiles (
  id uuid references public.profiles(id) on delete cascade not null primary key,
  skills text[] not null,
  bio text,
  pricing_rate numeric,
  latitude double precision,
  longitude double precision,
  portfolio_images text[],
  updated_at timestamp with time zone default timezone('utc'::text, now()) not null
);

alter table public.worker_profiles enable row level security;

create policy "Allow public read access on worker profiles" on public.worker_profiles
  for select using (true);

create policy "Allow individual updates on worker profiles" on public.worker_profiles
  for update using (auth.uid() = id);
```

---

## ⚙️ Setup

### Requirements
* Android Studio
* JDK 17
* Android SDK 36

### Steps
1. Open the project in Android Studio.
2. Create a Supabase project.
3. Enable Google Auth in Supabase under `Authentication -> Providers`.
4. Add `google-services.json` to `NammaKelsa/app/`.
5. Add Supabase credentials to `NammaKelsa/app/local.properties`:

```properties
SUPABASE_URL="https://your-project-id.supabase.co"
SUPABASE_ANON_KEY="your-anon-public-key"
```

6. Sync Gradle and run the app on an emulator or physical device.

---

## 🤝 Contributing

Contributions are welcome:

1. Fork the repository.
2. Create a new branch.
3. Add your changes.
4. Open a pull request.

---

## 📄 License

This project is licensed under the MIT License.
