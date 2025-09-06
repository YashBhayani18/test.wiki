<html>
<body>
<!--StartFragment--><html><head></head><body><p>Great — here's a full <strong>rule-based AI sentence generator</strong> implementation in <strong>Java</strong>, <strong>C#</strong>, <strong>Node.js</strong>, and <strong>Python</strong>, as you requested.</p>
<hr>
<h2>✅ Common Input</h2>
<p>We'll assume user input is a string like:</p>
<pre><code>"Library, 8:00, 9:00, NB HALL, 303"
</code></pre>
<p>And you want output like:</p>
<pre><code>The Library is scheduled from 8:00 to 9:00 at NB HALL, 303.
</code></pre>
<hr>
<h2>✅ 1. Node.js (JavaScript)</h2>
<p>Already provided above — repeated here for completeness:</p>
<pre><code class="language-javascript">function isTime(value) {
    return /^\d{1,2}:\d{2}$/.test(value);
}

function capitalizeFirst(str) {
    return str.charAt(0).toUpperCase() + str.slice(1);
}

function generateSentence(input) {
    const parts = input.split(',').map(p =&gt; p.trim());
    let subject = null, startTime = null, endTime = null, locations = [];

    for (let part of parts) {
        if (!subject) subject = capitalizeFirst(part);
        else if (isTime(part) &amp;&amp; !startTime) startTime = part;
        else if (isTime(part) &amp;&amp; !endTime) endTime = part;
        else locations.push(part);
    }

    if (subject &amp;&amp; startTime &amp;&amp; endTime &amp;&amp; locations.length)
        return `The ${subject} is scheduled from ${startTime} to ${endTime} at ${locations.join(', ')}.`;
    else if (subject &amp;&amp; startTime &amp;&amp; endTime)
        return `The ${subject} will run from ${startTime} to ${endTime}.`;
    else if (subject &amp;&amp; startTime)
        return `The ${subject} starts at ${startTime}.`;
    else if (subject &amp;&amp; locations.length)
        return `The ${subject} will take place at ${locations.join(', ')}.`;
    else
        return `Event: ${parts.join(', ')}`;
}

// Test
console.log(generateSentence("Library, 8:00, 9:00, NB HALL, 303"));
</code></pre>
<hr>
<h2>✅ 2. Python</h2>
<pre><code class="language-python">import re

def is_time(value):
    return re.match(r'^\d{1,2}:\d{2}$', value.strip()) is not None

def capitalize_first(s):
    return s[0].upper() + s[1:] if s else s

def generate_sentence(input_str):
    parts = [p.strip() for p in input_str.split(',')]
    subject = None
    start_time = None
    end_time = None
    locations = []

    for part in parts:
        if not subject:
            subject = capitalize_first(part)
        elif is_time(part) and not start_time:
            start_time = part
        elif is_time(part) and not end_time:
            end_time = part
        else:
            locations.append(part)

    if subject and start_time and end_time and locations:
        return f"The {subject} is scheduled from {start_time} to {end_time} at {', '.join(locations)}."
    elif subject and start_time and end_time:
        return f"The {subject} will run from {start_time} to {end_time}."
    elif subject and start_time:
        return f"The {subject} starts at {start_time}."
    elif subject and locations:
        return f"The {subject} will take place at {', '.join(locations)}."
    else:
        return f"Event: {', '.join(parts)}"

