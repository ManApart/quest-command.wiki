# Conversation

Dialogue currently only supports Queries

Say/speak to - choose target
Go into isSpeaking
Any input while isSpeaking goes to speak command
listof(exit, goodbye, quit) etc stops isSpeaking
All other commands parsed as speaking

Response request
Can we break it out so it takes a question string and list of answers
Or have it display the list of answers so that they are seperate from the question being asked?


Test speak command against a rock that glows when spoken to

Make any known command a verb that can be used

How to determine if someone knows something?

Response should be an event other than a message event?



What about checks that should always happen, or only happen for a specific AI?
- too angry to talk, in battle, mute, talking to self, etc