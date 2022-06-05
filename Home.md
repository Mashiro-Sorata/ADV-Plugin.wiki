# Style Development

Now we will develop a complete third-party spectrum style project from scratch.

The third-party spectrum style is implemented as a plugin in SAO Utils 2. The ADV-Plugin will recognize the spectrum style plugin with `catalog` (`top.mashiros.advp-style`) and add it to the list of style options.

## Directory Structure

An example of a complete project directory is as follows.

```powershell
top.mashiros.3rd-party-style-demo.advp
 ├── Demo1.qml
 ├── Demo2.qml
 └── package.json
```
Where `package.json` is the plugin declaration file of SAO Utils 2, `Demo1.qml` is the style file of Demo1, and `Demo2.qml` is the style file of Demo2.


## Development Interface(API)

**It is recommended to turn on the "Show Logging Window" in "Developer Options" during development in order to locate errors.**

The interface of ADV-Plugin generally uses `QtObject`, which must include the three properties `style` (`Component` type), `preference` (`Component` type) and `defaultValues` (`var` type), and can be used directly with the provided `AdvpStyleTemplate.qml` component (need to import the API path: `top.mashiros.widget.advp/qml/api`). 

### `style` Property
The `style` property of `AdvpStyleTemplate` is the `Component` type, which is the component displayed in the widget. Generally, you can use the `AdvpCanvasTemplate.qml` component under the `top.mashiros.widget.advp/qml/api` path, which is a wrapper for the `Canvas` component. 

Here are some of its common properties and functions.
- `width`: Read-only, the width of the canvas, and also the display width of the widget.
- `height`: Read-only, the height of the canvas, and also the display height of the widget.
- `context`: Read-only, 2D context of the Canvas.
- `configs`: Read-only, if this style contains configuration items, the value is the value of the settings saved by the `preference` component (in JSON format); otherwise it is `undefined`.
- `onAudioDataUpdeted`: Writable, callback function for data update with an array parameter of length 129: `data`. The first 64 data are the FFT data of left channel and the last 64 data are the FFT data of right channel, with the FFT data of each channel from low to high corresponding to the spectrum frequency from low to high. The last data of the array is the dynamically normalized peak data (`data[i]/data[128]` for auto-normalization).
- `onConfigsUpdated`: Writable, callback function when the property `configs` or `context` is changed, function with no arguments.
- `onCompleted`: Writable, called when the component has finished loading and can perform some initialisation operations.
- `requestPaint`：Function, call this function to make the Canvas draw the figure.
- `onVersionUpdated`: Writable, version update handling code with an old version number `old` parameter. The `updateObject` Function, it will be called by default for processing.
- `updateObject`: Function, update the object value, the effect refers to the Object.assign operation, and supports the update operation of nested first-level sub-objects.

In order to avoid errors caused by the option update while preserving the user settings as much as possible, it is not recommended to override `onVersionUpdated`. After the version number update, the historical widget setting value and the `defaultValues` property of the new version will be automatically merged and updated by default, the effect can be referred to `Object.assign` operation, and support the nested first-level subobject update operation, as shown below.

```javascript
Settings Before Update:
{"demo":{"data1":1}}
defaultValues for Update:
{"demo":{"data1":2,"data2":3}}
Settings After Update:
{"demo":{"data1":1,"data2":3}}
```
**Note: The old setting value will overwrite the new setting value and add the new setting value, try to avoid changing the data type of the old settings to avoid errors, and try to avoid using more than two levels of object nesting, such as `{"demo":{"demo1":{"data":0}}}`.**

### `defaultValues` Property
The `defaultValues` property of `AdvpStyleTemplate` is of `var` type and is the default value of the `preference` configuration. Since the default value of the widget is `defaultValues`, it is recommended to use the value in `defaultValues` for the default value in the `preference` component.

### `preference` Property
The `preference` property of `AdvpStyleTemplate` is also a component type, which is the content of configurable options for the style. It is recommended to use the `AdvpPreference.qml` component under the `top.mashiros.widget.advp/qml/api` path, which is a wrapper of `NERvGear.Preferences.PreferenceGroup`. The `version` property of the `AdvpPreference` component is the version number, and the default is the empty string `""`. The `version` value can be seen at the top of the options list, and is not displayed if it is empty.


More properties and methods can be found in the canvas component of QML, and the details can be found in the following demos and the official development notes of SAO Utils 2.<br>
The development tutorials for *demo1* and *demo2* can be found in the corresponding wiki pages below.<br>
[demo1](https://github.com/Mashiro-Sorata/ADV-Plugin/wiki/demo1)<br>
[demo2](https://github.com/Mashiro-Sorata/ADV-Plugin/wiki/demo2)<br>
