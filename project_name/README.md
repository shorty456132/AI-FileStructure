# Project Documentation

## Working with claude to build out a local llm using best practices?

# File Structure
- src/ 
    - **organize this carefully. Its the heart of the project!**
    - src/main.py
        - main entry point for the app. It should be 
        relatively simple and mainly coordinate between different components rather than containing complex logic 
    - src/chat/
        - contains all the code specifically related to managing conversations. 

- data/
    - data/raw/
        - contains data exactly as you receive it, never modified.
    - data/processed/
        - contains data that has been cleaned, formatted, or transformed in some way.
    - data/external
        - **data that comes from outside the project**
        - pre-trained models downloaded from huggingface. 
        - helps separte what was created vs. what was downloaded.
- config/
    - **allows you to change how your application behaves without modifying the code
    - try using yaml over json