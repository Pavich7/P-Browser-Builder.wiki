# Building a P Browser App
In this guide are focused on testing and building P Browser App.
> [!NOTE]
> These process require Builder Resource. You can find how to install [here](https://github.com/Pavich7/P-Browser-Builder/wiki/Installing-P-Browser-Builder#install-builder-resource).
## Testing your App
You can test your app by click on Test Button in P Browser Builder. \
Test App are fast-building and running separately from main building process.
### Limitation
Some features like Welcome Message cannot run in test app.
### Diagnostic
P Browser Builder contains internal diagnostic tool located in Side Panel. \
Once testing is started within 5 seconds, You can see your app ram usage and overall ram usage. \
Diagnostic can Pause and Resume by pressing buttons near diagnostic section. \
In preference you can set diagnostic update interval (in millisecond) in Diagnostic tab.
## Building your App
After testing your app, you can build your app by click on Build Button.
### Build Modes
There are 2 different build modes including
- **Build into directory mode** \
This mode is fastest. Building your app into `\binary` folder.
- **Build into compressed mode (ZIP file)** \
This mode process are same as previous mode but this mode will compress app and placed into `\binarypkg` folder. \
Additionally, you can launch your app in `\binary` folder.
### After Build Actions
You can set what P Browser Builder do after your app building process finished.
- Start your app after build.
- Show your app in Explorer after build.
- (Advanced) Run custom actions. \
Running custom action using `Process.Start()` method. [Learn more...](https://www.thoughtco.com/how-to-use-processstart-in-vbnet-3424455) \
**Use at your own riskes.**
- Force offline websites while testing.