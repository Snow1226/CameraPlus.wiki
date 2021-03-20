## Movement Script
The sample script described in MovementScriptPath is located in the "Beat Saber\UserData\CameraPlus\Scripts" folder.
movementScriptPath should contain either a "fullpath including the file name + extension" or "file name + extension json".
ex) 
1. movementScriptpath = "C:\Program Files(x86)\Steam\steamapps\common\Beat Saber\UserData\CameraPlus\Scripts\ExampleMovementScript.json"
2. movementScriptpath = "ExampleMovementScript.json"

If the move script doesn't work, enclose the number in double quotation marks. Also, use commas for decimal points.
```xml
{
    "ActiveInPauseMenu": true,     //"ActiveInPauseMenu": Determines whether the camera pauses when pausing the game.
    "Movements": [                 //"Movements"        : Position description section of the moving camera.
    {
        "StartPos": {              //"StartPos"         : Camera start position (the center of the play area is 0,0,0).
            "x": 2,
            "y": 1.75,
            "z": -2,
            "FOV": 90              //"FOV"              : StartFOV (Optional)
        },
        "StartRot": {              //"StartRot"         : The rotation at which the camera starts (0,0,0 looks straight at the main menu).
            "x": 15,
            "y": -15,
            "z": 0
        },
        "EndPos": {                //"EndPos"           : The position where the camera ends.
            "x": 2,
            "y": 1,
            "z": 9,
            "FOV": 40              //"FOV"              : EndFOV (Optional)
        },
        "EndRot": {                //"EndRot"           : The rotation at which the camera ends.
            "x": 15,
            "y": -40,
            "z": 0
        },
        "Duration": 4,             //"Duration"         : The time it takes for the transition to start / end / rotate.
        "Delay": 0,                //"Delay"            : the time to wait before proceeding to the next move.
        "EaseTransition": true     //"EaseTransition"   : If false, the transition between start / end will be linear. Otherwise, the transition is slower from the beginning to the end and faster.

    }
}
