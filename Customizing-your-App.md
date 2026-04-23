# Customizing Your P Browser App

This guide focuses on customizing the P Browser App. There are numerous options in Builder to personalize your app and experiment with it.

## Properties

This is the main section, and some options here are required to build your app, such as the Website URL and Application name.

### Website URL
The URL of your website (e.g., https://www.google.com/).

### Application Name
This is the app name and will appear in the title, app name in the explorer, and project name.

### Application Icons
Your application icon (required in `.ico` format).  
You can convert files using various websites, such as:
- [icoconverter.com](https://www.icoconverter.com/)
- [cloudconvert.com](https://cloudconvert.com/ico-converter)

### Offline Websites
Introduced in **Builder 9.2**, this feature provides offline website support.  
These websites are stored in local files and will load when your website is down or the client is disconnected.  
A folder with an `index.html` file inside is required.

If you have **Builder 9.7** or later, you can test your offline websites by clicking the **Play** button after selecting an offline website.

### Welcome Message
Set a custom message to display in a message box when the user runs the app for the first time.

> [!NOTE]
> This feature will not work in the Test App.

You can enable and customize the following options:
- Message Title
- Message Description
- Message Box Icon (Information or Warning)

### Disable startup logging
When the P Browser App starts, the startup process logs are saved in the `\startlog` folder. You can disable by checking it.

## Browser

This section includes tweaks for the Chromium browser.

### Disable Browser Context Menu
Disable the context menu in the app (also known as the right-click menu).

### Custom User Agent
Customize the browser's user agent for better website detection, especially if your website relies on user agent identification.

### Enable Proxy
Connect via an external proxy server. Please note that only proxies without authentication are currently supported. \
*Requires Builder 9.9 or later.*

## Window

This section focuses on app window customizations.

### Sizes
Set the initial window size.

### Opacity
Adjust the window's opacity.

### Style
Configure the window style, including:
- Always on top
- Fixed window
- Hide icon