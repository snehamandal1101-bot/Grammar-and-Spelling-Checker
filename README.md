import ollama

client = ollama.Client()

def correct_text(input_text: str) -> str:
    
    prompt = f"You are a grammer and spelling checker, review the following text and return ONLY the fully corrected version with brief explanations.\"{input_text}\""

    try:
        
        response = client.generate(
            model='gemma3:1b',  
            prompt=prompt,
            stream=False
        )
        
        corrected_text = response['response'].strip()
        return corrected_text
    except Exception as e:

        print(f"An error occurred: {e}")
        return"input_text" 

text_with_errors = "i my name Haimanti Mandal."
corrected_result = correct_text(text_with_errors)

print(f"Original Text: {text_with_errors}")
print(f"Corrected Text: {corrected_result}")
