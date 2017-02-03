All Arduinos will communicate with the controller using a "request-response" architecture.  This means that the Arduinos will never "push" data to the controller, but will only respond with data when the controller requests it.  All requests are strings of 3 numbers separated by a space following the format below.

    <command> <intensity> <duration>

Command is a number indicating the command the Arduino should execute. Intensity is a number (100 - 255) that indicates the speed/power with which the command should be executed. Duration is a number that indicates the amount of time (in milliseconds) that the command should consume.  The current list of commands is shown below, intensity and duration is optional for some commands.

## Commands
1. Move forward with the specified speed for the specified time. EX: `1 100 5000 // Move forward for 5 seconds with a speed of 100.`
2. Move backward with the specified speed for the specified time. EX: `2 200 10000 // Move backward for 10 seconds with a speed of 200.`
3. Turn left with the specified speed for the specified time. EX: `3 200 1000 // Turn left for 1 second with a speed of 200.`
4. Turn right with the specified speed for the specified time. EX: `4 150 500 // Turn right for .5 seconds with a speed of 150.`
5. Move the arm up at the specified speed for the specified time. EX: `5 200 1000 // Move arm up for 1 second with a speed of 200.`
6. Move the arm down at the specified speed for the specified time. EX: `6 150 500 // Move arm down for .5 seconds with a speed of 150.`

(Command 99 pings the robot and takes no extra arguments).

## Response
The Arduinos return JSON strings containing the results of the request.  The JSON follows the format given below

    {
        status: // A HTTP code indicating the result. 200 = OK, 500 = Error
        content: // Indicates the expected content of the data field.  json or text
        data: // The data returned by the robot.  The type of data is given by content
    }