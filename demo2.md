# Instruction

<div align="center"><img src="https://s3.bmp.ovh/imgs/2022/05/28/b6baea08eacb789c.png" style="zoom:80%;" /></div>

The following **demo2** demonstrates how to add a new style in **demo1**. The new style is based on **demo1**, with the addition of color and amplitude configuration options, as shown in the image above.

The root directory of **demo2** is shown below.

```powershell
top.mashiros.3rd-party-style-demo.advp
 ├── Demo1.qml
 ├── Demo2.qml
 └── package.json
```

# *package.json*

Modify the *package.json* file in **demo1** and add the new style resources of **demo2** in `resources`, as follows.

```json
{
    "name": "top.mashiros.3rd-party-style-demo.advp",
    "version": "1.0.0",
    
    "title": {
        "en": "ADV-Plugin 3rd party style demo",
        "zh": "音频可视化插件第三方样式演示"
    },

    "description": "3rd party style demo for ADV-Plugin",

    "author": {
        "name": "Mashiro_Sorata",
        "email": "mashiro_sorata@qq.com",
        "url": "http://www.mashiros.top/"
    },

    "resources": [
        {
            "location": "/3rd-party-demo1",
            "catalog": "top.mashiros.advp-style",
            "title": "3rd party Demo1",
            "entry": "Demo1.qml"
        },
        {
            "location": "/3rd-party-demo2",
            "catalog": "top.mashiros.advp-style",
            "title": "3rd party Demo2",
            "entry": "Demo2.qml"
        }
    ]
}
```

# *Demo2.qml*

*package.json* is modified, now add color and amplitude configuration options to **demo1**. Here we need to use the property `configs` of `AdvpCanvasTemplate` to read the settings. The method is to use the property `name` of the required Preference Component as the key value of the `configs` object. If we need the value of `ColorPreference` below, the value will be `configs["Color"]`.

```qml
P.ColorPreference {
    name: "Color"
    label: qsTr("Color")
    defaultValue: "red"
}
```

The following is the code of *Demo2.qml*.

```qml
import QtQuick 2.12
import NERvGear.Preferences 1.0 as P
// Import API Components via relative paths
import "../top.mashiros.widget.advp/qml/api"

AdvpStyleTemplate {
    style: AdvpCanvasTemplate {
        // Amplitude scaling factor
        readonly property real am_ratio: 400/configs["AM Ratio"]

        // The callback code when the audio data is updated, the parameter is the array of length 129
        onAudioDataUpdeted: {
            // Clear the Canvas
            context.clearRect(0, 0, width, height);
            // Left channel volume
            let left_channel = 0;
            // Right channel volume
            let right_channel = 0;
            // Processing with the first 128 bits of data
            for (let i=0;i<128;i++) {
                if(i<64) {
                    // Left channel FFT data summation
                    left_channel += data[i];
                } else {
                    // Right channel FFT data summation
                    right_channel += data[i];
                }
            }
            // Dynamic normalization process, where factor "20" is the adjustment factor for the maximum 
            let normalize = am_ratio*data[128]/height;
            left_channel /= normalize;
            right_channel /= normalize;
            // Drawing the left channel
            context.fillRect(0,height,width*0.45,-left_channel);
            // Drawing the right channel
            context.fillRect(width*0.55,height,width*0.45,-right_channel);
            // Fill Canvas
            context.fill();
            // After drawing, you must call the canvas's requestPaint method to display it
            requestPaint();
        }

        // Callback code when the property "configs" or "context" is changed, no parameters
        // The style settings can be updated here to avoid repeated calls in onAudioDataUpdeted
        onConfigsUpdated: {
            context.fillStyle = configs["Color"];
        }
    }

    // Set the default value of the style
    defaultValues: {
        // Version number, customizable, for updating
        "Version": "1.0.0",
        "Color": "#FF4500",
        "AM Ratio": 20
    }

    // The value of the "preference" property is the configuration component
    // The "version" property and the default value of its component is recommended to use the value in "defaultValues"
    preference: AdvpPreference {
        version: defaultValues["Version"]

        P.ColorPreference {
            name: "Color"
            label: qsTr("Color")
            defaultValue: defaultValues["Color"]
        }

        P.SliderPreference {
            name: "AM Ratio"
            label: qsTr("AM Ratio")
            from: 1
            to: 50
            stepSize: 1
            defaultValue: defaultValues["AM Ratio"]
            displayValue: value + "%"
        }
    }
}
```

When finished, start the **SAO Utils 2** to load the widget and switch the style to the option of **3rd party Demo1** to preview at the widget (remember to play the audio).

Here we have completed the development of an audio style extension that provides two styles, *demo1* and *demo2*. We look forward to more interesting audio styles shared by you.