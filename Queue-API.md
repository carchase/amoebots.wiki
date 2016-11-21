All processes communicate through queues.  Messages pushed into queues should be dictionaries that follow the following format.

    {
        'type': '', // log, error, sensor, command,
        'origin': '', // the process where the message originated ai_level, com_level, mov_level, listener_1,etc
        'destination': '', // the process where the message is headed, ai_level, com_level, listener_1, etc
        'data': {
                    <key>-<value>
                }
    }