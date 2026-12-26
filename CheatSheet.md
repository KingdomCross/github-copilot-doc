# Cheat Sheet on four foundational concepts

Token - The unit model reads the input for chunks of text for context. It include reading the punctuation, spaces, and sometimes individual characters. Depending on different services, they may count tokens for usage or cost.

Context Window - The input window limit on how much information a model can process and generate in one request. It can include instructions, conversation history, and user current input.

Temperature - A setting that affects how varied a model's responses tend to be. Lower values usually are more consistent in the response while high value can make them more varied.

System Prompt - High priority instructions, usually provided by the platform or application, that guide the model's role and behavior.

https://developers.openai.com/api/docs/tokenizer 