Creating a new mobile app
Before you start, install npm, Node, Git, and android studio on your pc and Expo Go on your mobile device (if you wish to use this app natively on your mobile device). For all of the pc applications, download them through their official websites, run the executable file, follow the setup instructions and install.

Getting started:
To start making your app, open the file explorer on your pc, navigate to the desired directory you want to make your app in and right click in an empty spot on the screen (if you are using windows 11, click 'more options' after this step). Next, click 'Open with code' or 'open in terminal'. once you have confirmed your console is open in the correct location, type 'npx create-expo-app@latest (app name)'. This does three things:
 - Creates a new folder in the selected directory (folder will be named after the desired app name when you entered the previous command in the console)
 - Downloads a basic Expo project template that you can modify to start making your app
 - Sets up everything you need to start coding! (we will be doing some extra set up steps.)
Once the app is finished being created, if you are using the terminal in Visual Studio Code, right click on the folder that was just created and click 'reopen work bench here'. if you are using a different console, just run 'cd (app name)' to refocus the console to the new folder. Next, type 'npm run start' to start running your app.

Opening the app:
There are 3 ways to open the app:
If you want to run the app on your pc in a web browser (useful for seeing console logs and other troubleshooting), type the 'w' key into the console while the 'npm run start' command is still running, and your app will open in your default web browser as a local web app.

If you want to run the app on your PC using a mobile device emulator, open android studio on your pc. Once open, navigate to the virtual device manager. This will typically be in a dropdown menu which can be accessed by clicking on the 3 dots next to 'clone repository'. If you already have a code project open it will be on the far right side of the tab. In the device manager, there should already be a device named 'Medium Phone API 36.1' or something similar. Start this emulator with the start button, and click the power button in the window to start the device. Go back to the console and type 'a' while the 'npm run start' command is still running, and it should automatically open your app in the virtual machine.

If you want to open your app on a real mobile device, first ensure you have installed expo go from the app store or play store, and that you have made an account / signed in. Next, open your devices camera / QR code scanning app. A QR code should have been generated when you ran the 'npm run start command', you may need to scroll up in the console to find it. Scan this QR code on your mobile device and it should open your app in Expo Go. As long as the 'npm run start' command is still running on your pc, the app should open and work as expected!

Resetting the app:
If you don't want to work with the existing template and instead want to start with a blank slate, stop the 'npm run start' command by pressing the 'ctrl' and 'c' keys at the same time in the console, and now typing 'npm run reset-project'. The console will prompt you to ask if you want to move existing files to /app-example. if you have modified the template files and don't want to delete them, put Y. otherwise, put n to delete them. If your app is still open, you may need to reload / reopen the application for changes to take effect.