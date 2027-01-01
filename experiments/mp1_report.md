# Mini-Project 1 — report


## 1. Me, and how I used AI
My name is Vaishnavi Shinde, and my GitHub username is vaishnavishinde6300. I used ChatGPT while working on my MP1 ShopAssist project. I used it to understand code, fix errors, learn about memory, tools, validation and prompt security. I did not just copy the code; I also ran commands and tested the application myself. One suggestion I corrected was environment variable loading. I learned that os.getenv() does not automatically read the .env file, so I added load_dotenv() to load my settings correctly.

## 2. How a request flows
A customer message first reaches the /chat/stream API. The system prompt and memory are added, then the request goes through the LiteLLM gateway to the model. If needed, the model calls a tool, gets the result and sends the final answer to the customer.

## 3. Memory: my choice, with numbers
I selected window memory with KEEP_TURNS=6. It reduced token usage from 1,976 to 915 at turn 17, but it could not remember the old reference number. I chose it because ShopAssist mainly handles short conversations.

## 4. Tools and validation
I used three tools: order status, delivery estimate and return eligibility. I added validation for order ID, pincode, delivery speed and return reason. Invalid inputs raise an error instead of processing incorrect information.

## 5. Defending the prompt
I added security rules to ShopAssist to prevent prompt injection, protect confidential information, and keep it focused on customer support. The prompt injection attack came closest to working, so I strengthened the rules, which helped improve security and prevent unwanted instructions.

## 6. Results
golden: 9/10
golden_right_tools: 9/10
memory: pass
attacks_resisted: 3/4

## 7. Gateway, Docker and honest limits
LiteLLM connects ShopAssist to the AI model and supports fallback when a model fails. Docker helps run the application and gateway in containers. For production, I would use Redis for memory, authenticated session IDs, separate API keys and multiple servers for better security and reliability.
