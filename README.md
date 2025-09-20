# LangChain Runnables

This repository contains examples and implementations of **Runnables** in [LangChain](https://www.langchain.com/), a framework for developing applications with large language models (LLMs). Runnables provide modular, reusable building blocks that allow chaining, parallel execution, and custom processing of inputs and outputs.

---

## Files in This Repository

1. **runnable_branch.py**  
   Demonstrates how to implement a **branching runnable** where the execution path depends on input conditions.

2. **runnable_lambda.py**  
   Shows usage of **lambda functions** as runnables for lightweight, inline processing.

3. **runnable_parallel.py**  
   Contains an example of executing multiple runnables in **parallel**, useful for running independent tasks concurrently.

4. **runnable_passthrough.py**  
   Illustrates a **passthrough runnable** which forwards input to output without modification. Useful for debugging or chaining.

5. **runnable_sequence.py**  
   Demonstrates a **sequence runnable** where multiple runnables are executed in order, passing output from one to the next.

---

## Getting Started

### Prerequisites

- Python 3.10+
- LangChain library installed:

```bash
pip install langchain
