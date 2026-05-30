# Micrograd

I did Karpathy's Micrograd a few months ago. Was going through my notes today and realized I never properly wrote down what it taught me.

So here it is. And also a thank you.

Micrograd is ~100 lines of Python implementing backpropagation from scratch. No PyTorch, no NumPy. Just a Value class and a backward method. I watched the video, worked through the code, and moved on at the time. But looking at my notes now I see how much it actually shaped my thinking.

## The mechanism

Micrograd builds a computation graph as you do math. Every operation creates a new node that tracks its parents. Call `.backward()` and it walks the graph in reverse, applying the chain rule step by step.

That's the entire learning mechanism of every neural network — including GPT-4.

## What stayed with me

Gradients are paths through a graph. Once you see them that way, you start seeing security implications everywhere.

**Adversarial examples.** Compute the gradient of the input instead of the weights. Push it toward the wrong class. Same backward pass, different target.

**Model inversion.** If the loss landscape reveals info about training data, you can reconstruct patterns from gradients alone.

**Prompt injection** feels related in a broader sense. Input manipulation to exploit a learned system.

I didn't expect a teaching project to bridge ML and security so naturally. But it does.

## Thank you

Andrej Karpathy put real effort into making this understandable. The video, the code, the way he walks through it line by line. Not many people can explain something this fundamental this clearly.

So thank you. For the video, for the code, for the 100 lines that changed how I think about learning and security.
