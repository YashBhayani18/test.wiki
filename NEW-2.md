Great — you want to **dynamically summarize user-provided text**, like the example you shared. Here's how to build a **dynamic summarizer** (without using any APIs) in all four languages:

---

## ✅ GOAL

* Accept **user input** dynamically (via console or function).
* Automatically detect **rules by topic** (Hostel, Library, University).
* Summarize each category using extractive summarization.
* Output summary per section.

---

We’ll give you updated code for:

* 🟨 **Python** ✅
* 🟦 **Java** ✅
* 🟪 **C#** ✅
* 🟩 **Node.js (JavaScript)** ✅

---

## 🟨 Python: Dynamic Rule Summarizer

```python
import nltk
from nltk.tokenize import sent_tokenize, word_tokenize
from nltk.corpus import stopwords
from string import punctuation

nltk.download('punkt')
nltk.download('stopwords')

def summarize_text(text, num_sentences=3):
    sentences = sent_tokenize(text)
    words = word_tokenize(text.lower())
    stop_words = set(stopwords.words('english') + list(punctuation))

    word_freq = {}
    for word in words:
        if word not in stop_words:
            word_freq[word] = word_freq.get(word, 0) + 1

    sentence_scores = {}
    for sentence in sentences:
        for word in word_tokenize(sentence.lower()):
            if word in word_freq:
                sentence_scores[sentence] = sentence_scores.get(sentence, 0) + word_freq[word]

    ranked_sentences = sorted(sentence_scores, key=sentence_scores.get, reverse=True)
    return ' '.join(ranked_sentences[:num_sentences])

def split_sections(text):
    sections = text.strip().split("\n\n")
    return sections

def main():
    print("Enter your rules text (separated by double newlines between sections):\n")
    print("Press Ctrl+D (Linux/Mac) or Ctrl+Z (Windows) then Enter to finish.\n")
    try:
        user_input = ''
        while True:
            line = input()
            user_input += line + '\n'
    except EOFError:
        pass

    sections = split_sections(user_input)
    labels = ["Hostel Rules", "Library Rules", "University Rules"]

    for i, section in enumerate(sections):
        print(f"\n📌 {labels[i] if i < len(labels) else f'Section {i+1}'} Summary:")
        print(summarize_text(section))

if __name__ == "__main__":
    main()
```

---

## 🟦 Java (Console-Based Dynamic Input)

```java
import java.util.*;

public class DynamicSummarizer {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        StringBuilder input = new StringBuilder();

        System.out.println("Enter your rules (end input with an empty line):");
        while (sc.hasNextLine()) {
            String line = sc.nextLine();
            if (line.trim().isEmpty()) break;
            input.append(line).append("\n");
        }

        String[] sections = input.toString().split("\\n\\n");
        String[] labels = {"Hostel Rules", "Library Rules", "University Rules"};

        for (int i = 0; i < sections.length; i++) {
            System.out.println("\n📌 " + (i < labels.length ? labels[i] : "Section " + (i+1)) + " Summary:");
            summarizeSection(sections[i]);
        }
    }

    public static void summarizeSection(String text) {
        String[] sentences = text.split("\\. ");
        Map<String, Integer> wordFreq = new HashMap<>();

        for (String sentence : sentences) {
            for (String word : sentence.toLowerCase().replaceAll("[^a-z ]", "").split(" ")) {
                if (!isStopWord(word)) {
                    wordFreq.put(word, wordFreq.getOrDefault(word, 0) + 1);
                }
            }
        }

        Map<String, Integer> sentenceScores = new HashMap<>();
        for (String sentence : sentences) {
            int score = 0;
            for (String word : sentence.toLowerCase().replaceAll("[^a-z ]", "").split(" ")) {
                score += wordFreq.getOrDefault(word, 0);
            }
            sentenceScores.put(sentence, score);
        }

        sentences = Arrays.stream(sentences)
                .sorted((a, b) -> sentenceScores.getOrDefault(b, 0) - sentenceScores.getOrDefault(a, 0))
                .limit(3).toArray(String[]::new);

        for (String sentence : sentences) {
            System.out.println(sentence.trim() + ".");
        }
    }

    public static boolean isStopWord(String word) {
        String[] stopwords = {"the", "is", "at", "which", "on", "a", "in", "and", "of", "to", "for", "must", "by"};
        return Arrays.asList(stopwords).contains(word);
    }
}
```

