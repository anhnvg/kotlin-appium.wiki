When running on a CI, I need to start the emulators (or devices) automatically

With this knowledge, we can use it in the GitHub Action Android Emulator Runner

**Keywords:**

- List all your emulators

`emulator -list-avds`

<img width="614" alt="image" src="https://user-images.githubusercontent.com/101088921/211235243-837515ed-4545-4bb0-9710-48f776cbaba2.png">

- Run `one of the listed emulators`

`emulator @name-of-your-emulator`

- where emulator is under:

`${ANDROID_SDK}/tools/emulator`