<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's how to implement a <strong>basic rule summarizer in four languages</strong> — <strong>Python, Java, C#, and Node.js</strong> — <strong>without using any external APIs</strong>, using only standard libraries or basic tools. Each script uses extractive summarization based on sentence scoring by word frequency.</p>
<hr>
<h2>✅ Assumptions</h2>
<ul>
<li>
<p>Input: Long text of rules (e.g., hostel, library, university).</p>
</li>
<li>
<p>Output: Short summary (top N important sentences).</p>
</li>
<li>
<p>Approach: Tokenize → Remove stopwords → Score sentences → Select top ones.</p>
</li>
</ul>
<hr>
<h2>🔹1. Python (With <code inline="">nltk</code>) ✅</h2>
<p>✅ Already provided above — scroll up.</p>
<hr>
<h2>🔹2. Java (Without External Libraries)</h2>
<pre><code class="language-java">import java.util.*;

public class RuleSummarizer {
    public static void main(String[] args) {
        String text = "All residents must return to the hostel by 10 PM. Visitors are not allowed inside rooms. " +
                      "Noise should be kept to a minimum after 9 PM. Cooking is strictly prohibited in rooms. " +
                      "Cleanliness must be maintained at all times. Hostel warden should be informed of any emergencies.";

        List&lt;String&gt; sentences = Arrays.asList(text.split("\\. "));
        Map&lt;String, Integer&gt; wordFreq = new HashMap&lt;&gt;();

        // Word frequency map
        for (String sentence : sentences) {
            for (String word : sentence.toLowerCase().replaceAll("[^a-z ]", "").split(" ")) {
                if (!isStopWord(word)) {
                    wordFreq.put(word, wordFreq.getOrDefault(word, 0) + 1);
                }
            }
        }

        // Score sentences
        Map&lt;String, Integer&gt; sentenceScores = new HashMap&lt;&gt;();
        for (String sentence : sentences) {
            int score = 0;
            for (String word : sentence.toLowerCase().replaceAll("[^a-z ]", "").split(" ")) {
                score += wordFreq.getOrDefault(word, 0);
            }
            sentenceScores.put(sentence, score);
        }

        // Sort and get top 3
        sentences.stream()
                .sorted((a, b) -&gt; sentenceScores.get(b) - sentenceScores.get(a))
                .limit(3)
                .forEach(System.out::println);
    }

    // Simple stopword checker
    public static boolean isStopWord(String word) {
        String[] stopwords = {"the", "is", "at", "which", "on", "a", "in", "and", "of", "to", "for", "must", "by"};
        return Arrays.asList(stopwords).contains(word);
    }
}
</code></pre>
<hr>
<h2>🔹3. C# (.NET 6 or later)</h2>
<pre><code class="language-csharp">using System;
using System.Collections.Generic;
using System.Linq;
using System.Text.RegularExpressions;

class RuleSummarizer {
    static void Main() {
        string text = "All residents must return to the hostel by 10 PM. Visitors are not allowed inside rooms. " +
                      "Noise should be kept to a minimum after 9 PM. Cooking is strictly prohibited in rooms. " +
                      "Cleanliness must be maintained at all times. Hostel warden should be informed of any emergencies.";

        string[] sentences = text.Split(". ");
        Dictionary&lt;string, int&gt; wordFreq = new();

        foreach (var sentence in sentences) {
            var words = Regex.Replace(sentence.ToLower(), @"[^a-z ]", "").Split(' ');
            foreach (var word in words) {
                if (!IsStopWord(word)) {
                    if (!wordFreq.ContainsKey(word)) wordFreq[word] = 0;
                    wordFreq[word]++;
                }
            }
        }

        Dictionary&lt;string, int&gt; sentenceScores = new();
        foreach (var sentence in sentences) {
            int score = 0;
            var words = Regex.Replace(sentence.ToLower(), @"[^a-z ]", "").Split(' ');
            foreach (var word in words) {
                if (wordFreq.ContainsKey(word)) score += wordFreq[word];
            }
            sentenceScores[sentence] = score;
        }

        foreach (var sentence in sentenceScores.OrderByDescending(s =&gt; s.Value).Take(3)) {
            Console.WriteLine(sentence.Key + ".");
        }
    }

    static bool IsStopWord(string word) {
        var stopwords = new HashSet&lt;string&gt; { "the", "is", "at", "which", "on", "a", "in", "and", "of", "to", "for", "must", "by" };
        return stopwords.Contains(word);
    }
}
</code></pre>
<hr>
<h2>🔹4. Node.js (Pure JavaScript)</h2>
<pre><code class="language-javascript">const text = `All residents must return to the hostel by 10 PM. Visitors are not allowed inside rooms.
Noise should be kept to a minimum after 9 PM. Cooking is strictly prohibited in rooms.
Cleanliness must be maintained at all times. Hostel warden should be informed of any emergencies.`;

const stopwords = new Set(["the", "is", "at", "which", "on", "a", "in", "and", "of", "to", "for", "must", "by"]);
const sentences = text.split(". ").map(s =&gt; s.trim()).filter(s =&gt; s.length &gt; 0);

const wordFreq = {};
sentences.forEach(sentence =&gt; {
    const words = sentence.toLowerCase().replace(/[^a-z ]/g, "").split(" ");
    words.forEach(word =&gt; {
        if (!stopwords.has(word) &amp;&amp; word.length &gt; 0) {
            wordFreq[word] = (wordFreq[word] || 0) + 1;
        }
    });
});

const sentenceScores = sentences.map(sentence =&gt; {
    const words = sentence.toLowerCase().replace(/[^a-z ]/g, "").split(" ");
    let score = 0;
    words.forEach(word =&gt; {
        if (wordFreq[word]) score += wordFreq[word];
    });
    return { sentence, score };
});

// Sort and print top 3
sentenceScores.sort((a, b) =&gt; b.score - a.score);
sentenceScores.slice(0, 3).forEach(item =&gt; console.log(item.sentence + "."));
</code></pre>
<hr>
<h2>📌 Summary</h2>

Language | API-Free | Output | Notes
-- | -- | -- | --
✅ Python | Yes (with nltk) | Text summary | Easiest
✅ Java | Yes | Console | Slightly verbose
✅ C# | Yes | Console | Clean and fast
✅ Node.js | Yes | Console | Light and efficient


<hr>
<p>Would you like all these in a GitHub repo, or do you want GUI/CLI integration next?</p></body></html><!--EndFragment-->
</body>
</html>