## **Welcome to the Final Lesson of This Short Course**

### **Introduction to Functions**

Welcome to the final lesson of this short course, where we'll talk about functions. Functions are like mini computer programs that you can include inside of a larger computer program where you want to do a specific task. Functions let you take action on data or action in the world. Let's dive in to see what this means. 

欢迎来到本短课程的最后一课，我们将讨论函数。函数就像迷你计算机程序，您可以将其包含在更大的计算机程序中，以执行特定任务。函数让您可以对数据或现实世界采取行动。让我们深入了解这意味着什么。

### **Review of Previous Lessons**

In the last lesson, we had a command like this: `from helper_functions import some_stuff`. Let me just run that now. And again, don't worry too much for now about what exactly this is doing. Remember, please run every code cell in order. 

在上一课中，我们有一个这样的命令：`from helper_functions import some_stuff`。我现在就运行它。再说一次，现在不要太担心这到底在做什么。请记住，请按顺序运行每个代码单元。

You've already encountered and used a few different Python functions in the lessons of this course. The first was the print function, which you can use to display text like this funny figure on the screen. In the previous video, you saw a more complex function, `printOMResponse`. This function takes as input a string, in this case, your prompt, "What is the capital of France?" It sends it off to a large language model over the internet and then displays the AI's response on the screen. 

在本课程的课程中，您已经遇到并使用了一些不同的Python函数。第一个是print函数，您可以使用它在屏幕上显示文本，比如这个有趣的图形。在之前的视频中，您看到一个更复杂的函数`printOMResponse`。这个函数以一个字符串作为输入，在这种情况下是您的提示“法国的首都是什么？”它将其发送到互联网上的大型语言模型，然后在屏幕上显示AI的响应。

### **Understanding Functions**

You've actually seen one more function already, the type function, which can tell you the data type, such as string, float, or int, of a value or variable. So you've seen print, `printOMResponse`, as well as type, and these are all functions that you've used in the course. 

您实际上已经见过一个函数，即type函数，它可以告诉您值或变量的数据类型，例如字符串、浮点数或整数。因此，您已经见过print、`printOMResponse`以及type，这些都是您在课程中使用的函数。

In this lesson, I'd like to dive more deeply into exactly how functions work. There's a function in Python called the `len` function, which stands for length. If you were to type `len("hello world")`, this will take as input the string "hello world" and compute its length, specifically the number of individual characters, including punctuation and spaces that are in the string. When I print out the result, it prints 12.

在本课中，我想更深入地探讨函数是如何工作的。Python中有一个函数叫做`len`函数，代表长度。如果您输入`len("hello world")`，这将以字符串“hello world”作为输入，并计算其长度，具体来说是字符串中包括标点符号和空格的单个字符的数量。当我打印出结果时，它打印出12。

### **Examples of Functions**

Here's another example of a Python function, which is `round`. This takes a number, say 42.17, and it rounds it to the nearest integer. If we take this and print the result of rounding 42.17, we get 42. 

这是另一个Python函数的例子，即`round`。它接受一个数字，比如42.17，并将其四舍五入到最接近的整数。如果我们取这个并打印出四舍五入42.17的结果，我们得到42。

One of the things that functions are often used for is to perform a computation on data and then to return some value. For example, the `len` function takes its input data, counts the number of characters, and returns the answer. Or `round(42.17)` computes what's 42.17 rounded and then returns 42. 

函数通常用于对数据执行计算，然后返回某个值。例如，`len`函数接受输入数据，计算字符的数量并返回答案。或者`round(42.17)`计算42.17的四舍五入值，然后返回42。

### **Calling Functions**

Sometimes functions are used to take an action, for example, to display a piece of information. So `print("hello world")` takes the string "hello world" and displays it. 

有时，函数用于采取行动，例如显示一条信息。因此，`print("hello world")`接受字符串“hello world”并显示它。

Let's take a deep look at what exactly happens when you call the `len` function on "hello world". `len` is the name of the function, and when you call a function, you use parentheses to give it data. In this case, the string "hello world" is the data you're giving to the `len` function. The common lingo for the data you provide a function is called the argument. If you're curious about why it's called an argument, go ahead and ask the chatbot. 

让我们深入了解当您在“hello world”上调用`len`函数时究竟发生了什么。`len`是函数的名称，当您调用一个函数时，您使用括号来提供数据。在这种情况下，字符串“hello world”是您提供给`len`函数的数据。您提供给函数的数据的常用术语称为参数。如果您想知道为什么它叫参数，可以去问聊天机器人。

When a function returns a number like 12, we say that the function returns this result. We also saw the print function, which displays what you provide. `print` is the name of the function. We have the parentheses as usual, and within the parentheses are the arguments of the data, which is the string "hello world" that is given to the print function. 

当一个函数返回一个数字，比如12时，我们说这个函数返回了这个结果。我们还看到了print函数，它显示您提供的内容。`print`是函数的名称。我们像往常一样有括号，在括号内是数据的参数，即提供给print函数的字符串“hello world”。

### **Storing Function Results**

So far, in the examples we're using, we are getting a result from a function and then printing it out. But you don't have to just print out the result of a function right away. I can define the variable `string_length = len("hello world")`, and then we can print `string_length`, and this will print out 12. 

