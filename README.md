def get_chatbot_response(user_input):
    """
    Processes the user's input and returns a predefined response.
    This is the core logic using if-elif-else (Key Concept: if-elif).
    """
    # Convert input to lowercase to make the matching case-insensitive
    processed_input = user_input.lower().strip()

    if processed_input == "hello":
        return "Hi!"
    elif processed_input == "how are you":
        return "I'm fine, thanks! I'm a simple rule-based chatbot."
    elif processed_input in ["bye", "goodbye", "exit"]:
        # The main loop handles the actual termination, but we return the message here
        return "Goodbye!"
    else:
        return "I'm sorry, I only know how to respond to 'hello', 'how are you', and 'bye'."

# Main program loop (Key Concept: loops, input/output)
print("🤖 Basic Chatbot")
print("Type 'hello', 'how are you', or 'bye' to talk to me.")
print("-" * 30)

while True:
    # Get user input (Key Concept: input/output)
    user_input = input("You: ")

    # Check for exit condition
    if user_input.lower().strip() in ["bye", "goodbye", "exit"]:
        print("Chatbot:", get_chatbot_response(user_input))
        break # Exit the while loop
    
    # Get and print the chatbot's response
    response = get_chatbot_response(user_input)
    print("Chatbot:", response)