# Test
print(generate_sentence("Library, 8:00, 9:00, NB HALL, 303"))
</code></pre>
<hr>
<h2>✅ 3. Java</h2>
<pre><code class="language-java">public class RuleBasedAI {

    public static boolean isTime(String value) {
        return value.matches("\\d{1,2}:\\d{2}");
    }

    public static String capitalizeFirst(String str) {
        if (str == null || str.isEmpty()) return str;
        return str.substring(0, 1).toUpperCase() + str.substring(1);
    }

    public static String generateSentence(String input) {
        String[] parts = input.split(",");
        String subject = null, startTime = null, endTime = null;
        StringBuilder locations = new StringBuilder();

        for (String part : parts) {
            part = part.trim();
            if (subject == null) {
                subject = capitalizeFirst(part);
            } else if (isTime(part) &amp;&amp; startTime == null) {
                startTime = part;
            } else if (isTime(part) &amp;&amp; endTime == null) {
                endTime = part;
            } else {
                if (locations.length() &gt; 0) locations.append(", ");
                locations.append(part);
            }
        }

        if (subject != null &amp;&amp; startTime != null &amp;&amp; endTime != null &amp;&amp; locations.length() &gt; 0) {
            return String.format("The %s is scheduled from %s to %s at %s.", subject, startTime, endTime, locations);
        } else if (subject != null &amp;&amp; startTime != null &amp;&amp; endTime != null) {
            return String.format("The %s will run from %s to %s.", subject, startTime, endTime);
        } else if (subject != null &amp;&amp; startTime != null) {
            return String.format("The %s starts at %s.", subject, startTime);
        } else if (subject != null &amp;&amp; locations.length() &gt; 0) {
            return String.format("The %s will take place at %s.", subject, locations);
        } else {
            return "Event: " + input;
        }
    }

    public static void main(String[] args) {
        String input = "Library, 8:00, 9:00, NB HALL, 303";
        System.out.println(generateSentence(input));
    }
}
</code></pre>
<hr>
<h2>✅ 4. C#</h2>
<pre><code class="language-csharp">using System;
using System.Text.RegularExpressions;

class RuleBasedAI
{
    static bool IsTime(string value)
    {
        return Regex.IsMatch(value.Trim(), @"^\d{1,2}:\d{2}$");
    }

    static string CapitalizeFirst(string str)
    {
        return string.IsNullOrEmpty(str) ? str : char.ToUpper(str[0]) + str.Substring(1);
    }

    static string GenerateSentence(string input)
    {
        var parts = input.Split(',');
        string subject = null, startTime = null, endTime = null;
        var locations = new System.Collections.Generic.List&lt;string&gt;();

        foreach (var raw in parts)
        {
            var part = raw.Trim();
            if (subject == null)
                subject = CapitalizeFirst(part);
            else if (IsTime(part) &amp;&amp; startTime == null)
                startTime = part;
            else if (IsTime(part) &amp;&amp; endTime == null)
                endTime = part;
            else
                locations.Add(part);
        }

        if (subject != null &amp;&amp; startTime != null &amp;&amp; endTime != null &amp;&amp; locations.Count &gt; 0)
            return $"The {subject} is scheduled from {startTime} to {endTime} at {string.Join(", ", locations)}.";
        else if (subject != null &amp;&amp; startTime != null &amp;&amp; endTime != null)
            return $"The {subject} will run from {startTime} to {endTime}.";
        else if (subject != null &amp;&amp; startTime != null)
            return $"The {subject} starts at {startTime}.";
        else if (subject != null &amp;&amp; locations.Count &gt; 0)
            return $"The {subject} will take place at {string.Join(", ", locations)}.";
        else
            return $"Event: {input}";
    }

    static void Main()
    {
        string input = "Library, 8:00, 9:00, NB HALL, 303";
        Console.WriteLine(GenerateSentence(input));
    }
}
</code></pre>
<hr>
<h2>✅ Summary</h2>

Language | Function Name | Ready to Use?
-- | -- | --
Node.js | generateSentence() | ✅
Python | generate_sentence() | ✅
Java | generateSentence() | ✅
C# | GenerateSentence() | ✅


<hr>
<h2>🚀 Next Steps</h2>
<ul>
<li>
<p>Want to support dates like "Monday", "12 Sept", etc.? I can help you extend it.</p>
</li>
<li>
<p>Want to generate <strong>multiple sentence styles</strong> (e.g., variation/randomized phrasing)? That's also doable.</p>
</li>
</ul>
<p>Let me know what you’d like to add next.</p></body></html><!--EndFragment-->
</body>
</html>