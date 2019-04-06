The `Conversation` object is a collection of `Statement` objects in addition to a `Client` object and `Counselor` object. We use `Conversation` objects to make informed decisions such as picking a microskill and generating said microskill.

Each `Statement` object contains:
* the unprocessed transcription of the Client's speech or the Counselor's message (`raw_message`)
* the parse tree for that utterance (if applicable) (`parsed_message`)
* the emotional evaluation of that utterance (`message_emotions`)
* the topic (if applicable) (`message_topic`)
* the type of statement (question, experience, feeling, meaning, other) (`message_category`)