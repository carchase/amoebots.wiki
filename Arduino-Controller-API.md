All Arduinos will communicate with the controller using a "request-response" architecture.  This means that the Arduinos will never "push" data to the controller, but will only respond with data when the controller requests it.  All requests are strings of 2 numbers separated by a space following the format below.

    <command> <magnitude>

Command is a number indicating the command the Arduino should execute. Magnitude is a number that indicates the distance/degrees the action should consume.  The current list of commands is shown below, magnitude is optional for some commands.

The Arduinos return JSON strings containing the results of the request.  The JSON follows the format given below

    {
        content: // Indicates the expected content of the data field.  json or text
        data: // The data returned by the robot.  The type of data is given by content
    }

# Available Messages by Content
## text

    {
        "content": "text",
        "data":  "example message"
    }
## robot-info

    {
        "content": "robot-info",
        "type": "camera"
        "id":  "camera-1"
    }
## sensor-camera

    {
        "content": "sensor-camera",
        "id": "camera-1"
        "data":  []
    }
# Claimed Robot Commands
1. Move forward -> Content="text"