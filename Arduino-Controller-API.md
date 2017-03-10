All Arduinos will communicate with the controller using a "request-response" architecture.  This means that the Arduinos will never "push" data to the controller, but will only respond with data when the controller requests it.  All requests are strings of 2 numbers separated by a space following the format below.

    <command> <magnitude>

Command is a number indicating the command the Arduino should execute. Magnitude is a number that indicates the distance/degrees the action should consume.  The current list of commands is shown below, magnitude is optional for some commands.

The Arduinos return JSON strings containing the results of the request.  The JSON follows the format given below

    {
        content: // Indicates the expected content of the data field.  json or text
        data: // The data returned by the robot.  The type of data is given by content
    }

# Commands
## 1. Forward
Moves forward the specified distance. 

Example Command 

`1 10`

Example Response

    {
        content: "text",
        data:  "Moving Forward 10 cm"
    }
## 2. Backward
Moves backward the specified distance. 

Example Command 

`2 20`

Example Response

    {
        content: "text",
        data:  "Moving Backward 20 cm"
    }
## 3. Left
Turns left the specified degrees. 

Example Command

`3 20`

Example Response

    {
        content: "text",
        data:  "Turning Left 20 degrees"
    }
## 4. Right
Turns right the specified degrees. 

Example Command

`4 15`

Example Response

    {
        content: "text",
        data:  "Turning Right 15 degrees"
    }
## 5. Arm Up
Moves the arm up the specified degrees. 

Example Command

`5 20`

Example Response

    {
        content: "text",
        data:  "Moving the arm in direction 1 20 degrees"
    }
## 6. Arm Down
Moves the arm down the specified degrees. 

Example Command

`6 15`

Example Response

    {
        content: "text",
        data:  "Moving the arm in direction 2 15 degrees"
    }
## 7. Arm Spin
Spins the arm in direction 1 the specified degrees. 

Example Command

`7 15`

Example Response

    {
        content: "text",
        data:  "Spin the arm in direction 1 15 degrees"
    }
## 8. Arm Down
Spins the arm in direction 2 the specified degrees. 

Example Command

`8 25`

Example Response

    {
        content: "text",
        data:  "Spin the arm in direction 2 25 degrees"
    }
## 99. Info
Pings the robot and takes no extra arguments.

Example Command

`99 0`

Example Response

    {
        content: "json",
        data:  {
            type: "eyebot" // Could also be 'smore'
            id: "eyebot-1" // Some ID that can be used if needed
        }
    }