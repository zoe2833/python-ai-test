## **Combining Variables in f-Strings**

Now that you've seen how you can combine variables in f-strings to customize and quickly update strings, let's explore how you can extend this pattern to create prompts that let you interact with AI models from inside a Python program. 

现在你已经看到如何在f-字符串中组合变量以自定义和快速更新字符串，让我们探索如何扩展这个模式，以创建提示，从而让你在Python程序中与AI模型互动。

### **Using Helper Functions**

I'm going to start by running this command: `from helper_functions import printlm_response`. Don't worry too much about the exact details of this line of code, but as a reminder, when you run the code cells, please run them in order from the first to the last or from top to bottom. 

我将开始运行这个命令：`from helper_functions import printlm_response`。不要太担心这行代码的确切细节，但请记住，当你运行代码单元时，请按顺序从第一个运行到最后一个，或者从上到下运行。

### **Interacting with AI Models**

What you've done is just load a function that allows you to interact directly with a large language model via Python code. So to use it, you can type `printlm_response(`, then open parentheses, quotation mark, “What is the capital of France?”, quotation mark, and close the parentheses. 

你所做的只是加载一个函数，允许你通过Python代码直接与大型语言模型互动。要使用它，你可以输入`printlm_response(`，然后打开括号，输入引号，“法国的首都是什么？”，引号，最后关闭括号。

And this actually calls ChatGPT, and it got back the answer: “The capital of France is Paris.” The string inside the parentheses here is the prompt, the same kind of text that you type directly into the web interface of a chatbot like ChatGPT. 

这实际上调用了ChatGPT，并返回了答案：“法国的首都巴黎。”这里括号内的字符串是提示，与您直接在ChatGPT等聊天机器人的网页界面中输入的文本相同。

### **Creating Complex Prompts**

So you can now use all the Python coding you've learned so far to build up complex prompts that can include variables and then pass them to a large language model using this code. 

因此，现在你可以使用到目前为止学到的所有Python编码来构建复杂的提示，这些提示可以包含变量，然后使用这段代码将它们传递给大型语言模型。

### **Fun Example with Variables**

Now, here's something fun we could do. If `name` were a dog, it would be `dogAgeYears`, and so on. Or if we were to say `dogAge = 21 / 7`, so that would be 3. If we run this, then `printlm_response` gives, “Okay, this would be an adult dog, like a 21-year-old human, curious, playful, and so on.” 

现在，我们可以做一些有趣的事情。如果`name`是一只狗，它将是`dogAgeYears`，等等。或者如果我们说`dogAge = 21 / 7`，那么结果就是3。如果我们运行这个，`printlm_response`会返回：“好的，这将是一只成年狗，就像一位21岁的人，充满好奇，顽皮等等。”

And so by using variables to construct f-strings that you then pass to a chatbot, you can get back really interesting and thoughtful responses. 

因此，通过使用变量构造f-字符串，然后将其传递给聊天机器人，你可以获得非常有趣和深思熟虑的回应。

### **Writing a Children's Story**

Now let's look at a few more examples of using variables, and we'll look at some bugs and how to fix them. Let's write a children's story where the driver's unicorn, the driver's vehicle is a colorful asymmetric dinosaur car, and the planet is Pluto. 

现在让我们看看更多使用变量的例子，我们还将查看一些错误以及如何修复它们。让我们写一个儿童故事，其中司机的独角兽，司机的车辆是一辆色彩斑斓的不对称恐龙车，行星是冥王星。

Then let's print our response: “Write me a children's story about a driver racing on a vehicle for the favorite planet.” 

然后让我们打印我们的回应：“给我写一个关于司机在最喜欢的星球上赛车的儿童故事。”

### **Identifying and Fixing Errors**

So there are a few things wrong with this code. I encourage you to pause the video to see if you can spot what's wrong with this. Let me run this code myself. There are actually quite a few errors. 

所以这段代码有几个问题。我鼓励你暂停视频，看看你能否发现其中的问题。让我自己运行这段代码。实际上有很多错误。

`driver's vehicle` has an apostrophe S in the variable's name, and there's also a space. If you want a space, use an underscore like that, and that would fix it. 

`driver's vehicle`在变量名中有一个撇号S，并且还有一个空格。如果你想要一个空格，使用下划线就可以了，这样就可以修复它。

I also need to replace this down here. If I run this again, then it looks like we left off the close quotes for Pluto, and there's a space here, which makes this an invalid variable name. 

我还需要在这里替换这个。如果我再次运行这个，那么看起来我们遗漏了冥王星的闭合引号，并且这里有一个空格，这使得这是一个无效的变量名。

So if I do that, this should run. And then I haven't fixed this yet. Let's see what happens. So this doesn't work because I've not done this space in my curly braces. 

所以如果我这样做，这应该可以运行。然后我还没有修复这个。让我们看看会发生什么。所以这不工作，因为我没有在我的花括号中添加这个空格。

If I do that, then this lets me use the large language model to write that 300-word children's story. Cool! Not too shabby. “Spock and Rory in a race on Pluto.” 

如果我这样做，那么这让我可以使用大型语言模型来写那个300字的儿童故事。很酷！不错。“斯波克和罗瑞在冥王星上的比赛。”

### **Encouragement to Experiment**

I'd encourage you to plug in a different driver, plug in a different vehicle, and run this yourself to get your own children's story. 

我鼓励你插入一个不同的司机，插入一个不同的车辆，自己运行这个以获得你自己的儿童故事。

### **Conclusion and Next Steps**

So that takes us almost to the end of this lesson. Please take a look at the exercises at the end of the Jupyter Notebook to practice your code writing and debugging skills. 

这几乎带我们到了本课的结束。请查看Jupyter Notebook末尾的练习，以练习你的代码编写和调试技能。

And same as before, in case we get stuck, remember that you can use the chatbot to help you get through those exercises. 

和以前一样，以防我们卡住，请记住，你可以使用聊天机器人来帮助你完成这些练习。

Now, in this lesson, we saw a few functions: `print`, `printout`, `response`, and in an earlier video, we also saw `type`. 

现在，在本课中，我们看到了一些函数：`print`，`printout`，`response`，在之前的视频中，我们还看到过`type`。

In the next video, we'll take a deeper dive into functions, what they are, and how to use them. I'll see you in the next video. 

在下一个视频中，我们将更深入地探讨函数，它们是什么以及如何使用它们。下个视频见。

---

## **Summary**

In this lesson, we learned how to combine variables in f-strings to create dynamic prompts for AI models. We explored the use of helper functions to interact with ChatGPT and saw examples of how to construct prompts using variables. We also identified and fixed common errors in our code while writing a children's story. Finally, we encouraged experimentation with different inputs and highlighted the importance of practicing coding and debugging skills.

在本课中，我们学习了如何在f-字符串中组合变量，以创建动态提示给AI模型。我们探索了使用辅助函数与ChatGPT互动，并看到了如何使用变量构造提示的示例。我们还在编写儿童故事时识别并修复了代码中的常见错误。最后，我们鼓励进行不同输入的实验，并强调了练习编码和调试技能的重要性。