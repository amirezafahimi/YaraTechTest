# YaraTechTest

A practice Android app in Java about menus, fragments and passing data between screens. The code is almost the same as in [FirstApp](https://github.com/amirezafahimi/FirstApp).

## What it does

- Side menu (navigation drawer) with "About us" and "Contact us" pages
- Bottom navigation that opens a registration page and a name form
- Name form built from three fragments (first name, family name, submit button) that pass their values to one activity
- Registration form that sends the user name, password and email to a second screen, which shows them
- Right-to-left layout

It is a practice app: nothing is saved or sent to a server.

## Code

All paths are under `app/src/main/java/com/example/amirreza/menus/`.

| File | Content |
|---|---|
| `MainActivity.java` | Both menus and switching between fragments |
| `RegisterFragment.java` | The registration form |
| `FormActivity.java` | The name form; shows the full name in a short message |
| `NameFragment.java`, `FamilyFragment.java`, `SubmitFragment.java` | The three parts of the name form |
| `InfoActivity.java` | Shows the submitted data |
| `User.java` | The data model, passed between screens with Parceler |
| `AboutFragment.java`, `ContactFragment.java`, `CategoryFragment.java` | Simple pages (the category page is not opened from the menu now) |

Libraries: Glide (loads the logo from the web), Parceler, Android Support Library.

## Run

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync, then run the `app` module on an emulator or phone (Android 4.0.3, API 15, or newer).

This is a 2018 project (Gradle 4.4, Android Gradle Plugin 3.1.3, Support Library 27). A recent Android Studio may need JDK 8 for Gradle, or an upgrade of these versions, before it builds.
