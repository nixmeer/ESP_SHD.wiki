```
{
  "bridge": {
    "name": "Homebridge",
    "username": "CC:22:3D:E3:CE:30",
    "port": 51826,
    "pin": "031-45-154"
  },
  
  "platforms": [],

  "accessories": [
                {
			"accessory": "mqttthing",
			"type": "temperatureSensor",
			"name": "<NAME>",
			"topics": {
				"getCurrentTemperature": "<MODUL_NAME>/Temperature"
			}
		},
                {
			"accessory": "mqttthing",
			"type": "lightbulb",
			"name": "<NAME>",
			"url": "mqtt://<BROKER-IP>",
			"topics": {
				"getOn": "<MODUL_NAME>/Lamp/<NUMBER>/getStatus",
				"setOn": "<MODUL_NAME>/Lamp/<NUMBER>/setStatus",
				"getBrightness": "<MODUL_NAME>/Lamp/<NUMBER>/getBrightness",
				"setBrightness": "<MODUL_NAME>/Lamp/<NUMBER>/setBrightness",
				"getRGB": "<MODUL_NAME>/Lamp/<NUMBER>/getColor",
				"setRGB": "<MODUL_NAME>/Lamp/<NUMBER>/setColor"
			},
			"integerValue": true
		},
		{
			"accessory": "mqttthing",
			"type": "motionSensor",
			"name": "Werkbank",
			"url": "mqtt://<BROKER-IP>",
			"topics": {
				"getMotionDetected": "<MODUL_NAME>/Motion"
			}
		},
                {
                        "accessory": "mqttthing",
                        "name": "<NAME>",
                        "type": "lightbulb",
                        "url": "mqtt://<BROKER-IP>",
                        "topics": {
                                "getBrightness": "<MODUL_NAME>/PwmLight/<NUMBER>/getBrightness",
                                "setBrightness": "<MODUL_NAME>/PwmLight/<NUMBER>/setBrightness",
                                "getOn": "<MODUL_NAME>/PwmLight/<NUMBER>/getStatus",
                                "setOn": "<MODUL_NAME>/PwmLight/<NUMBER>/setStatus"
                        },
			"integerValue": true
                },
		{
			"accessory": "mqttthing",
			"type": "valve",
			"valveType": "sprinkler",
			"name": "<NAME>",
			"url": "mqtt://<BROKER-IP>",
			"topics":
			{
				"setActive":            "<MODUL_NAME>/Sprinkler/<NUMBER>/setActive",
				"getActive":            "<MODUL_NAME>/Sprinkler/<NUMBER>/getActive",
				"getInUse":             "<MODUL_NAME>/Sprinkler/<NUMBER>/getInUse",
				"setDuration":          "<MODUL_NAME>/Sprinkler/<NUMBER>/setDuration",
				"getDuration":          "<MODUL_NAME>/Sprinkler/<NUMBER>/getDuration",
				"getRemainingDuration": "<MODUL_NAME>/Sprinkler/<NUMBER>/getRemainingDuration"
			},
			"integerValue":     true
		}


  ]

}
```