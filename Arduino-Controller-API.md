All Arduinos will communicate with the controller using a "request-response" architecture.  This means that the Arduinos will never "push" data to the controller, but will only respond with data when the controller requests it.  All requests are strings of 3 numbers separated by a space following the format below.

    <command> <intensity> <duration>

Command is a number indicating the command the Arduino should execute. Intensity is a number (100 - 255) that indicates the speed/power with which the command should be executed. Duration is a number that indicates the amount of time (in milliseconds) that the command should consume.  The current list of commands is shown below, intensity and duration is optional for some commands.

## Commands
1. Move forward with the specified speed for the specified time.

`1 100 5000 // Move forward for 5 seconds with a speed of 100.`

2. Move backward with the specified speed for the specified time.

`2 200 10000 // Move backward for 10 seconds with a speed of 200.`
