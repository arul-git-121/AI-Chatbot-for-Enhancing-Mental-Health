# `AI Chatbot for Enhancing Mental Health`
---
This project focuses on developing an advanced mental health chatbot that combines modern large language models with Rasa to manage conversations intelligently. The system is built to deliver empathetic and context-sensitive replies, offering emotional support to individuals experiencing psychological stress. It brings together multiple technologies, including fine-tuned LLaMA-2 models, backend communication through Flask and Ngrok, customized action endpoints, and an intuitive Streamlit-based user interface.

## `Core Capabilities`

- Emotionally aware and context-sensitive responses
    
- Scalable, modular architecture for easy enhancement
    
- Real-time interaction via Rasa action server
    
- LLM-powered personalized conversational replies
    
- Clean, modern, and lightweight UI built with Streamlit
    

## Project Modules

1. - **LLM Fine-Tuning (LLaMA-2)**  
    Tailoring the language model to better interpret and respond to mental health–related conversations.
    
2. **Backend Integration (Flask & Ngrok)**  
    Enables communication between frontend, Rasa, and the LLM service.
    
3. **Rasa Framework**  
    Handles intent detection, entity extraction, and dialogue flow management.
    
4. **Custom Action Server**  
    Connects Rasa with the language model to generate dynamic, personalized responses.
    
5. **Streamlit Frontend**  
    Provides a simple and user-friendly web interface for interacting with the chatbot.
    

## Installation

1. Clone the repository.
    
2. Set up a virtual environment and install required packages.
    
3. Configure the LLM API and Rasa server.
    
4. Run the Streamlit frontend.
    

```bash
# Clone the repository
git clone https://github.com/arul-git-121/AI-Chatbot-for-Enhancing-Mental-Health.git
cd AI-Chatbot-for-Enhancing-Mental-Health

# Set up virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## Running the Application

- Run the Rasa server:
	

```bash
rasa run --enable-api
```

- Start the action server:(in another terminal)
    

```bash
rasa run actions
```

- Launch the Streamlit interface:(in another terminal)
    

```bash
streamlit run app.py
```

## Project Architecture Overview

- **Rasa** manages conversation logic and intent classification
    
- **Custom action server** fetches LLM-generated responses
    
- **Streamlit** serves as the interactive frontend interface
    
## Contributing

Community contributions are encouraged. Feel free to open issues or submit pull requests to improve or extend the project.
## License

This project is distributed under the **MIT License**.
