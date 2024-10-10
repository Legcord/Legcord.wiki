### How to Use `armcord://local/` URL Protocol in ArmCord

This feature allows you to load files directly from the `userAssets` folder in ArmCord through the custom `armcord://local/` protocol. It’s a flexible way to add local files such as CSS, plugins, and more.

Here’s a step-by-step guide on how to use it:

### 1. Locate the `userAssets` Folder
- The `userAssets` folder is located within ArmCord’s application data folder.
- You can easily find this folder on your system:
  - On **Windows**: Press `Windows + R`, type `%appdata%/armcord/userAssets`, and press Enter.
  - On **macOS**: Open Finder, press `Cmd + Shift + G`, type `~/Library/Application Support/armcord/userAssets`, and click Go.
  - On **Linux**: Navigate to `~/.config/armcord/userAssets`.

**If the `userAssets` folder does not exist, create it.**

### 2. Add Files to the `userAssets` Folder
- You can place any file you want to use, such as CSS files, plugins, images, or JavaScript scripts.
- **Example:**
  - Let's add a image file called `cat.jpg` to use in our theme.

### 3. Access the File Using the `armcord://local/` Protocol
- To access files in the `userAssets` folder, use the `armcord://local/` protocol followed by the relative path of the file.
  - For the file `cat.jpg`, the URL would be:
    ```
    armcord://local/cat.jpg
    ```
- You can use this URL in your theme for loading this cat image

### 4. Folder Support
- You can also organize your files into subfolders. Simply access them with their relative path.
  - **Example**:
    If you create a folder named `plugins` and add a file called `myPlugin.js`, you can access it like this:
    ```
    armcord://local/plugins/myPlugin.js
    ```

### 5. Example: Loading a image to use in a theme
Let’s say you want to set a background image of your client to a picture of a cat. Here’s how:

#### Step 1: Install a theme with custom backgrounds
- Install this theme: https://betterdiscord.app/theme/BasicBackground

#### Step 2: Place any image you want into `userAssets` folder
![image](https://github.com/user-attachments/assets/ede9806e-f08e-4557-8af7-a5f742183ea8)

#### Step 3: Set the image as your background
- Put this into Quick CSS
  ```css
  :root {
      --background: url(armcord://local/cat.jpg);
  }
  ```
#### Step 4: Enjoy :)
![image](https://github.com/user-attachments/assets/d22301f7-b508-41b5-889a-ea5ac52791a0)


### Recap
- **Step 1**: Place your file (CSS, JS, etc.) in the `userAssets` folder.
- **Step 2**: Access the file using the `armcord://local/` protocol with the appropriate relative path.
- **Step 3**: Enjoy the flexibility of loading local assets directly into ArmCord.