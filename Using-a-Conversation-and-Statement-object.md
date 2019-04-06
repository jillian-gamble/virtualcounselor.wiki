The `Conversation` object is a collection of `Statement` objects in addition to a `Client` object and `Counselor` object. We use `Conversation` objects to make informed decisions such as picking a microskill and generating said microskill.

Each `Statement` object contains:
* the unprocessed transcription of the Client's speech or the Counselor's message (`raw_msg`)
* the parse tree for that utterance (if applicable) (`parsed_msg`)
* the emotional evaluation of that utterance (`msg_emotions`)
* the topic (if applicable) (`msg_topic`)
* the type of statement (question, experience, feeling, meaning, other) (`msg_category`)