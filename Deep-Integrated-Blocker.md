# DIB - Deep Integrated Blocker
## How does he works?
The DIB (Deep Integrated Blocker) is located in the Main.js, that's the main file of a Electron application.<br>In this file, the main window is created and all event listeners are set. Where would the best place for such<br>a blocker else than in this file?<br>
Code example:
```js
app.on('ready', () => {
    createWindow()
    var menu = Menu.buildFromTemplate(customMenu)
    win.setMenu(menu)

    /* Deep Integrated Blocker */
    AdBlocker = new adblocker(win, [__dirname + '/lists/list_01.json'])
    AdBlocker.start()
})
```
> Line 72 - 80 from _main.js_

## What does this thing Block?
Currently its blocks successfully:
 - Google AdSense
 - Analytics Tools
   - Google Analytics
   - Hotjar