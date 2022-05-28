# Instruction

<div align="center"><img src="https://p.qlogo.cn/zc_icon/0/17e33075c1f2fc7cf4534101a18b09e416282371897452/0.png" alt="demo1 preview"  /></div>

The following **demo1** example demonstrates the development of a third-party style with a dynamic display of left and right channel volume levels, as shown in the figure above.

The root directory of **demo1** is `top.mashiros.3rd-party-style-demo.advp`, and the directory structure is shown below.

```powershell
top.mashiros.3rd-party-style-demo.advp
 ├── Demo1.qml
 └── package.json
```

# *package.json*
Create a new *package.json* file in the root directory. This file is the plugin declaration file of **SAO Utils 2**, ADV-Plugin will load `resources` with the `catalog` value of `top.mashiros.advp-style`, and the resource `entry` under this category needs to be specified as the interface component file.

The contents of the *package.json* file are as follows.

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
        }
    ]
}
```
The contents of `resources` in *package.json* are described as follows.
* `resources`: Resources for this plugin, which can contain multiple resource values.
* `location`: Defines the location where the resources in this plugin's domain are located (not the actual path, customizable). **Note: When `resources` contains multiple resource values, you need to ensure that the `location` within the different resource values is different.**
* `catalog`: The `catalog` of the third-party style plugin needs to be defined as `top.mashiros.advp-style`.
* `title`: Defines the display name of this style.
* `entry`: The value is the relative path where the style resource file is located. The starting point of the relative path is the root of this plugin folder.

Note: A style corresponds to a resource value in `resources`, you can define multiple resource values within a plugin (as shown in demo2).

# *Demo1.qml*
Well, *package.json* has been created and we start writing the code. This step may require some knowledge of QML and Canvas, there are many tutorials on the web about it.

The following is the code of *Demo1.qml*, whose function is to dynamically display the volume level of the left and right channels. The code description is written in the comment.

```qml
import QtQuick 2.12
// Import API Components via relative paths
import "../top.mashiros.widget.advp/qml/api"

AdvpStyleTemplate {
    style: AdvpCanvasTemplate {
        // fillStyle in Canvas
        readonly property string line_color: "#f5a623"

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
            // Dynamic normalization process, where factor "20" is the adjustment factor for the maximum height
            let normalize = 20*data[128]/height;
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
            // Set the fill color of Canvas
            context.fillStyle = line_color;
        }
    }
}
```

**demo1** has no configuration options, so there is no `defaultValues` property value and `preference` property value in the above code.


When finished, start the **SAO Utils 2** to load the widget and switch the style to the option of **3rd party Demo1** to preview at the widget (remember to play the audio).
