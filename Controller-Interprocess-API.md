All processes communicate through queues.  Messages pushed into queues should be Message objects that have the following fields.

    {
        'origin': '', // the process where the message originated ai_level, com_level, mov_level, listener_1,etc
        'destination': '', // the process where the message is headed, ai_level, com_level, listener_1, etc
        'category': '', // info, error, sensor, command, movement, etc
        'data': '', // The content of the message.  This is a dictionary that is different for every message category.
    }

# Categories
All messages are categorized using one of the categories below.  The category determines the structure of the dictionary in 'data'.

## INFO
Messages of the category "INFO" contain the following dictionary in the data field.  INFO messages are used to transit logs to main.

    {
        'message': // A string containing the log message.
    }

## ERROR
Messages of the category "ERROR" contain the following dictionary in the data field.  ERROR messages are used to transmit errors to main.

    {
        'message': // A string containing the error message.
    }

## COMMAND
Messages of the category "COMMAND" contain the following dictionary in the data field.  COMMAND messages are only for management operations inside the controllers.  To issue a movement to a robot use the MOVEMENT message (see below).

    {
        'message': // A string description of the command.
        'directive': // The actual action to be taken: add, failure, etc.
        'args': // Any extra data needed to execute the command.
    }

## MOVEMENT
Messages of the category "MOVEMENT" contain the following dictionary in the data field.  MOVEMENT messages are used to issue commands to the robots.

    {
        'message': // A string description of the movement command.
        'command': // A number corresponding to the robot's API.
        'velocity': // The speed the robot should use, number between 0-255.
        'duration': // The amount of time (in seconds) that the command should execute.
    }

## RESPONSE
Messages of the category "RESPONSE" contain the following dictionary in the data field.  RESPONSE messages are used to wrap data returned by robots, can include success messages and sensor information. See Here for details on the response message [here](https://github.com/car-chase/amoebots/wiki/Arduino-Controller-API)

    {
        content: // Indicates the expected content of the data field.  json or text
        data: // The data returned by the robot.  The type of data is given by content
    }

