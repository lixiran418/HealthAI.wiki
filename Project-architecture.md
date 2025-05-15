1. WebUI
  * User login and have chat UI with health AI assistence，server have a table to record user's  login and a table for history record

  * GP have chat page for AI conclustion notification and verify AI conclusion form, then submit it to backend kafka server, trigger to notify as message (or phone)
  * User UI will have the confirm conlusion form and show on chat
2. Server side
   * chat by illness type to have question list to get the summary template with end user
   * chat session, have the summary template and set on the Kafka server, AI module register Kafa message ,AI module call LLM model context and integration process ,send back AI conclusion form
   * AI conclusion form send to Kafa and GP register wait for the message ,and notify the GP client(web/mobile app)
   * end user get GP conclusion form，currently end user have the message queue and show on the chat client
   * data persistence for chats details, and summary form, AI conclusion form and GP confirm form

3. LLM open ai module support
  * configure open ai and call model gpt-4
  * prepare the data and call api to get the token vectors
  * store the vectors in local databases
  * give the conclusion by chat gpt


Test data preparation
 * medical query round-trip in Chat for some typical illness