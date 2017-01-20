All processes communicate through queues.  Messages pushed into queues should be Message objects that have the following fields.

    {
        'origin': '', // the process where the message originated ai_level, com_level, mov_level, listener_1,etc
        'destination': '', // the process where the message is headed, ai_level, com_level, listener_1, etc
        'category': '', // log, error, sensor, command,
        'data': '', // The content of the message.  This is a dictionary that is different for every message category.
    }