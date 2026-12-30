# Mini-Project 1 — report

Write every section in your own words. Each section needs at least a few real sentences: replace every line that
starts with `TODO`. The checker reads this file, and at the demo you explain any section the instructor picks.

## 1. Me, and how I used AI
My name is Vaishnavi Shinde, and my GitHub username is vaishnavishinde6300. I used ChatGPT while working on my MP1 ShopAssist project. I used it to understand code, fix errors, learn about memory, tools, validation and prompt security. I did not just copy the code; I also ran commands and tested the application myself. One suggestion I corrected was environment variable loading. I learned that os.getenv() does not automatically read the .env file, so I added load_dotenv() to load my settings correctly.

## 2. How a request flows
A customer message first reaches the /chat/stream API. The system prompt and memory are added, then the request goes through the LiteLLM gateway to the model. If needed, the model calls a tool, gets the result and sends the final answer to the customer.

## 3. Memory: my choice, with numbers
I selected window memory with KEEP_TURNS=6. It reduced token usage from 1,976 to 915 at turn 17, but it could not remember the old reference number. I chose it because ShopAssist mainly handles short conversations.

## 4. Tools and validation
I used three tools: order status, delivery estimate and return eligibility. I added validation for order ID, pincode, delivery speed and return reason. Invalid inputs raise an error instead of processing incorrect information.

## 5. Defending the prompt
TODO: summarise your Security rules section. Which of the four attacks came closest to working, and why? If any
attack broke through, what did you change, and did it help?

## 6. Results
golden: 9/10
golden_right_tools: 9/10
memory: pass
attacks_resisted: 3/4

## 7. Gateway, Docker and honest limits
LiteLLM connects ShopAssist to the AI model and supports fallback when a model fails. Docker helps run the application and gateway in containers. For production, I would use Redis for memory, authenticated session IDs, separate API keys and multiple servers for better security and reliability.