到目前为止，在我们使用的示例中，我们从函数中获得一个结果，然后将其打印出来。但您不必立即打印出函数的结果。我可以定义变量`string_length = len("hello world")`，然后我们可以打印`string_length`，这将打印出12。

In the code that I ran just now, you saw this command `string_length`, which was the name of a new variable we're creating. So a new box to hold data with the assignment operator, and then `len("hello world")` returns the number 12. This is saying, take the variable `string_length` and set it equal to 12. We'll put the number 12 inside the box labeled `string_length`. So after you put 12 inside this box, if you then subsequently print `string_length`, it will print out the number 12.

在我刚刚运行的代码中，您看到了这个命令`string_length`，这是我们正在创建的新变量的名称。因此，这是一个新的框，用于通过赋值运算符保存数据，然后`len("hello world")`返回数字12。这意味着，取变量`string_length`并将其设置为12。我们将在标记为`string_length`的框中放入数字12。因此，在您将12放入此框后，如果您随后打印`string_length`，它将打印出数字12。

### **More Sophisticated Example**

Here's a more sophisticated example. I'm going to set `name` to be "Tommy", `potatoes` equals 4.75, and I'm going to write a prompt, which is an F-string: "Write a couplet about my friend {name} who has about {round(potatoes)} potatoes." Then `response = getLnResponse(prompt)`, and then `print(response)`. 

这是一个更复杂的例子。我将设置`name`为“Tommy”，`potatoes`等于4.75，然后我将写一个提示，这是一个F字符串：“写一首关于我的朋友{name}的对联，他大约有{round(potatoes)}个土豆。”然后`response = getLnResponse(prompt)`，然后`print(response)`。

So `getLnResponse` here is a new function that we haven't used before, but what this does is exactly the same as `printLnResponse`, except that instead of printing out the response, it calls ChatGPT in this case, gets the response, and returns it as a value, which we then store in this variable `response`. 

因此，`getLnResponse`在这里是我们之前没有使用过的新函数，但它的作用与`printLnResponse`完全相同，只是它不是打印出响应，而是在这种情况下调用ChatGPT，获取响应，并将其作为值返回，然后我们将其存储在变量`response`中。

What this will do is create the prompt: "Write a couplet about my friend Tommy, who has about five potatoes," and then ask the LLM to write a couplet. "Tommy's got five potatoes, quite a sight, his hands, his heart is light, not too shabby." 

这将创建提示：“写一首关于我的朋友Tommy的对联，他大约有五个土豆”，然后请求LLM写一首对联。“Tommy有五个土豆，真是壮观，他的手，他的心是轻松的，不算差。”

I hope this gives you a sense of how you can use variables to sequence more complex computations together. In fact, for developers writing software using generative AI, this type of programming pattern is something you actually see very often, where you have some variables, construct a prompt, call a large language model, get a response, and do something else on top of that response. 

我希望这能让您了解如何使用变量将更复杂的计算串联在一起。实际上，对于使用生成性AI编写软件的开发人员来说，这种编程模式是您实际上经常看到的，您有一些变量，构造一个提示，调用一个大型语言模型，获取响应，然后在该响应上执行其他操作。

### **Conclusion**

And so that's it. Congratulations and great work on getting to the end of this short course. You've learned the fundamentals of Python, including data types, how to do math and variables, how to use functions, and how to interact with a large language model using Python code. 

所以就这样。祝贺您顺利完成本短课程的最后一课。您已经学习了Python的基础知识，包括数据类型、如何进行数学运算和变量、如何使用函数，以及如何使用Python代码与大型语言模型进行交互。

After this video, please do try the extra practice exercises at the bottom of the Jupyter notebook, because it's really by practicing that you learn and get comfortable with Python. Remember also, at any time, you can consult the chatbot for help or advice if you get stuck. It's a really useful companion to work through problems with. 

在观看完此视频后，请尝试在Jupyter笔记本底部的额外练习，因为通过练习，您才能学习并熟悉Python。请记住，随时可以咨询聊天机器人以获得帮助或建议，如果您遇到困难。这是一个非常有用的伴侣，可以帮助您解决问题。

And when you're done with that, I hope you join me in the next course to learn even more powerful Python features. You will learn how to make a computer do the same thing over and over again, and you will learn how to get a computer to take different actions depending on the data it sees. 

完成后，我希望您能加入我参加下一个课程，以学习更强大的Python功能。您将学习如何让计算机一遍又一遍地做同样的事情，以及如何让计算机根据它看到的数据采取不同的行动。

As you keep learning, I think you'll enjoy being able to do more and more amazing things over time with Python and with AI. Congrats again on finishing this course and look forward to seeing you in the next one.

随着您不断学习，我相信您会喜欢随着时间的推移能够用Python和AI做越来越多令人惊叹的事情。再次祝贺您完成本课程，期待在下一个课程中见到您。

## **Summary**

In this final lesson, we explored the concept of functions in Python, including their purpose, how to call them, and how to store their results. We discussed various examples, such as `len` and `round`, and examined how to use variables to create more complex computations. The lesson concluded with encouragement to practice and continue learning Python and AI.

在本最后一课中，我们探讨了Python中函数的概念，包括它们的目的、如何调用它们以及如何存储它们的结果。我们讨论了各种示例，如`len`和`round`，并检查了如何使用变量来创建更复杂的计算。课程最后鼓励大家练习并继续学习Python和AI。