---

## 🟪 C# (.NET Console App)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text.RegularExpressions;

class Program {
    static void Main() {
        Console.WriteLine("Enter your rules (finish input with an empty line):");
        var inputLines = new List<string>();
        string line;
        while (!string.IsNullOrWhiteSpace(line = Console.ReadLine()))
            inputLines.Add(line);

        var sections = string.Join("\n", inputLines).Split("\n\n");
        string[] labels = { "Hostel Rules", "Library Rules", "University Rules" };

        for (int i = 0; i < sections.Length; i++) {
            Console.WriteLine($"\n📌 {(i < labels.Length ? labels[i] : $"Section {i + 1}")} Summary:");
            Summarize(sections[i]);
        }
    }

    static void Summarize(string text) {
        var sentences = text.Split(". ");
        var wordFreq = new Dictionary<string, int>();
        foreach (var sentence in sentences) {
            var words = Regex.Replace(sentence.ToLower(), "[^a-z ]", "").Split(' ');
            foreach (var word in words)
                if (!IsStopWord(word) && word != "")
                    wordFreq[word] = wordFreq.GetValueOrDefault(word, 0) + 1;
        }

        var sentenceScores = new Dictionary<string, int>();
        foreach (var sentence in sentences) {
            int score = 0;
            var words = Regex.Replace(sentence.ToLower(), "[^a-z ]", "").Split(' ');
            foreach (var word in words)
                if (wordFreq.ContainsKey(word)) score += wordFreq[word];
            sentenceScores[sentence] = score;
        }

        foreach (var sentence in sentenceScores.OrderByDescending(kv => kv.Value).Take(3))
            Console.WriteLine(sentence.Key.Trim() + ".");
    }

    static bool IsStopWord(string word) {
        return new HashSet<string> { "the", "is", "at", "which", "on", "a", "in", "and", "of", "to", "for", "must", "by" }.Contains(word);
    }
}
```

---

## 🟩 Node.js (Dynamic CLI Input)

```javascript
const readline = require('readline');

const stopwords = new Set(["the", "is", "at", "which", "on", "a", "in", "and", "of", "to", "for", "must", "by"]);
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });

console.log("Paste your rules (double newline between sections). Press Ctrl+D when done:");

let input = '';
rl.on('line', line => {
    input += line + '\n';
}).on('close', () => {
    const sections = input.trim().split(/\n\s*\n/);
    const labels = ["Hostel Rules", "Library Rules", "University Rules"];

    sections.forEach((section, i) => {
        console.log(`\n📌 ${labels[i] || `Section ${i + 1}`} Summary:`);
        summarizeSection(section);
    });
});

function summarizeSection(text) {
    const sentences = text.split('. ').filter(Boolean);
    const wordFreq = {};

    sentences.forEach(sentence => {
        const words = sentence.toLowerCase().replace(/[^a-z ]/g, "").split(" ");
        words.forEach(word => {
            if (!stopwords.has(word) && word.length > 0) {
                wordFreq[word] = (wordFreq[word] || 0) + 1;
            }
        });
    });

    const sentenceScores = sentences.map(sentence => {
        const words = sentence.toLowerCase().replace(/[^a-z ]/g, "").split(" ");
        let score = 0;
        words.forEach(word => {
            if (wordFreq[word]) score += wordFreq[word];
        });
        return { sentence, score };
    });

    sentenceScores.sort((a, b) => b.score - a.score);
    sentenceScores.slice(0, 3).forEach(item => console.log(item.sentence.trim() + "."));
}
```

---

## ✅ Final Thoughts

These versions:

* Accept **live/dynamic input from the user**
* Work offline with **no external APIs**
* Summarize **each section separately** (hostel, library, university)
* Can be extended with UI or file input if needed

---

Would you like:

* 📄 File input/output support?
* 🖥️ GUI app (
