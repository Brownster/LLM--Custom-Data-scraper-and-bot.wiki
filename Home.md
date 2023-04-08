Welcome to the Knowledge Base Preparation and Chatbot Wiki!

This project demonstrates how to create a custom knowledge base using OpenAI's GPT and langchain library and then use this knowledge base with a chatbot. The project contains two main parts: preparing the knowledge base and creating a chatbot.
Getting Started

Please follow the installation instructions in the README.md to install the required Python packages.
Preparing the Knowledge Base

    Run the prepare_kb.py script. A GUI window will appear, allowing you to input the URLs, collection name, and directory name.
    Provide the required information and click the "Prepare" button. The code will extract links from the URLs, remove duplicates, and create a knowledge base using the OpenAI API.

How it works

    The prepare_kb.py script uses Beautiful Soup to extract all the links from the given URLs.
    It removes any duplicate URLs by converting the list of URLs to a set and then back to a list.
    The script then loads the documents from the unique URLs, splits them into smaller chunks, and generates embeddings for these chunks using OpenAI's GPT.
    The knowledge base is persisted using the langchain library, which creates a Chroma vector store from the documents and their embeddings.

Creating a Chatbot

    Run the chatbot.py script. A GUI window will appear, allowing you to select the collection name and ask questions.
    Select the collection and type your question in the input field. Click the "Ask" button or press "Enter" to submit your question.
    The chatbot will respond with an answer based on the custom knowledge base.

How it works

    The chatbot.py script uses the langchain library to load the persisted knowledge base and creates a ChatVectorDBChain object.
    The ChatVectorDBChain object is used to answer the questions based on the custom knowledge base.
    The chatbot uses the OpenAI API to generate the answers.
