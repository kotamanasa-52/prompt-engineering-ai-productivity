# prompt-engineering-ai-productivity
Task 2 - Prompt Engineering and AI Productivity
## Experiment 1: Zero-Shot Prompting

**Prompt:** Classify a customer review as
Positive, Negative, or Neutral.

**Input:** The product is good, but delivery was late.

**Output:** Neutral

**Observation:** The AI classified the review
without receiving any examples.

## Experiment 2: Few-Shot Prompting

**Prompt:** Classify customer reviews using
three given examples.

**Input:** The product is good, but delivery was late.

**Output:** Positive

**Observation:** The AI used the provided examples
to classify the new review.
## Experiment 3: Role-Based Prompting

**Prompt:** Act as an experienced Python teacher and explain Python lists to a beginner.

**Input:** Explain what a Python list is with one simple example.

**Output:** The AI explained Python lists, their properties, and provided a code example.

**Observation:** Assigning a specific role helped generate a beginner-friendly and easy-to-understand explanation.
## Experiment 4: Context-Based Prompting

**Prompt:** Write a professional email using the
provided student background and internship goal.

**Context:** Third-year B.Tech AI & ML student
interested in AI internship opportunities.

**Output:** Generated a professional internship
inquiry email with a subject line and closing.

**Observation:** Providing background information
helped the AI generate a relevant and personalized email.
Write a short explanation of Generative AI.

## Experiment 5: Instruction and Constraint-Based Prompting

**Prompt:** Explain Generative AI using simple English in exactly three sentences, including one real-world application.

**Output:** Generated a three-sentence explanation of Generative AI with ChatGPT as an example.

**Observation:** Clear instructions and constraints helped the AI produce a concise and relevant response in the requested format.

## Experiment 6: Structured Output (JSON)

**Prompt:** Convert student details into valid JSON.

**Input:** Name, course, branch and year.

**Output:**
{
  "name": "Manasa",
  "course": "B.Tech",
  "branch": "AI & ML",
  "year": "Third Year"
}

**Observation:** The AI generated structured data in the requested JSON format.

## Experiment 7: Text Summarization

**Prompt:** Summarize a paragraph in exactly two bullet points.

**Input:** A paragraph explaining Generative AI and its applications.

**Output:** Two concise bullet points covering content generation and real-world applications.

**Observation:** The AI extracted the main ideas and presented them in a shorter, easy-to-understand format.
## Experiment 8: Text Classification

**Prompt:** Classify customer feedback as Positive, Negative, or Neutral.

**Input:** The customer support was helpful and solved my problem quickly.

**Output:** Positive

**Observation:** The AI identified the sentiment of customer feedback correctly.

## Experiment 9: Content Generation

**Prompt:** Generate a short professional LinkedIn post about learning Generative AI.

**Output:** Generated a LinkedIn post describing the learning journey, practical skills and interest in building AI projects.

**Observation:** The AI generated relevant and professional content based on the given instructions.

## Experiment 10: AI-Assisted Coding

**Prompt:** Generate a Python program to find the largest number in a list and explain it.

**Output:** Generated a Python program that finds the largest number using a for loop and if condition.

**Result:** Largest number is 45.

**Observation:** AI helped generate code and explain its working step by step.

## Experiment 11: AI-Assisted Debugging

**Prompt:** Find and correct the error in a Python program and explain it.

**Error:** IndexError – List Index Out of Range.

**Cause:** The loop tried to access an index that was outside the list.

**Correction:** Replaced `range(4)` with `range(len(numbers))`.

**Output:**
10
20
30

**Observation:** AI identified the error, corrected the code and explained the solution.

## Experiment 12: Prompt Evaluation

**Task:** Classify the same customer review using zero-shot and few-shot prompting.

**Zero-shot Output:** Neutral

**Few-shot Output:** Positive

**Evaluation:** Both prompts generated different classifications for the same review.

**Observation:** Prompt design and examples can influence AI responses. The outputs should be evaluated against the actual meaning of the review rather than assuming one is correct.


Conclusion:
This task provided practical knowledge of Prompt Engineering and AI Productivity. I explored zero-shot and few-shot prompting, role-based and context-based prompting, and instruction-based prompting. I also practiced generating structured JSON outputs, summarizing text, classifying customer feedback, and generating content. Additionally, I used AI assistance for Python coding and debugging and evaluated different prompt outputs. Overall, this task helped me understand how effective prompts can improve AI-generated responses and how AI tools can support everyday productivity.
