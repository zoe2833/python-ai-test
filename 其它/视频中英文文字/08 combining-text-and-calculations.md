## **Understanding F-Strings in Python**

In this video, you learned how to take text data or strings and display them alongside the numerical calculations that you can now do using floats and ints. 
在这个视频中，您学习了如何处理文本数据或字符串，并将它们与您现在可以使用浮点数和整数进行的数值计算一起显示。

To do this, you use something in Python called f-strings, which stands for formatted strings. This is something that I and many other developers use all the time, especially when working with AI tools. 
为此，您需要在 Python 中使用一种称为 f-strings 的东西，它代表格式化字符串。这是我和许多其他开发人员一直使用的东西，尤其是在使用 AI 工具时。

Let's dive in. 
让我们深入了解。

### **Recap of Strings and Numbers**

To recap, you've seen that strings represent or store text, and integers and floats represent numbers. 
回顾一下，您已经看到字符串表示或存储文本，而整数和浮点数表示数字。

You can display data with print commands, and you can also use Python as a calculator like this. 
您可以使用打印命令显示数据，您也可以像这样使用 Python 作为计算器。

So we saw that if you were to convert 75 degrees from Fahrenheit to Celsius, you could do this. 
因此，我们看到如果您要将 75 华氏度转换为摄氏度，您可以这样做。

But what if you wanted to print the temperature? "75 F in degrees Celsius is the answer." 
但是如果您想打印温度呢？“75 F 的摄氏度是多少？” 

What would happen if you were to run this command? Let's do it and see. 
如果您运行此命令，会发生什么？让我们试试。

This says, "The temperature 75 F in degrees Celsius is this formula." 
这说：“75 F 的摄氏度是这个公式。”

But I think what I wanted was for it to say that this is 23.889 degrees Celsius, not to just give back the formula like this. 
但我想要的是它说这是 23.889 摄氏度，而不是仅仅像这样给出公式。

### **Using F-Strings for Calculations**

So how do you make this print out the answer of the calculation itself? 
那么，您如何使其打印出计算的答案呢？

It turns out that there's something in Python called a formatted string that looks like this. 
事实证明，Python 中有一种称为格式化字符串的东西，它看起来像这样。

Here, I've written f for formatted, so this is called an f-string, and I've taken this calculation and I've put it within curly braces. 
在这里，我写了 f 代表格式化，所以这称为 f-string，我将这个计算放在大括号中。

That's what this is. This is an open curly brace, and this is a closed curly brace, also called a curly bracket. 
这就是这个。这是一个打开的花括号，这是一个关闭的花括号，也称为花括号。

If I run this with shift enter, it now says, "The temperature of 75 F in Celsius is 23.89 Celsius." 
如果我按 Shift + Enter 运行它，它现在说：“75 F 的摄氏度是 23.89 摄氏度。”

So this is a useful tool to insert calculations and other types of data into strings. 
因此，这是一个将计算和其他类型的数据插入字符串的有用工具。

You'll be using this throughout subsequent lessons and courses as well. 
您将在后续的课程和课程中使用它。

What the F character here does is it tells Python, "This is not a regular string; it's a formatted string," and it tells Python to look for the things within curly braces and to do calculations within the curly braces. 
这里的 F 字符的作用是告诉 Python：“这不是一个普通字符串；它是一个格式化字符串。”它告诉 Python 查找花括号中的内容，并在花括号内进行计算。

### **Another Example: Dog Age Calculation**

Let's look at another example. Let's say Isabel is 28 years old. 
让我们看另一个例子。假设 Isabel 28 岁。

You can print "Isabel is 28 years old." 
您可以打印“Isabel 28 岁”。

Now, in some countries, it's a fun concept of what is someone's dog age, because people live longer than dogs on average. 
现在，在某些国家，狗的年龄是一个有趣的概念，因为人类的平均寿命比狗长。

Someone's so-called dog age is supposedly one-seventh their real human age. 
所谓的狗年龄据说是其真实人类年龄的七分之一。

And so if I were to try to compute Isabel's dog age and do this, it wouldn't work. 
因此，如果我试图计算 Isabel 的狗年龄并这样做，它将不起作用。

It just says, "Well, this is 28 divided by seven." 
它只是说：“好吧，这是 28 除以 7。”

But here's how you can fix it. 
但这是您可以修复它的方法。

I'm going to add F to tell it is an F-string, add 28 over seven in curly braces. 
我将添加 F 来告诉它这是一个 F-string，在花括号中添加 28 除以 7。

And if I do that, then it says, "Isabel is four dog years old." 
如果我这样做，那么它会说：“Isabel 是四岁狗年。”

### **How Python Interprets F-Strings**

You saw both of these examples of an F-string. 
您看到了这两个 F-string 的例子。

I'd like to walk through step-by-step how Python interprets F-strings so that you know exactly what's happening under the hood. 
我想逐步讲解 Python 如何解释 F-string，以便您确切了解底层发生了什么。

When you print a string, there's not an F-string; it tells Python to display the string to the screen. 
当您打印一个字符串时，没有 F-string；它告诉 Python 将字符串显示在屏幕上。

That's what the print command does. 
这就是打印命令的作用。

Python looks at the opening and closing parentheses to find the string that it is asked to print. 
Python 查看打开和关闭的括号以查找它被要求打印的字符串。

The open and close quotation marks tell it where the string is, and so it prints as well as "20 years old" character by character. 
打开和关闭的引号告诉它字符串的位置，因此它逐个字符地打印“20 岁”。

In contrast, this is what happens with an F-string. 
相比之下，这就是 F-string 的工作原理。

Same as before, the print command has open and close parentheses that tell Python what to print. 
与之前一样，打印命令具有打开和关闭的括号，告诉 Python 要打印什么。

