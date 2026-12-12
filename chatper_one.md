# Forward Deployed Engineering Full Course #1: Complete Notes

> **Video:** Forward Deployed Engineering Full Course | GENAI Full Course | FDE Full Course #1
> **Channel:** Coder Army
> **Length:** about 1 h 21 min
> **Language of the video:** Hindi (these notes are in English)
> **Link:** https://www.youtube.com/watch?v=kBM5UXRbo3U

---

## Table of Contents

1. [Introduction to the Series (0:00)](#1-introduction-to-the-series-000)
2. [The Customer Support Problem: What an FDE Actually Does (1:36)](#2-the-customer-support-problem-what-an-fde-actually-does-136)
3. [Solution 1: Rule-Based AI Chatbot (7:02)](#3-solution-1-rule-based-ai-chatbot-702)
4. [Solution 2: Machine Learning (Classification) (10:27)](#4-solution-2-machine-learning-classification-1027)
5. [Solution 3: A Modern LLM, plus Context (15:44)](#5-solution-3-a-modern-llm-plus-context-1544)
6. [Official Definition of a Forward Deployed Engineer (20:37)](#6-official-definition-of-a-forward-deployed-engineer-2037)
7. [The Origin of AI: Alan Turing's Question (23:57)](#7-the-origin-of-ai-alan-turings-question-2357)
8. [The Turing Test (29:20)](#8-the-turing-test-2920)
9. [McCarthy and the Term "Artificial Intelligence" (32:54)](#9-mccarthy-and-the-term-artificial-intelligence-3254)
10. [Rule-Based AI in Depth (34:05)](#10-rule-based-ai-in-depth-3405)
11. [ELIZA: An Early Rule-Based Chatbot (39:43)](#11-eliza-an-early-rule-based-chatbot-3943)
12. [Machine Learning in Depth (43:00)](#12-machine-learning-in-depth-4300)
13. [What Is a "Model"? (47:45)](#13-what-is-a-model-4745)
14. [Limitations of Machine Learning: Feature Engineering (48:49)](#14-limitations-of-machine-learning-feature-engineering-4849)
15. [Neural Networks (50:56)](#15-neural-networks-5056)
16. [AI vs ML vs Neural Networks vs Deep Learning (57:08)](#16-ai-vs-ml-vs-neural-networks-vs-deep-learning-5708)
17. [Neural Networks for Images (CNN) vs Text (RNN, LSTM) (57:42)](#17-neural-networks-for-images-cnn-vs-text-rnn-lstm-5742)
18. [Why Human Language Is So Hard for AI (1:00:06)](#18-why-human-language-is-so-hard-for-ai-10006)
19. [Statistical Language Models and N-grams (1:03:53)](#19-statistical-language-models-and-n-grams-10353)
20. [RNN: Sequence Processing (1:08:06)](#20-rnn-sequence-processing-10806)
21. [2017: "Attention Is All You Need" and Transformers (1:12:11)](#21-2017-attention-is-all-you-need-and-transformers-11211)
22. [The Post-GPT Era: ChatGPT and LLMs (1:16:44)](#22-the-post-gpt-era-chatgpt-and-llms-11644)
23. [Why AI Took So Long: Hardware Limits (1:18:12)](#23-why-ai-took-so-long-hardware-limits-11812)
24. [What GPT Stands For (1:19:46)](#24-what-gpt-stands-for-11946)
25. [Wrap-up and What Comes Next (1:20:17)](#25-wrap-up-and-what-comes-next-12017)
26. [Quick Revision Summary](#26-quick-revision-summary)

---

## 1. Introduction to the Series (0:00)

- This is the **first video** of a brand-new Coder Army series on **Forward Deployed Engineering (FDE)**.
- After this video you should understand:
  - What a Forward Deployed Engineer is
  - What their responsibilities are
  - What is actually expected of you in this role
- The FDE role is mainly about **Artificial Intelligence / GenAI**, and the series covers it **in depth, from beginner to advanced**.
- **Prerequisites:**
  - Only knowledge of **any one programming language** (C++, Java, Python, JavaScript, etc.).
  - Some idea of **development** (how backend and frontend work) is helpful, but **not required**. You can learn it in parallel.
- **Teaching approach:** everything taught from **first principles**, and every concept is questioned.
- **Promise:** after this series, any doubt about GenAI or FDE will be solved, you'll be **industry ready**, and you'll feel confident in the AI era, where a new model launches every day and creates **FOMO**.

---

## 2. The Customer Support Problem: What an FDE Actually Does (1:36)

### The scenario
- Imagine an **e-commerce company** with many active users.
- Every day many users raise **support queries**. (The speaker says 500 at first and later says **50,000 per day**. The point is: a very large number.)
- Typical support queries (like on Amazon):
  - "Where is my order?"
  - "Why is there so much delay? I placed my order 3 days ago."
  - "Why haven't I received a shipment email yet?"
  - "I received the wrong product."
  - "Can I return my product after 15 days?"

### The current setup
- The company has hired many **Support Executives** (humans) to resolve these queries.
- Problems with this:
  - A **huge team** is needed: salaries, infrastructure, management.
  - **Most queries are trivial**, e.g. just telling the tracking status, or information that is **already on the website**.

### The management's "requirement"
- Management decides: "We can't handle so many support executives. **We need an AI chatbot** to handle support queries instead of humans."
- **You, as a Forward Deployed Engineer**, are called in and given this problem: *"Integrate an AI chatbot that can resolve all users' queries."*
- Your job: **convert this requirement into a final product**.

### Step 1: Question the requirement
- Ask yourself: **Does the company literally need an "AI chatbot"?**
- **Answer: No.** A company cares about a **business outcome**, not a chatbot.
- **The business outcome:** customers' queries should get **resolved on time**.

### The real problems the company faces
1. **Waiting queues.** If you hire 100 executives and all 100 are busy on calls, every other caller goes into a **waiting queue**.
2. **Important cases get buried.** Executives spend all day on simple, "dummy" queries (details already on the website), so a **very important query or case can get lost**.
3. **Limited working hours.** Humans have fixed hours, but customers can have problems **at any time** (late night, early morning).
4. **Cost and repetition.** Paying many salaries for **manual, repetitive work**.
- A chatbot could also work **24/7**.

### The properly framed requirement
> **"Reduce the time required to resolve customer problems without reducing accuracy and customer trust."**

- The original "build an AI chatbot" was **not a requirement at all**. It was a **vague statement** that told us nothing (what kind of chatbot? what features?).
- As an FDE, you converted a **vague requirement** into a **proper, ordered requirement**.
- Goal: a **win-win**: customers' trust is maintained **and** accuracy is maintained.

Next step: **find the solution.**

---

## 3. Solution 1: Rule-Based AI Chatbot (7:02)

### How it works
- It **matches exact strings** in the user's query.
- Example rules:

| If the query contains… | Then… |
|---|---|
| `"order status"` | Take the user to the **Order Tracking Screen** |
| `"refund"` | Display the company's **Refund Policy** |
| `"cancellation"` | Display the **Cancellation Policy** / terms and conditions |

### Where you see this in real life
- Many websites have chatbots with **no typing option**, only a **predefined set of buttons** (Order Status, Refund, Cancellation), each mapped to a fixed answer.
- **Problem:** very **annoying** for users. They want to say what's on their mind (e.g. "there's an issue with my order") but can only pick from predefined keys. This makes customers **dissatisfied** and **breaks their trust**.
- (The speaker asks viewers to name such apps in the comments.)

### Even with a free-text box, it fails
- If the user types "What is my order status?", the algorithm finds the string `order status`. It works.
- But it **only works if the user uses that exact keyword**. The same question can be asked many ways:
  - "What is the **status of my order**?"
  - In Hindi: "Mere order ka kya status hai?" / "Mera order kahan tak pahuncha?"
  - "Why have I not received my order?"
- You'd keep adding rules one by one, handling **edge cases** forever.

### Key insight about human language
- There are **many ways to say the same thing**.
- **Context changes** with every sentence.
- You **cannot write infinite rules**. However many rules you write, there will always be an edge case your chatbot has no rule for.
- **Conclusion: the rule-based AI fails completely here.**

---

## 4. Solution 2: Machine Learning (Classification) (10:27)

> Note: Machine learning is **not a prerequisite** for this course, and the course won't go deep into ML. The focus is the **GenAI part** of AI. You only need the **intuition** of how ML works.

### Classification: the intuition
- Instead of a chain of rules, build a **model** and **train it on preset data**.
- Create **categories** (think of them as labels or keywords):
  - Order Status
  - Refund
  - Cancellation
  - Damaged Product
- Show the model **many example questions for each category**. This is called **training data**.
  - Order Status examples: "Where is my order?", "Mera order kahan hai?", "Why have I not received my order?"
  - Do the same for Refund, Cancellation, and Damaged Product.
- After training, when a **new question** comes, the model can **classify** it into one of the categories.

### Real-life example: Spam filtering
- **Gmail's spam filter** uses a model behind the scenes to decide if an incoming mail goes to the **inbox** or to **spam**.
- (Many students built spam-filter projects back when ML was trending, before GenAI.)
- Why not rule-based? You could write rules like "if mail contains *free money*, *$$$*, or *lottery*, mark it spam". But **spammers are smart**. They'll change keywords or the way they write and **fool the rule-based system**.
- The ML approach: show the model many mails labeled **spam** and **not spam**. This is called **labeled data**. Once trained, it can categorize any new mail.

### What improved
- Now we can **understand the user's lines**: different phrasings of the same intent ("Where is my order?", "Mera order kahan hai?", etc.) all map to **Order Status**.

### What's still missing
- A classification model **does not generate text**. It only **classifies**, and you can take a decision based on that class.
- It can redirect to the order status page or show the refund policy, but it **can't produce a good, human-sounding response**.
- We want the chatbot to:
  - Understand the query
  - **Perform an action** on the user's behalf
  - Give a **good output**, e.g. *"Your order has already been shipped. It will be delivered within 3 days."*
- For that we need a model that can **generate natural language** (English, Hindi, etc.).

---

## 5. Solution 3: A Modern LLM, plus Context (15:44)

### Using a general-purpose LLM
- Integrate a **modern LLM** (ChatGPT, Claude, Gemini, Grok, DeepSeek, etc.) with the e-commerce app.
- (Later in the series you'll see these products are **not just an LLM**; there's more to them. For now, treat them as LLMs.)
- LLMs give very good **generated responses**. Ask "Where is my order?" and the answer is far better.

### The new problem: confident wrong answers
- User asks: **"Can I return my order after 15 days?"**
- LLM replies: *"Yes, sure! You can return your order within 30 days."*
- But the **real return policy is only 7 days**.
- Why did it say this? A general-purpose LLM **doesn't know your company's internal details**:
  - Return policy, refund policy, cancellation policy
  - What your order tracking screen shows, etc.
- So it **generated a random answer**.

### A good and bad property of LLMs
- LLMs **always give an output**. Ask anything on ChatGPT or Claude and you'll get **some answer**, without it checking whether the answer is right or wrong.
- They try to give **confident answers**. (Why and how will be covered later in the series.)
- A wrong answer can cause **big losses**: tomorrow a customer will say, *"Your own chatbot told me I can return within 30 days!"*

### The fix: give the LLM context
- We **cannot use a modern LLM directly**. We must give it **context about our company**.

```
                ┌──────────────────────────┐
 User Query ───▶│                          │
 Company Policy▶│        LLM MODEL         │───▶ Better, accurate response
 Order Status ─▶│                          │
 Previous Conv.▶│                          │
                └──────────────────────────┘
```

- Earlier we sent **only the user's query**, and the LLM answered anything it liked, because it had no context of internal policies.
- Now, along with the query, we feed:
  1. **Company policies** (e.g. return policy = 7 days)
  2. **The user's order status**
  3. **The previous conversation** with this user
- With all this context, the LLM can generate a **much better response**.

### The FDE journey recap
- The company asked for "an AI chatbot".
- You checked step by step:
  - Will a **rule-based** chatbot work? No.
  - Will a **machine learning** model work? Not enough.
  - Do we need an **LLM**? Yes, **with context**, because they want queries resolved properly with **human-like responses**.
- Going from the **actual problem** to a **production-ready solution** is **the job of a Forward Deployed Engineer**.

---

## 6. Official Definition of a Forward Deployed Engineer (20:37)

### What "Deployed" means here
- Normally, as a CS engineer, "deploy" means **uploading your application to a server**.
- **Here it means something else:** **you, the engineer, are deployed (placed) into an environment where a real problem exists.**
  - Example: a company needs an AI chatbot because its humans handle support queries all day. Bringing you into **that environment** = deploying you.
- You work **closely with customers, operations, and management**:
  1. Understand their **raw requirement**
  2. Turn it into an **ordered requirement**
  3. **Pitch** a final solution
  4. **Code** it
  5. Get it **deployed to production**

### Official definition
> **A Forward Deployed Engineer works closely with customers, clients, departments, and operational teams. The engineer observes the actual workflow, understands the constraints, builds the solution, and helps put it into real use.**

### What "Forward" means
- In most companies, engineers work **inside a product**:
  - A **product person** makes product decisions (what new things to build).
  - The product person creates a **proper ticket** describing exactly how to do the work.
  - A **developer** just **implements** what's in the ticket with code and deploys it.
- A normal engineer is **never given a vague requirement** like "build an AI chatbot".
- An **FDE's job is more than implementing an idea**:
  - **Framing** the idea
  - Converting a **raw idea** into an **ordered requirement**
  - **Pitching a good solution** that's useful for **customers, management, and operations**
  - Then building it

### Why FDE work is mostly AI work today
- Every company wants to **automate** itself and **onboard new tools**.
- You'll hear names like **LLMs** and **SLMs** (Small Language Models). No need to panic: the series covers all of them in depth.

---

## 7. The Origin of AI: Alan Turing's Question (23:57)

> To understand GenAI, we must first go back in time and see **how we got here**.

### The question (1950)
> **"Can a machine perform a task that requires actual human intelligence?"**
> Asked by **Alan Turing in 1950**. AI discussion started from then.

### Why computers were invented
- Computers were invented to **compute**, to perform **calculations**.
- A **calculator** is our first computer: input `2 + 2`, output `4`.
- It gives that output because we gave it **instructions** with a **predefined output**.

### Evolution of programming languages
- As computers were built, **programming languages** were created to **give instructions** to computers (to convey a message).
- Journey: **binary**, then **low-level languages**, then **high-level languages** (C++, Java, Python, JavaScript).
- Concepts created: **variables, loops, conditionals (if-else), recursion**, and the whole of **Data Structures and Algorithms**. All of it just to instruct computers.

### What all traditional computing had in common
| Property | Meaning |
|---|---|
| **Input was clear** | Well-defined input |
| **Deterministic** | Every instruction has a **predefined output** (2 + 2 is always 4, 2 + 3 is always 5) |
| **Instructions precisely defined** | Every line, loop, variable, and data structure is defined with rules (the language's semantics) |

### But human intelligence is complicated
Humans can:
- Understand **different languages**
- Understand **sarcasm**
- Understand **emotions** (when someone is angry or happy)
- **Solve unfamiliar problems** never seen before
- **Make decisions from incomplete data**
- **Explain ideas**, tell **stories**, write **songs and poems**, **dance**, and much more

All of this together = **human intelligence**.

### Can we teach a computer human intelligence?
- A computer understands anything you write in a programming language, because it can **convert it to binary** and run it.
- So **if we could express human intelligence as a set of instructions**, we could give it to a computer.
- **Problem:** we **haven't even been able to define or describe human intelligence ourselves.**

### "Can machines think?"
- Turing's famous question in simple words: **"Can machines think?"**
- To answer it, we first need to define **"think"**, and we can't.
- Even among humans, we **can't directly observe someone's thoughts**. We observe their **behaviour** and **perceive** how intelligent they are.

---

## 8. The Turing Test (29:20)

- Turing replaced the **philosophical** question with a better, more **mathematical** one:
> **Can a machine communicate so well that a person can't tell it's a machine and not a human?**
- This is the famous **Turing Test**.
- Movie recommendation: **"The Imitation Game"** is about Alan Turing.

### The experiment
```
   ┌────────────┐        ┌────────────┐
   │  Room 1    │        │  Room 2    │
   │  MACHINE   │        │  HUMAN     │
   └─────┬──────┘        └─────┬──────┘
         │   text (terminal)    │
         └──────────┬───────────┘
                    │
             ┌──────▼──────┐
             │  EVALUATOR  │  (a human)
             └─────────────┘
```
- **Two rooms**: one has a machine (the smartest available computer), the other has a human.
- Outside both rooms sits another human, the **Evaluator**.
- The evaluator **doesn't know** which room has the machine and which has the human.
- Communication is **only through text** (a terminal), since the machine can't talk by voice.
- The evaluator asks both questions; both reply via the terminal.
- **If the evaluator can't tell which is the machine**, the machine **passes the Turing Test** and is considered **intelligent**.

### What the Turing Test proves
- **However you define intelligence doesn't matter**: the machine is considered intelligent **even if it is only mimicking intelligence.**

### Mimicking: modern LLMs
- Today's LLMs (ChatGPT, Claude, Gemini) also **mimic intelligence**.
- They **don't actually feel emotions**, but they make you feel that they understand your pain.
- Many people chat with them like a **friend** and share their sorrows.
- They're built to **convince** you they understand, but **they don't feel anything**. They're just **mimicking intelligence and emotions**.
- **The philosophical question:** if something mimics intelligence so well that you **can't tell the difference**, is it intelligent? It's as **philosophical** as it is **mathematical**.

### Convincing is not the same as correct
- To fool the evaluator, both must give **convincing answers**.
- **A convincing answer is not always a correct answer.**
- Humans do this too (in vivas and interviews!).
- Modern LLMs also give convincing answers that **may not be correct**. That's why ChatGPT shows: *"This model can make mistakes."*

---

## 9. McCarthy and the Term "Artificial Intelligence" (32:54)

- By around **1955**, **John McCarthy and team** first used the term **"Artificial Intelligence"** in a **workshop**. They **coined the term**; nobody had used it before.

### Two meanings of "artificial"
1. **Not natural.** Our intelligence is **natural** (we got it from nature); this intelligence is **artificial** (man-made).
2. **Fake.** Like "real Nike shoes vs artificial (fake) shoes".
- Either way: **even if it's fake, it's still intelligence.** It mimics so well you can't tell the difference. It depends on how you define intelligence, thinking, or emotion.

### AI becomes a field
- Once coined, AI got the status of a **separate field within Computer Science**.
- **AI boomed**: lots of research began, and everyone started trying to make machines intelligent.

---

## 10. Rule-Based AI in Depth (34:05)

- The **first and most basic form** of AI (the same idea as Solution 1 for the chatbot).

### Example 1: Voting eligibility
```text
if age < 18:
    print("Not eligible to vote")
else:
    print("Eligible to vote")
```
- An **if-else** statement is **a rule**.
- Is this intelligence? A user may feel "this software is intelligent, it told me whether I can vote". But it's just **predefined rules**.
- **With rules you can mimic intelligence.**

### Example 2: Device troubleshooting
```text
if device does not turn on AND battery percent == 0:
    recommend "Charge your device"
```
- The user thinks whoever recommended this is **smart and intelligent**.
- Behind the scenes it's just **rules like if-else**.
- **Joke about early AI:** "If you look behind early AI, you'll find a **giant if-else ladder**."

### Two components of rule-based AI
**1. Facts (factual statements):**
- Order is returnable
- Order is damaged
- Order was delivered 3 days ago

**2. Rules:**
```text
IF product delivered within 7 days
AND order is damaged
AND product is returnable
THEN user is eligible for a return / reimbursement
```
- Checking against facts: delivered within 7 days? **Yes** (3 days ago). Damaged? **Yes**. Returnable? **Yes**.
- With the **AND operator**, you enter the `if` block **only if all conditions are true**. So the product is returnable.
- A user who says "I want to return my product and get a refund" will feel the chatbot is **very intelligent**, a **"reasoning model"** that's actually thinking.
- But internally it's just **following a set of rules**.

### Biggest problem: Natural Language Processing (NLP)
- **Processing natural language (NLP)** is the huge problem for rule-based AI, and in fact for the whole field of AI.
- **Human language is complicated.**
- **No user gives input in a neat format.** Nobody types JSON like:
```json
{ "returnable": true, "damaged": true }
```
- Users write simple English: *"I want to return my order"*, sometimes angrily: *"RETURN MY ORDER!"*, sometimes politely.
- Your job is to **understand that line**, and rule-based AI **fails** because it only works on **predefined rules**. However many rules you write for a language, they'll **always fall short**.

---

## 11. ELIZA: An Early Rule-Based Chatbot (39:43)

- **ELIZA** was a very famous early chatbot (**1960s**) that replied in a very **human-like** way.

### Sample conversation
| User | ELIZA |
|---|---|
| I am feeling unhappy. | Why are you feeling unhappy? |
| My friends do not understand me. | Why do you think your friends do not understand you? |
| They never listen to me. | Can you tell me more about them? |

### How did a 1960s chatbot talk like today's LLMs?
- **ELIZA was completely rule-based AI.** Rules were programmed, for example:
  - If the user says **"I am feeling ___"** (unhappy, happy, sad, angry), reply **"Why are you feeling ___?"** and fill in the blank. That's it.
  - If the user says "My friends do not understand me", reply with an **interrogative** ("Why do you think…?").
  - If the user says "They never…", reply "Can you tell me more about them?", so it feels like **she wants to know more and is talking like a human**.
- A person feels they're talking to a **reasoning model with real intelligence**, but it's **mimicking intelligence**.

### The lesson
- At first this seems a **stupid idea** ("this isn't AI at all!"). The speaker thought so too.
- But we're wrong, because **how you define intelligence matters**. We have **no official definition**; we judge intelligence by **behaviour and experience**.
- If a model **mimics that behaviour exactly**, point to point, copy to copy, won't you call it intelligent? What difference remains between a model and a human once it **passes the Turing Test**?
- ELIZA is simple (you could build it in **10 minutes**) but it's a great example of **intelligence in general**.
- **ELIZA reminds us of today's latest models.** ChatGPT, Claude, etc. are **thousands of times more capable**, but they also **mimic intelligence** (by our definition). **They aren't aware; they don't feel; they just mimic.**

### Limitations of rule-based models (recap)
- **Can't process natural language**, and humans prefer to talk in natural language.
- Chatbots were **very hard** to build. You could build ELIZA-like bots for limited replies, but soon you'd feel **"it's not reasoning, it's giving repetitive answers."**

---

## 12. Machine Learning in Depth (43:00)

- ML is a **branch of AI**. It has many types: **Supervised Learning, Unsupervised Learning**, etc.

### Why ML? Rules can be infinite
- Teaching a machine what a **dog** is with rules:
  - Dogs have **4 legs**
  - Dogs have **fur**
  - Dogs have **2 ears**
  - Dogs have a **tail**
- But these are also true for **wolves, cats**, and most animals. So you add more rules: dogs **bark**, their **face structure** looks like this…
- But **different breeds** look very different (a tiny Chihuahua vs a **Great Dane**). You'll end up with **too many rules**.

### ML idea: teach the machine like a child
- How does a **small child** learn what a dog looks like? By seeing **many dogs**: in photos, real life, movies, hearing parents say "this is a dog", across **varieties of breeds**. Slowly the **brain gets trained**, and later the child can classify any new dog, of any breed.
- Similarly, show the machine **many photos**. This is **training data**.

### Supervised learning
- Show **images of dogs and cats**, **labeled** ("this is a dog", "this is a cat").
- **Labeled data** = each image has its correct label written on it.
- The model sees these images **again and again**, learns, and **updates its parameters**.
  - (For depth on **parameters** and how they're updated, study ML classification and supervised/unsupervised models. Not needed for GenAI; we only need the **intuition**.)
- You can show **millions of photos**.
- Once **trained** (optimized or tuned to recognize dogs and cats), show it a **new image**. This is **test data**.
  - **Training data:** used to train the model
  - **Test data:** new, unseen data to check the trained model
- The model answers with some **accuracy**, e.g. *"I'm **93%** sure this is a dog."*
- **Supervised learning = data is labeled** (we supervise it by telling it what a dog and a cat are).

### Unsupervised learning
- Data is **unlabeled**.
- The model sees many unlabeled images and **groups them by similarities**: Group 1, Group 2, Group 3, and so on.
- It's called **unsupervised** because we **didn't supervise** it; the training data was unlabeled.

---

## 13. What Is a "Model"? (47:45)

- Many people get confused by the word **"model"** in AI.
- **A model is just like a function: it takes an input and gives an output. That's it.**

```
   Input ──▶ [ MODEL ] ──▶ Output
```

- This holds for any ML or AI model, **including today's LLMs**: you give a **prompt** (input) and get a **response** (output).
- Inside, a model has **parameters**, which it **adjusts**. This adjustment is called **tuning** the model; it gets better by learning.
  - Example: trained on dog/cat data, so when it sees a new image it says "this is definitely a dog / cat".
- There's no real "definitely": it gives a **percentage** (confidence). The higher, the better. **95% sure** means very good efficiency.

---

## 14. Limitations of Machine Learning: Feature Engineering (48:49)

### Needs a lot of human intervention
- To a computer, an image is just a **set of pixels**. It can observe pixels and their **density**, nothing else. It doesn't have eyes like us.
- Show a raw dog image to an ML model and it **won't understand anything**.

### Feature engineering
- **Feature engineering** = telling the model **what to focus on** in an image.
- Example (recognizing a face): *"Observe which pixels are darker. They might be **eyes**. And those dark pixels should be **close to each other**, which suggests a pair of eyes."*
- Without such guidance, the model can't understand the raw image.
- The **human becomes a complete guide** for the ML model.

### Problems
1. **Too much feature engineering** needed.
2. **Humans make mistakes**, and those mistakes are **reflected in the model**.
3. **Hard to scale.** A dog-vs-cat model **won't work for anything else** (e.g. human faces). To recognize faces you must **train it again** with human-face training data.

### The bigger issue
- In ML, **humans show the patterns** ("this is how dogs look, this is how cats look"). Even in unsupervised learning, we give it lots of data so it can group things.
- **But what about complex problems where even humans can't form a pattern?** How do we train a machine for those?
- Answer: **Neural Networks**.

---

## 15. Neural Networks (50:56)

- Called **"neural" networks** because they work like the **neurons in your brain**; they try to **mimic** them.

### Example: Is a support ticket urgent or not?
Possible variables (there could be many more):

| Variable | Meaning |
|---|---|
| **x1** | Text contains the word **"urgent"** |
| **x2** | Contains **"payment failed"** |
| **x3** | Customer **attempted to reach support multiple times** |
| **x4** | Customer **account is locked** (can't log in) |

- Urgency depends on **all of these**, each to some degree.
- A **pattern** is really just a **mathematical formula**. So:

$$
z = w_1 x_1 + w_2 x_2 + w_3 x_3 + w_4 x_4
$$

- **z** = urgency
- **w1, w2, w3, w4** = **weights** (how much each variable matters). Initially **unknown**.
- As humans, **we can't observe this pattern** (we don't know the weights).
- **The neural network finds the pattern**:
  - The result is passed through a **function** (through the neural network).
  - The network **adjusts the weights again and again** until it finds the exact pattern, i.e. the weight of x1, x2, x3, x4 in deciding urgency.

### How does it find the weights?
- Show it **lots of data**: all past records (e.g. **millions of records**).
- It observes how often "urgent" appeared, when payment failed, when the user reached out multiple times, when the account was locked, and **which of those were actually urgent**.
- Based on that, it **adjusts the weights** (how much probability or weightage x1…x4 should get) and **derives the formula**, finding the missing **W1…W4**.
- In reality there could be **50 variables**, and each has **some weight**. It's rarely the case that one variable alone is responsible and the rest are not. The neural network determines **how much each one matters**.

### Structure of a neural network
```
  Input layer      Hidden layers       Output layer
     ○ ───────▶  ○ ──▶ ○ ──▶ ○  ───────▶  ○
     ○ ───────▶  ○ ──▶ ○ ──▶ ○  ───────▶  ○
     ○ ───────▶  ○ ──▶ ○ ──▶ ○
     (every neuron connected to the neurons in the next layer)
```
- A **front (input) layer**, then **hidden layers** (also called **intermediate layers**), possibly many, then the output.
- Lots of circles (neurons) connected by arrows. (Google "neural network diagram" if you've never seen one.)
- Like the brain: many neurons with **connections** between them. The network establishes connections and finds patterns **humans can't find themselves**.
- **We don't supervise it** like ML (where we showed labeled dog/cat images). It **finds the pattern itself** by training on **very large datasets**.

---

## 16. AI vs ML vs Neural Networks vs Deep Learning (57:08)

```
┌─────────────────────────────────────────────┐
│          ARTIFICIAL INTELLIGENCE            │  ← broadest term
│   ┌─────────────────────────────────────┐   │
│   │         MACHINE LEARNING            │   │
│   │   ┌─────────────────────────────┐   │   │
│   │   │     NEURAL NETWORKS         │   │   │
│   │   │  (the learning = DEEP       │   │   │
│   │   │   LEARNING)                 │   │   │
│   │   └─────────────────────────────┘   │   │
│   └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

- **Artificial Intelligence** is the **broadest** term.
- **Machine Learning** is part of AI.
- **Neural Networks** are a big part of ML.
- A neural network is a way of **expressing** it; the learning that happens here is called **Deep Learning**.
- **Modern LLMs are all based on neural network technology.**

---

## 17. Neural Networks for Images (CNN) vs Text (RNN, LSTM) (57:42)

- Neural networks are smart and find patterns humans can't. But **can they finally process natural language** (which was so problematic for ML and rule-based AI)?
- Neural networks were used for **two main things**:

### 1. Computer Vision: images (a big success)
- Model used: **CNN (Convolutional Neural Networks)**
- Uses:
  - **Face recognition**, e.g. **iPhone Face ID** unlocks when it sees your face
  - **Facebook auto-tag**: upload a photo with a friend and Facebook tags them automatically by recognizing their face and attaching their name
  - **Self-driving cars**: need lots of photos of what's happening around the car
- CNNs became a **superpower for images**. The image problem was solved.

### 2. Text: much harder than expected
- We thought **text would be the easiest** and images or videos the hardest. **It was the opposite.**
- No equally powerful model was found for text, because **human language is very complicated**.
- Some models were built:
  - **RNN**. (The speaker calls it "Recursive Neural Network"; the standard name is **Recurrent Neural Network**.)
  - **LSTM** (Long Short-Term Memory)
- These **started** processing natural language, but **weren't very smart**:
  - They could generate **2–4 lines** well
  - Then they'd **lose context**, **forget** what they were talking about, and sometimes **repeat themselves**

---

## 18. Why Human Language Is So Hard for AI (1:00:06)

- English or Hindi feel simple to us only because we've **learned them since childhood**, so no word or sentence sounds unfamiliar.
- An AI model has to learn a **whole language** from scratch. A language has:

### 1. Context
### 2. Grammar
### 3. Word order matters
- **"Dog chased the man"** and **"Man chased the dog"** are completely different sentences. We know which is the **subject** and which is the **object**.

### 4. Speaker's intention (e.g. sarcasm)
- A customer on our e-commerce chatbot says sarcastically: *"Great job! My order hasn't arrived for 15 days."*
- If the AI misses the sarcasm, it may reply *"Thank you for the kind words and great feedback!"*, because it saw "great job" and thought it was being **praised**, when the customer was actually **taunting** it.
- Even with correct grammar and word order, **the speaker's intention** decides the meaning. Humans understand this; it's very hard to teach AI.

### 5. Culture, tone, and earlier conversation
- Language depends on **where we come from (culture)**, **how we speak (tone)**, and **what was said earlier**.

### 6. The same meaning can be said in many ways, and one word can have many meanings
- "Where is my order?" = "**Track my package**" (same English, different words, same meaning).

### 7. Negation changes everything
- "I am hungry" vs "I am **not** hungry"

### 8. Interrogation changes the line
- "**Am I** hungry?"

### 9. References and context (coreference)
- *"Aditya placed the laptop on the table because **it** was heavy."*
- Humans know **"it" = the laptop**. Teaching an AI model to link **"it"** to **"laptop"** is very hard.

### 10. Language is productive
- **New words** keep getting added to dictionaries; **new ways of speaking** appear.
- Every year there are new **slang** words, new **emojis**, new styles of talking.

**Conclusion:** making an AI model understand human language is a really difficult task, and it wasn't for lack of trying.

---

## 19. Statistical Language Models and N-grams (1:03:53)

- **Early statistical models** (ML models, even before neural networks) tried to process language with a simple technique: **counting words**.

### Example: a tiny "universe" of 3 training sentences
1. "I like **machine** learning"
2. "I like **Java** programming"
3. "Students like **machine** learning"

(Imagine this is the **entire English language**.)

### Count which words follow "like"
| Word after "like" | Count |
|---|---|
| machine | 2 |
| Java | 1 |

### Probabilities
$$
P(\text{machine} \mid \text{like}) = \frac{2}{3}, \qquad P(\text{Java} \mid \text{like}) = \frac{1}{3}
$$

- **"machine"** has the higher probability.
- At test time, input **"Rohan like ___"**. The model checks what it saw in training: after "like", "machine" is most probable, so it outputs **"Rohan like machine"**.
- A very **old, basic model** that works **only on probabilities**.

### Problem
- Probabilities **focus on words**. If someone says the same thing with **different words**, the meaning is the same but the probability is **totally different**, so the approach **fails**.

### N-grams (an improvement)
- **n** = how many previous words you look at.
  - **Unigram (n = 1):** look at **1 previous word** ("like", then predict "machine")
  - **Bigram (n = 2):** look at **2 previous words** ("I like", "Students like")
  - **Trigram (n = 3)**, and so on
- Bigram probability: P(next word | previous **two** words), instead of just the previous one word.
- **Benefit:** more **context**. "I like" vs "Students like": the "Students" part changes the context slightly.
- Better, but **still nowhere near** processing full natural language, because one thing can be said **100 ways**.

### Example of failure
- Trained so that after **"I want a refund"** the model generates the **refund policy** (high probability that "refund policy" follows "refund").
- But a user writes **"I want reimbursement"**: same meaning, but not trained on it. Train it for that too, and the user uses a **third word**, or writes in **Hindi**.
- **How many edge cases will you handle?** This is the core difficulty of language.

---

## 20. RNN: Sequence Processing (1:08:06)

- After statistical models came the neural network model **RNN** (the speaker says "Recursive"; it's **Recurrent Neural Network**).
- It tried hard and was **fairly successful** at processing natural language, but **it could not become an LLM**.
- Neither statistical models nor RNNs became LLMs.

### What is an LLM?
- **LLM = Large Language Model**
- ChatGPT, Claude, DeepSeek, etc. are LLMs.
- Called **"large"** because they're trained on **very, very large data**. (Details later in the series.)

### Why RNNs couldn't become LLMs
- They generate a few lines, then **lose context** or **go into a loop**, repeating themselves.

### How an RNN works: sequence processing
- Input sentence: **"The payment has not been refunded."**
- The RNN keeps an **internal state** and reads **one word at a time**:

```
"The"      → update internal state
"payment"  → update internal state
"has"      → update internal state
"not"      → update internal state
"been"     → update internal state
"refunded" → update internal state
```

- **Updating the internal state** = keeping a **summarized form** of everything read so far.

### Analogy: reading a novel with sticky notes
- You read page 1, 2, 3, then write a **summary on a small sticky note**.
- Then read pages 4, 5, 6…
- By page 5 or 6, is the knowledge of pages 1 and 2 still **exactly present**? **No.** You've **lost context**, because the sticky note holds only a **summary**. Lots of information is lost.
- The RNN works the same way: after each word it updates its state, so it holds a **super-summarized** form, not the full sentence. As sentences get **longer**, **context of older words is lost**.
- So RNNs are fine for **a few lines** but **fail for long generation**.

### Example: sentence completion
- *"The dog barked at the ___"*
- For a **short** sentence, the internal state holds all the context (nothing lost).
- From its **training data**, it picks the word with the **highest probability**, e.g. *"delivery boy"*, giving *"The dog barked at the delivery boy."* (Could be anything.)
- **LLMs don't work this way.** How they work comes later in the series.

---

## 21. 2017: "Attention Is All You Need" and Transformers (1:12:11)

- Interesting fact: we figured out **images** quickly (even before text), but **text took a long time**: **until 2017**.
- **2017:** the research paper **"Attention Is All You Need"** was published. It **changed the world**.
- It did what no earlier technology (sequence-based or statistical) could: properly process natural language.
- It introduced **Transformers**, a big concept in itself.

### Intuition: RNN vs Transformer
| RNN | Transformer |
|---|---|
| Reads **one word at a time**, updates internal state | Takes the **whole context at once** (sentence, paragraph, page) into the neural layers |
| Word by word, so **loses context** | Understands the input **as it is, all together** |
| **Slow**: training on the whole internet's data would take forever (reading every page word by word) | **Fast** (doesn't update itself word by word) |

- ChatGPT, Claude, etc. are trained on data from **the whole internet**.

### How attention works (intuition)
Sentence: **"Aditya gave Rohit the laptop because he needed it for work."**

- Humans understand it easily. An AI model struggles: **who is "he"**, Aditya or Rohit? **What is "it"**? (We know it's the laptop.)
- To understand "he", the system must somehow link it to **Aditya / Rohit**; to understand "it", it must link it to **laptop**.

**Transformer approach:** to process any word, it asks *"Which other words will help me understand this word's meaning?"* It builds a **relation (relevance score) between that word and every other word.**

Processing **"he"**:
| "he" ↔ word | Relevance |
|---|---|
| Aditya | **High** (a name) |
| Rohit | **High** (a name) |
| gave | **Low** (a verb) |
| the | Low |
| laptop | Maybe **medium** |

- It finds which words are **necessary** to understand this particular word in this context.
- **These are not human-written rules.** Transformers are built on **neural networks**, which **find patterns themselves**. Nobody told it *"he always relates to a noun"*. It **observed this pattern in its training data**, after seeing **billions and trillions of sentences**, and learned that "he" usually relates to a **name or noun**.

### Recommendation
- To understand Transformers in depth, **read the paper "Attention Is All You Need"**. It's an amazing paper that **defined a new era**.
- People talk about the **"pre-ChatGPT era"** and **"post-ChatGPT era"**, all because of **this one paper**.
- For this course we only need an **overview / intuition** of Transformers. Studying them in depth is part of **Deep Learning**, a huge field.
- **As an FDE**, you should know the intuition of how these things work internally **at a higher level**, so you can use them well in your own work.

---

## 22. The Post-GPT Era: ChatGPT and LLMs (1:16:44)

- After Transformers (2017), the **post-GPT era** begins.
- Natural language could be processed **very well**, and **fast** (no word-by-word updates like RNNs).
- The journey of building **LLMs** started.
- The first famous LLM to come out: **ChatGPT**.
  - **Sam Altman's tweet**, around **December 2022** (the speaker guesses about **1 December 2022**; the public launch was 30 November 2022): "We've launched ChatGPT, try it out."
  - ChatGPT was an **LLM (Large Language Model)**.
- Coming later in the series: what LLMs really are, how they **predict**, what **tokens** are, and more.

### Main goal of this lecture
1. Give an **overview** of what a **Forward Deployed Engineer** is
2. Explain **how we reached this AI era**:
   - **Alan Turing** laid the foundation of AI: *"Can machines think?"*
   - From that philosophy he created a mathematical test: the **Turing Test**
   - **McCarthy** gave the term **"Artificial Intelligence"**
   - Then came **rule-based AI**
   - Then **machine learning** (supervised, unsupervised), with its own limitations
   - Then **neural networks**, a very smart approach
   - Then **Transformers (2017)**, then **LLMs / ChatGPT**

---

## 23. Why AI Took So Long: Hardware Limits (1:18:12)

- Many think AI advanced only in the **last decade** (about 9–10 years since the 2017 paper).
- **Was there no progress before?** **There was.**
  - No lack of human intelligence: many **research papers** and **new tools** in ML and neural networks.
  - People were trying to process natural language; **images were already cracked** (computer vision).
  - Nobody expected **text** to be this complicated.
- **The limitation was technology and hardware:**
  - **GPUs / hardware** powerful enough to train models on **huge training data** **didn't exist** then.
- So there were **two limitations**:
  1. The **"Attention Is All You Need"** paper hadn't been published yet
  2. Even the existing **RNN / statistical models** couldn't be trained on huge datasets due to **lack of hardware resources**
- Once the paper brought **Transformers**, processing natural language became much easier.
- Today ChatGPT, Claude, DeepSeek, and Gemini understand us very well, whether we speak **Hindi, English, Hinglish, or any regional language**. They understand **context**: what "it", "they", "them" refer to, and generate good answers.

---

## 24. What GPT Stands For (1:19:46)

> **GPT = Generative Pre-trained Transformer**

| Word | Why |
|---|---|
| **Generative** | They **generate** something for you, natural language. Earlier ML models only **classified** (e.g. spam or not spam); these actually **generate**. |
| **Pre-trained** | Trained on a **very large dataset** |
| **Transformer** | Internally based on **Transformer** technology |

---

## 25. Wrap-up and What Comes Next (1:20:17)

- (Light-hearted plug: "the world changed again a month ago" when **Coder Army launched its JOIN button**, a members-only option with members-only videos where many **projects** are built.)
- **Next video:** going **inside LLMs**:
  - How LLMs work
  - What **tokens** are
  - The **tokenization** process
  - All of it in depth
- (Upcoming topics in the series, from the description: tokens, embeddings, RAG, vector databases, tool calling, agents, MCP, evaluation, guardrails.)
- Request: **like, comment**, and share on **LinkedIn and Twitter**.

---

## 26. Quick Revision Summary

### FDE in one line
> Take a **vague business request**, find the **real business outcome**, turn it into an **ordered requirement**, **pitch, build, and deploy** a production-ready solution while working directly with customers, ops, and management.

### Chatbot case study: three solutions
| # | Solution | Works? | Why not / what's needed |
|---|---|---|---|
| 1 | Rule-based (string matching) | No | Infinite phrasings; can't write infinite rules |
| 2 | ML classification | Partly | Understands intent but **can't generate text** |
| 3 | General LLM | Partly | Generates well but **hallucinates** company details (30 days vs 7 days) |
| 3+ | **LLM + context** (policies, order status, past conversation) | **Yes** | Accurate, human-like responses |

### AI timeline
| Year / era | Milestone |
|---|---|
| **1950** | Alan Turing: *"Can machines think?"* and the **Turing Test** |
| **~1955** | **McCarthy and team** coin **"Artificial Intelligence"** |
| Early AI | **Rule-based AI** (facts + rules, if-else ladders) |
| **1960s** | **ELIZA**, a rule-based chatbot that mimics conversation |
| Next | **Machine Learning**: supervised (labeled) and unsupervised (unlabeled) |
| Next | **Neural Networks / Deep Learning**: learn weights and patterns humans can't |
| Images | **CNN**: face recognition, Facebook auto-tag, self-driving cars |
| Text (early) | **Statistical models / N-grams**, then **RNN, LSTM** (lose context after a few lines) |
| **2017** | **"Attention Is All You Need"**: **Transformers** |
| **Dec 2022** | **ChatGPT** launched: the post-GPT era |

### Key terms
- **Deterministic:** same input always gives the same predefined output
- **Turing Test:** machine vs human vs evaluator through text; if the evaluator can't tell, the machine passes
- **Mimicking intelligence:** appearing intelligent or emotional without actually feeling
- **Rule-based AI:** facts + rules (if-else)
- **NLP:** Natural Language Processing
- **Training data / test data:** data to learn from / new data to evaluate on
- **Labeled data:** data with correct answers attached (supervised)
- **Model:** a function, input to output, with internal **parameters** that get tuned
- **Feature engineering:** humans telling the model what to focus on
- **Weights (w):** how much each input variable matters; learned by neural networks
- **Hidden / intermediate layers:** layers between input and output in a neural network
- **Deep Learning:** the learning in neural networks
- **CNN:** Convolutional Neural Network (images)
- **RNN:** Recurrent Neural Network (sequence processing, internal state, loses context)
- **LSTM:** Long Short-Term Memory (an RNN variant)
- **N-gram:** predicting the next word from the previous n words (unigram, bigram, trigram)
- **Transformer / Attention:** relates every word to every other word with relevance scores, processing all at once
- **LLM:** Large Language Model, trained on huge data
- **SLM:** Small Language Model
- **GPT:** Generative Pre-trained Transformer

### Why language is hard (checklist)
Context · grammar · word order · speaker intention (sarcasm) · culture and tone · earlier conversation · many ways to say one thing · words with many meanings · negation · questions · references ("it", "he") · new words and slang every year
