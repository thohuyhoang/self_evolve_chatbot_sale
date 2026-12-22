## 1. Chatbot System Introduction and Operating Mechanism
a. Introduction : 
This is a demo Vietnamese chatbot system which sells guitars. It used past conversations to improve its current one.


b . The chatbot system functions via two mechanisms:
- It improves ongoing conversations by injecting prompts related to the conversation's objective type and style (formal/informal).

![alt text](photos/system_mecansime_1.png)        



- Model improvement after *n* conversations, based on data stored in PostgreSQL.

![alt text](photos/system_mecansime_2.png)




Legend:

- Modèle 1: Detects whether an objection is present in a message.
- Modèle 2: Classifies the formality level of a message.
- Modèle 3: Classifies the type of objection present in a message.
- Modèle 4: Classifies the outcome of a sales conversation (success/failure).


## 2. System Operation:
Database Setup (perform once)
- cd to the `self_evolve_chatbot_system` repository.
- Run `docker compose up`.
- Access pgAdmin at http://localhost:5050/.
- Log in using the username `admin@example.com` and password `123`.
photos/pgadmin.png
<div style="text-align: center;">
  <img decoding="async" src="photos/pgadmin.png" alt="Image Description" width=700 >
</div>

- Create a server named `DataChatBot` and a database named `mydatabase_chatbotsale` (set the password to `123`).

<div style="text-align: center;">
  <img decoding="async" src="photos/server.png" alt="Image Description" width=700 >
  <img decoding="async" src="photos/database.png" alt="Image Description" width=200 >
</div>

- Create a schema named `formal_informal` by copying the contents of `dataset_formal_informal_new.sql` into the Query Tool (in pgAdmin, go to Tools -> Query Tool) and executing the query.

Environment Setup:

- Run `python -m venv chatbot` to initialize a Python virtual environment.
- In `prompting_with_cache.py`, replace `"API_KEY"` on line 18 with your DeepSeek API key.
- In `up.py`, replace `n` on line 75 with any positive integer (refer to the chatbot system's operating mechanism).

Running the System:
- In VS Code, open `ui.py` and click the "Run" button.
- To send a message: Type your message into the input bar at the bottom and click "Send."
- To end a conversation: Click "End Conversation" to return to the initial screen.
- To exit the interface: Click the "x" button at the top.
<div style="text-align: center;">
  <img decoding="async" src="photos/ui.png" alt="Image Description" width=500 >
</div>



## 3. Key files and folders supporting system operations:

- ui.py: The core component of the system; it contains the user interface (UI) and integrates the primary functions from the scripts described below. It receives messages from customers, generates a system prompt (based on the formality level, objection type, and message length), and returns a response.
- prompting_with_cache.py: Handles API calls to the *deepseek-v4-flash* model. The "response" function in this script takes the customer's message, the current conversation context, and a prompt prefix as inputs to generate a response.
- Objection_detection_classification.py: Contains two models (Model 1 and Model 3).
- style_detection.py and result_of_conversation_classification.py: Contain Model 2 and Model 4, respectively.
- improve_model.py: Focuses on the periodic model improvements mentioned in the system architecture. 4. Other important files and folders for system operation:
- dataset_formal_informal_new.sql: SQL script for importing new conversations into the database.
- docker-compose.yml: YAML file for running two Docker containers: pgAdmin and PostgreSQL.

- ./chatbot: Python virtual environment for running the chatbot (manages Python dependencies).
- ./datasets: Datasets created for model training.
- ./models: Folder containing models 1 through 4.


## 4. Auxiliary folders not used for system operation:
- ./archive_finding_dataset: Scripts used during the dataset creation process for training.
- ./testing script: Folder containing various test scripts.
- ./photos: Images used in the README.md file.
.......