And here, we're giving the print command an F-string, or formatted string. 
在这里，我们给打印命令一个 F-string 或格式化字符串。

So Python looks for the open and close quotation marks to look for the string, but it also looks for any opening and closing curly braces in order to figure out which of the calculations you should carry out inside the curly braces. 
因此，Python 查找打开和关闭的引号以查找字符串，但它还查找任何打开和关闭的花括号，以确定您应该在花括号内进行哪些计算。

In this case, 28 divided by 7, when you do the calculation is 4.0. 
在这种情况下，28 除以 7，计算结果是 4.0。

And so it plugs in 4.0. 
因此，它插入 4.0。

And so it prints out, "Isabel is 4.0 dog years old." 
因此，它打印出：“Isabel 是 4.0 狗年。”

And that's why this is what it ends up printing. 
这就是它最终打印的内容。

### **Formatting the Output**

Now this printed Isabel about 4.0 dollars. 
现在这打印出 Isabel 大约 4.0 美元。

What do you want us to print it out as a whole number without the point zero decimal place? 
您希望我们将其打印为没有小数点零的整数吗？

To do that, you can also ask the chatbot, "How do I modify this code to print the answer without any characters after the decimal place?" 
为此，您还可以询问聊天机器人：“我该如何修改此代码以打印没有小数点后字符的答案？”

Here's the original code. 
这是原始代码。

Then the chatbot tells us, "You can use a colon .0f format specifier to remove characters." 
然后聊天机器人告诉我们：“您可以使用冒号 .0f 格式说明符来删除字符。”

Here's the modified code. 
这是修改后的代码。

Let me just copy this code. 
让我复制这段代码。

And let's run this. 
让我们运行这个。

And now it says, "Isabel is four dog years old." 
现在它说：“Isabel 是四岁狗年。”

Just for fun, if you're curious, you can actually do .0f up here as well. 
只是为了好玩，如果您感兴趣，您实际上可以在这里做 .0f。

So it says 24 degrees, or it turns out if you do .1f, it prints one decimal place, .2f, it prints the answer to two decimal places. 
所以它说 24 度，或者如果您做 .1f，它打印一个小数位，.2f，它打印两个小数位的答案。

The important thing is not to remember this colon .0f syntax. 
重要的是不要记住这个冒号 .0f 语法。

The important thing to remember is if you want to make a modification to your code, ask the chatbot to help you out with, "How do I do this little thing?" 
重要的是要记住，如果您想对代码进行修改，请询问聊天机器人以帮助您，“我该如何做这个小事？”

That's often a good way to help you accomplish the task you want. 
这通常是帮助您完成所需任务的好方法。

### **Multi-Line F-Strings**

Now, so here we've used a single line f-string. 
现在，我们使用了单行 f-string。

I want to show you just briefly the multi-line f-string. 
我想简要向您展示多行 f-string。

So this is a multi-line string as indicated by the triple quotes, and I've put F in front. 
因此，这是一个多行字符串，由三重引号表示，我在前面加了 F。

And here, I actually have two pairs of curly braces with calculations in between. 
在这里，我实际上有两对带有计算的花括号。

And so this illustrates how to convert from the metric system to the American or the imperial system. 
因此，这说明了如何从公制系统转换为美国或英制系统。

A fluid ounce of milk is this number of milliliters, and 100 ml of water is this fluid ounce. 
一盎司牛奶是这个毫升数，100 毫升水是这个流体盎司。

And if we run this, you know, it prints out these answers. 
如果我们运行这个，您知道，它会打印出这些答案。

And again, just for fun, if you want to print this just to two decimal places, say, we can do .2f here and here, and get these answers that look maybe a little bit simpler. 
同样，仅仅为了好玩，如果您想将其打印为两位小数，我们可以在这里和这里做 .2f，并获得这些看起来可能更简单的答案。

### **Conclusion and Next Steps**

Now, you may have noticed that while the F-string gives us the answer we want, it looks a little bit messy. 
现在，您可能已经注意到，虽然 F-string 给了我们想要的答案，但它看起来有点乱。

Here it is a formula right in the middle of a string. 
这里是一个公式，正好在字符串的中间。

In the next lesson, we will go through a pretty fundamental concept of programming languages, which is variables, that would make your code much easier to read and much easier for others to use as well. 
在下一课中，我们将介绍编程语言的一个基本概念，即变量，这将使您的代码更易于阅读，也更易于他人使用。

After this video, I hope you try out the exercises at the bottom of the Jupyter Notebook and practice with F-strings to see if you can get your code to print out some math calculations in a nicely formatted way. 
在观看完此视频后，我希望您尝试在 Jupyter Notebook 底部的练习中练习 F-strings，看看您是否可以让代码以良好的格式打印出一些数学计算。

I hope you have fun with that, and I look forward to seeing you in the next video, where we'll talk about variables. 
我希望您对此感到愉快，我期待在下一个视频中见到您，我们将讨论变量。

## **Summary**

In this video, we explored how to use f-strings in Python to format strings and include calculations. 
在这个视频中，我们探讨了如何在 Python 中使用 f-strings 来格式化字符串并包含计算。

We learned how to convert temperatures and calculate "dog years" using f-strings. 
我们学习了如何使用 f-strings 转换温度和计算“狗年”。

Additionally, we discussed how Python interprets f-strings and how to format outputs to display whole numbers or specific decimal places. 
此外，我们讨论了 Python 如何解释 f-strings 以及如何格式化输出以显示整数或特定小数位。

Finally, we briefly touched on multi-line f-strings and the importance of variables in programming. 
最后，我们简要介绍了多行 f-strings 和变量在编程中的重要性。

I encourage you to practice using f-strings in your coding exercises. 
我鼓励您在编码练习中练习使用 f-strings。