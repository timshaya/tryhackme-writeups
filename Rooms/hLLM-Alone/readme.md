# <a href="https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t" target="_blank">hLLM Alone</a> 

## Task 2: the Machine Behind the Message 

<!-- 
100s of people in the town got fooled by accurate, hightly personalized emails addressed specifically to them in a convinsinc manner.  Writing hundreds of them, each perfectly personalised, all at once, is not something a person does. It is something a machine does - an LLM (or an Agent or group of Agents running on LLMs as their brains).

#### How LLMs Generate Text

Think about the autocomplete on your phone. You type "Happy" and it suggests "Christmas". You type "I hope you have a" and it suggests "wonderful" or "great".

Large language models work the same way, but at a much larger scale. These models are trained on billions of sentences: which words tend to follow which other words, what a professional HR email sounds like, how a person signs off a company-wide announcement.

#### Next-Token Prediction

The technical term for this is next-token prediction. A token is roughly one word, though short common words sometimes share a token and longer words may split into two or three.

--> 

An LLM predicts the next most-likely word and doesn't actually "know" what the word or sentance should be. 


#### Q: What does an LLM predict at each step to generate its output?
A: next-token

#### Q: What do we call it when an LLM produces something that sounds correct but is actually wrong?
A: hallucination

#### Q: Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?
A: One token at a time.
<br /><br />


## Task 3: Helping McSkidy With LLMs

#### Q: Follow the steps in the LLM for Email Analysis section. What suspicious URL did AIDE highlight in the email?
A: https://tbfc-holiday-2026.thm/confirm

#### Q: The AIDE confirmed the sender email is suspicious. What attack has been used to make the sender look trusted? 
A: Typosquatting

#### Q:  Follow the steps in the LLM for Security Research section and dig deeper. What flag did you get after learning how to secure the lighthouse sensor? Answer Format: THM{___________________}
A: THM{l****************d!}




