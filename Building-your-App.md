# Building a P Browser App

This guide focuses on testing and building the P Browser App. \
For App customizing guide, you can find it [here](https://github.com/Pavich7/P-Browser-Builder/wiki/Customizing-your-App).
> [!NOTE]
> These processes require Builder Resource. You can find installation instructions [here](https://github.com/Pavich7/P-Browser-Builder/wiki/Installing-P-Browser-Builder#install-builder-resource).

## Testing Your App

You can test your app by clicking the Test Button in P Browser Builder.  
The Test App allows fast building and runs separately from the main building process.

### Limitations
Certain features, such as the Welcome Message, cannot run in the Test App.

### Test Option
You can customize your app in testing mode using these options.
- Force offline websites while testing.
- Enable DevTools while testing.

### Diagnostic
P Browser Builder includes an internal diagnostic tool located in the Side Panel.  
Once testing begins (within 5 seconds), you can monitor your app's RAM usage and overall RAM usage.  

The diagnostic tool allows you to pause and resume monitoring via buttons near the diagnostic section.  
In preferences, you can set the diagnostic update interval (in milliseconds) under the Diagnostic tab.

## Building Your App

After testing your app, you can build it by clicking the Build Button.

### Build Modes
There are two build modes available:
- **Build into directory mode**  
  This mode is the fastest, building your app into the `\binary` folder.
- **Build into compressed mode (ZIP file)**  
  This mode follows the same process as the directory mode but compresses the app into a ZIP file, which is placed in the `\binarypkg` folder.  

  Additionally, you can launch your app from the `\binary` folder.

### After Build Actions
You can configure P Browser Builder to perform specific actions after the building process is completed:
- Start your app after building.
- Open your app folder in Explorer after building.
- (Advanced) Run custom actions:  
  Custom actions use the `Process.Start()` method. [Learn more...](https://www.thoughtco.com/how-to-use-processstart-in-vbnet-3424455)  
  **Use this feature at your own risk.**