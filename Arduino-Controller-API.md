All Arduinos will communicate with the controller using a "request-response" architecture.  This means that the Arduinos will never "push" data to the controller, but will only respond with data when the controller requests it.  All requests are strings of 3 numbers separated by a space following the format below.

    <command> <intensity> <duration>

Command is a number indicating the command the Arduino should execute. Intensity is a number (100 - 255) that indicates the speed/power with which the command should be executed. Duration is a number that indicates the amount of time (in milliseconds) that the command should consume.  The current list of commands is shown below, intensity and duration is optional for some commands.

Responses from the robots will be a JSON format.  The generic JSON object is shown below.

The Arduinos return JSON strings containing the results of the request.  The JSON follows the format given below

    {
        content: // Indicates the expected content of the data field.  json or text
        data: // The data returned by the robot.  The type of data is given by content
    }

# Commands
## 1. Forward
Moves forward with the specified speed for the specified time. 

Example Command 

`1 100 5000`

Example Response

    {
        content: "text",
        data:  "Moving Forward for 5000"
    }
## 2. Backward
Moves backward with the specified speed for the specified time. 

Example Command 

`2 200 10000`

Example Response

    {
        content: "text",
        data:  "Moving Backward for 10000"
    }
## 3. Left
Turns left with the specified speed for the specified time. 

Example Command

`3 200 1000`

Example Response

    {
        content: "text",
        data:  "Turning Left for 1000"
    }
## 4. Right
Turns right with the specified speed for the specified time. 

Example Command

`4 150 500`

Example Response

    {
        content: "text",
        data:  "Turning Right for 500"
    }
## 5. Move Arm Up
Moves the arm up at the specified speed for the specified time. 

Example Command

`5 200 1000`

Example Response

    {
        content: "text",
        data:  "Moving the arm in direction 1 for 1000"
    }
## 6. Move Arm Down
Moves the arm down at the specified speed for the specified time. 

Example Command

`6 150 500`

Example Response

    {
        content: "text",
        data:  "Moving the arm in direction 2 for 500"
    }

## 99. Robot Info
Pings the robot and takes no extra arguments.

Example Command

`99 0 0`

Example Response

    {
        content: "json",
        data:  {
            type: "eyebot" // Could also be 'smore'
            id: "eyebot-1" // Some ID that can be used if needed
        }
    }