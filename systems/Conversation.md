# Conversation

Conversations are built through the DSL, using Kotlin resources. See [`GenericConversations`](https://github.com/ManApart/QuestCommand/blob/master/src/main/kotlin/resources/conversation/Conversations.kt) class and [`ConversationsTest`](https://github.com/ManApart/QuestCommand/blob/master/src/test-integration/kotlin/commandCombos/ConversationsTest.kt).

The DSL allows nested `cond`'s to be created. Each `cond` has a criteria and inherits any criteria that wraps it. It can take one to many results, or conversation outcomes. When all of the criteria are met, the result creates equivalent events and the AI posts them. In most cases the results should fire a dialogue event, but could also include things like ending the conversation or even attacking the player. Multiple sets of results can be given for a set of criteria.

If there are multiple possible dialogue matches (or multiple sets of results with the same criteria), the one with the highest priority will be chosen. By default, each nested level gets a slightly higher priority than its parent, so more specific checks will get priority. Both the condition's priority and the amount it adds to a nested priority can be changed, using `priority` and `depthScale` respectively. If multiple result sets all have the same priority level, one will be chosen at random. (This can be used to add variety).

Results can be created as so:

| Keyword      | Type                             | Use                                                                                                      |
| ------------ | -------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `resultLine` | `String`                         | The line that should be posted in a new Dialogue Event                                                   |
| `result`     | `(Conversation) -> Event)`       | A single result event. Used in most cases if the event should be something other than a line of dialogue |
| `results`    | `(Conversation) -> List<Event>`) | A result set that fires multiple events, for more advanced responses                                     |

A number of helper / convenience extension functions can be found in the [`DialogueBuilder`](https://github.com/ManApart/QuestCommand/blob/master/src/main/kotlin/conversation/input/DialogueBuilder.kt) file, which can help make criteria less verbose.

## Thoughts / Ideas


Make any known command a verb that can be used

How to determine if someone knows something?

What about checks that should always happen, or only happen for a specific AI?
- too angry to talk, in battle, mute, talking to self, etc