Here is the complete code with a working example to generate a sentence using the `keytotext` library and the `k2t-base` model:

```python
# Install the required library first
# pip install keytotext

from keytotext import pipeline

def generate_sentence_with_keytotext(keywords):
    # Load the pre-trained keytotext model
    nlp = pipeline("k2t-base")
    
    # Generation parameters
    params = {
        "do_sample": True,
        "num_beams": 4,
        "no_repeat_ngram_size": 3,
        "early_stopping": True
    }

    # Generate the sentence
    sentence = nlp(keywords, **params)
    return sentence

# Example usage
if __name__ == "__main__":
    keywords = ["Delhi", "India", "capital"]
    generated_sentence = generate_sentence_with_keytotext(keywords)
    print("Generated Sentence:", generated_sentence)
```

### ✅ How to Use

1. Save this code in a `.py` file.
2. Run `pip install keytotext` in your terminal (if not already installed).
3. Run the script and it will print a natural language sentence generated from the keywords.

### 🔧 Example Output

For the input `["Delhi", "India", "capital"]`, it might output:

```
Generated Sentence: Delhi is the capital of India.
```

Let me know if you want to try it with different keywords or customize the generation!
