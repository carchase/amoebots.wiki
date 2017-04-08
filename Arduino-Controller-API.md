All Arduinos will communicate with the controller using a "request-response" architecture.  This means that the Arduinos will never "push" data to the controller, but will only respond with data when the controller requests it.  All requests are strings of 2 numbers separated by a space following the format below.

    <command> <magnitude>

Command is a number indicating the command the Arduino should execute. Magnitude is a number that indicates the distance/degrees the action should consume.  The current list of commands is shown below, magnitude is optional for some commands.

The Arduinos return JSON strings containing the results of the request.  The JSON follows the format given below.  The fields sent in the JSON is determined by the "content" field.

# Available Messages by Content
## text

    {
        "content": "text",
        "data":  "example message"
    }
## move-result

    {
        "content": "move-result",
        "data": {"success": Boolean, "message": ""}
    }
## robot-info

    {
        "content": "robot-info",
        "type": "camera"
    }

## sensor-camera

    {
        "content": "sensor-camera",
        "data": 	{"a":{"x":*, "y":*, "w":*, "h":*},
			"b":{"x":*, "y":*, "w":*, "h":*},
			"c":{"x":*, "y":*, "w":*, "h":*},
			"d":{"x":*, "y":*, "w":*, "h":*},
			.....
    }

## sensor-simulator

    {
        "content": "sensor-simulator",
        "data": { "x":*, "y":*, "heading":* }
    }
## unsupported

    {
        "content": "unsupported",
        "data": "command not supported"
    }
# Claimed Robot Commands
### 1. Forward (content="move-result")
### 2. Backward (content="move-result")
### 3. Left (content="move-result")
### 4. Right (content="move-result")
### 5. Arm Up (content="move-result")
### 6. Arm Down (content="move-result")
### 7. Arm Spin 1 (content="move-result")
### 8. Arm Spin 2 (content="move-result")
### 90. Robot Info (content="robot-info")
### 91. Camera Data (content="sensor-info")
### 92. Simulator Bot Data (content="sensor-simulator")
### 99. Ping (content="text")