## **Understanding Data in Computer Programming and AI**

You may have heard others say that data is really important for computer programming and for AI. But what is data? Let's take a look. Here are a few examples of data you might encounter in your day-to-day life. If you were to search online for a map of the population density of your country, that's data showing where people are living in a given region. Or if you were to look at weekly weather conditions in the city, the numbers showing the daily temperature would be data. Or if you look up stock prices, highs and lows, those numbers are also data.

你可能听说过别人说数据对计算机编程和人工智能非常重要。但数据是什么呢？让我们来看看。这里有一些你在日常生活中可能遇到的数据示例。如果你在网上搜索你所在国家的人口密度地图，那就是显示人们在特定区域居住的位置的数据。或者如果你查看城市的每周天气状况，显示每日温度的数字就是数据。或者如果你查找股票价格，最高和最低价，那些数字也是数据。

### **Types of Data**

Python or computer programs can process certain types of data. One type of data is text data. So "A" is a piece of text. The word "egg" is a piece of text. "My favorite activity is hiking" is a piece of text. And Python can print out text and, as we'll see later, also do other things with text. Program managers can also process and manipulate numbers like pi (3.14) or other numbers. Other types of data you may have heard of computers processing include tabular data like spreadsheets or pictures, which are also another form of data, as well as audio.

Python或计算机程序可以处理某些类型的数据。数据的一种类型是文本数据。所以“A”是一个文本片段。单词“egg”是一个文本片段。“我最喜欢的活动是远足”是一个文本片段。Python可以输出文本，正如我们稍后将看到的，还可以对文本执行其他操作。程序管理者还可以处理和操作像pi（3.14）这样的数字或其他数字。你可能听说过计算机处理的其他类型数据包括像电子表格这样的表格数据，或者图片，这也是另一种数据形式，以及音频。

### **Understanding Strings in Python**

Almost all data in computers turns into either text or numbers. It turns out that an image is made out of pixels, and the way a computer stores an image is by storing a lot of numbers, showing maybe how much each pixel exhibits red, green, or blue, the three primary colors. And sound too is stored as a lot of numbers in a computer. It turns out sound is made out of very rapid variations in air pressure, and it's by storing these different measurements of air pressure as a bunch of numbers that our computer stores sound.

几乎所有计算机中的数据都转化为文本或数字。事实证明，图像是由像素组成的，计算机存储图像的方式是存储大量数字，显示每个像素展现红色、绿色或蓝色的程度，这三种是主要颜色。声音在计算机中也以大量数字的形式存储。事实证明，声音是由空气压力的快速变化组成的，计算机通过将这些不同的空气压力测量值存储为一堆数字来存储声音。

### **Working with Strings**

So the two most important types of data we'll process are text and numbers. Let's start with text. "Hello World" is an example of a snippet of text that's called a string in Python. The word "string" comes from thinking of "Hello World" as a string of letters. To specify a string in Python, here are the key components. There are double quotation marks that we use to mark the start and the end of the string. And then the text is in between these quotation marks. Technically, strings in Python are any combination of text, number, or symbol characters enclosed in double quotation marks.

因此，我们将处理的两种最重要的数据类型是文本和数字。让我们从文本开始。“Hello World”是一个文本片段的例子，在Python中称为字符串。单词“字符串”来源于将“Hello World”视为字母的字符串。要在Python中指定字符串，这里是关键组件。我们使用双引号来标记字符串的开始和结束。然后文本就在这些引号之间。严格来说，Python中的字符串是任何组合的文本、数字或符号字符，均被双引号包围。

### **Examples of Strings**

In this string, everything between the quotation marks is part of the string, including the space. So here are some examples of strings you could store in Python: "Hello world", or "my favorite drink is Earl Grey tea", or a funny character like that, or "here's 2.99" stored as a string. And I'll share in a second what's the difference between 2.99 stored as a string versus stored as a number.

在这个字符串中，引号之间的所有内容都是字符串的一部分，包括空格。所以这里有一些你可以在Python中存储的字符串示例：“Hello world”，或者“我最喜欢的饮料是伯爵茶”，或者像这样的搞笑角色，或者“这里是2.99”作为字符串存储。接下来我将分享2.99作为字符串存储与作为数字存储之间的区别。

### **Multi-line Strings**

Now, it turns out that there's another way to store strings in Python. If you use triple quotation marks, then you can store a multi-line string, meaning a string with an enter in it. And so here's an example of a multi-line string. I'm using triple quotes; I'm going to insert an enter here. And if I run this, you see that all these spaces are actually part of that multi-line string. So if you don't want all these spaces, you have to run it like this and feel free to edit the code and play with this.

现在，事实证明，在Python中还有另一种存储字符串的方法。如果你使用三重引号，那么你可以存储一个多行字符串，意味着一个包含换行的字符串。所以这是一个多行字符串的例子。我使用三重引号；我将在这里插入一个换行符。如果我运行这个，你会看到所有这些空格实际上是那个多行字符串的一部分。所以如果你不想要所有这些空格，你必须像这样运行它，并随意编辑代码并进行尝试。

### **Error Handling in Strings**

In contrast, if you were to try to write this with a single quote, this will generate an error message. Let me show you that right now. Because there's an enter here, Python thinks of this as two lines. The first line of code is print "hello world" without a closing quote and closing parentheses. And so, it tries to run this first line, and so there's an error. Whereas in contrast, if you use triple quotes, then Python knows you're trying to write a multi-line string, and this does not generate an error.

相反，如果你尝试用单引号写这个，将会生成一个错误信息。让我现在给你展示一下。因为这里有一个换行符，Python将其视为两行。第一行代码是print "hello world"，没有关闭引号和关闭括号。因此，它尝试运行这一行，所以会出现错误。而如果你使用三重引号，Python就知道你想写一个多行字符串，这不会产生错误。

### **Checking Data Types**

Now, it turns out that Python lets you check what type a particular piece of data is. You've seen this code: print "hello world". Print is a function or a command you can tell Python to execute. I want to show you a different function, which is the type function. If you were to tell Python, type "hello world", then it will output str, which tells you that this is a string.

现在，事实证明，Python允许你检查特定数据的类型。你已经看到这段代码：print "hello world"。Print是一个函数或命令，你可以告诉Python执行。我想给你展示一个不同的函数，即type函数。如果你告诉Python，type "hello world"，那么它将输出str，这告诉你这是一个字符串。

### **Understanding Integers and Floats**

So here's type "Andrew", and then we hit shift enter. It outputs a string str because this "Andrew" here is a string. If you were to do this with a multi-line string, this is also a string; it's the exact same type as the string "Andrew", it's just that the string has a different piece of text in it. Now, if I were to tell it what's the type of "2.99" in quotation marks, this is a string. Now, let me do something different. I'm gonna say type of 100. It turns out the type of 100 is a number, and in particular, it is a type of number called an integer, meaning it's a number without the decimal point.

所以这里是type "Andrew"，然后我们按下shift enter。它输出一个字符串str，因为这里的"Andrew"是一个字符串。如果你用一个多行字符串这样做，这也是一个字符串；它与字符串"Andrew"的类型完全相同，只是字符串中包含的文本不同。现在，如果我告诉它"2.99"的类型，这也是一个字符串。现在，让我做点不同的事情。我将说type of 100。事实证明，100的类型是一个数字，特别是它是一种称为整数的数字类型，意味着这是一个没有小数点的数字。

### **Understanding Floats**

In contrast, if we were to do type of 2.99, then this is a float. A float is another way that Python stores or represents numbers, but numbers with a decimal point. So Python has two primary ways to store or represent numbers, which are integers and floats. Integers represent numbers with no decimal part, like 42, 100, negative 9, 0. And floats have digits after the decimal place; numbers like 3.14, 2.99, negative 0.03, and so on are floats.

相反，如果我们做type of 2.99，那么这就是一个浮点数。浮点数是Python存储或表示数字的另一种方式，但它是带有小数点的数字。因此，Python有两种主要方式来存储或表示数字，即整数和浮点数。整数表示没有小数部分的数字，如42、100、-9、0。而浮点数在小数点后有数字；像3.14、2.99、-0.03等数字都是浮点数。

### **Using Python as a Calculator**

So please feel free to pause the video and plug in your own different numbers and run print or type on them and see what results you get. One of the ways I often use Python is as a calculator. If you want to do addition, like what's 2 plus 6, you can actually write a Python command to say print 2 plus 6 or print 57 minus 40 or multiplication or division.

所以请随意暂停视频，输入你自己的不同数字，并运行print或type，看看你得到什么结果。我经常使用Python的一种方式是作为计算器。如果你想做加法，比如2加6等于多少，你实际上可以写一个Python命令来表示print 2 plus 6，或者print 57 minus 40，或者乘法或除法。

### **Editing Calculations**

The reason I do this in Python is because if I'm trying to add a lot of numbers and make a mistake, I can actually go back and edit one of the numbers and have Python redo that calculation. So for example, if I run a business selling, say, lemonade, and I want to total up the sales over the last 12 months, I might type something like this and have it print out the sum. But I find that I actually made a typo. I can actually go back and say, oh, yes, back in March, we didn't sell 43 units. We actually sold 45 units and just edit it and get an updated answer like that.

我这样做的原因是因为如果我试图添加很多数字并且出错，我实际上可以回去编辑其中一个数字，让Python重新计算。因此，例如，如果我经营一家卖柠檬水的商店，我想计算过去12个月的销售总额，我可能会输入这样的内容并让它打印出总和。但我发现我实际上打错了字。我可以回去说，哦，是的，回到三月，我们没有卖出43个单位。我们实际上卖出了45个单位，只需编辑它并得到更新的答案。

### **Advanced Calculations**

So I actually find using Python more convenient than using my personal handheld calculator because I can go back and edit these calculations. So far, we've done just arithmetic. It turns out that if you have other things you want to do, say you have money in the bank account earning 5% interest rate, and you want to know how much you have after 10 years. So you need to compute 1.05 to the power of 10. But if you're not sure how to do that, you can go to the chatbot to ask it, how do I compute 1.05 to the power of 10? And if you do that, it shows this answer that is the double star operator, 1.05 to the power of 10, that'll put 1.62. So for every dollar you have, you end up with $1.62 after 10 years.

所以我实际上发现使用Python比使用我的个人手持计算器更方便，因为我可以回去编辑这些计算。到目前为止，我们只做了算术。事实证明，如果你有其他事情想做，比如你在银行账户中有钱，赚取5%的利率，你想知道10年后你有多少。因此，你需要计算1.05的10次方。但如果你不确定如何做到这一点，你可以去聊天机器人询问，如何计算1.05的10次方？如果你这样做，它会显示这个答案，即双星运算符，1.05的10次方，结果是1.62。因此，对于你拥有的每一美元，10年后你将得到1.62美元。

### **Order of Operations**

Lastly, when manipulating numbers in Python, one thing to be aware of is the order of operations. If you are converting temperature from Celsius to Fahrenheit, then you have to first subtract 32 from the temperature in Fahrenheit and then multiply by 5 over 9. So if it's 75 degrees Fahrenheit and you want to convert it to Celsius, if you were to write this code, then Python will do this first. It'll first take 32, multiply it by 5 over 9, and this will result in an incorrect answer.

最后，在Python中操作数字时，需要注意的一件事是运算顺序。如果你要将温度从摄氏度转换为华氏度，那么你必须首先从华氏温度中减去32，然后再乘以5/9。因此，如果是75华氏度，你想将其转换为摄氏度，如果你写下这段代码，那么Python将首先执行这个。它会首先取32，乘以5/9，这将导致错误的答案。

### **Using Parentheses for Clarity**

So using brackets or parentheses like these tells Python in what order you want it to carry out these operations. The order of operations is the same as in normal math where you multiply and divide before you do addition and subtraction. That's why in code, this generates an incorrect conversion from degrees Fahrenheit to Celsius, whereas this generates the correct conversion, where 75 degrees Fahrenheit is 23.889 degrees Celsius.

因此，使用括号或圆括号告诉Python你希望它以什么顺序执行这些操作。运算顺序与正常数学中的顺序相同，即在进行加法和减法之前先进行乘法和除法。这就是为什么在代码中，这会生成从华氏度到摄氏度的错误转换，而这个则生成正确的转换，其中75华氏度等于23.889摄氏度。

### **Conclusion and Next Steps**

And so that's it. You've now seen data types in Python, as well as how to use Python as a calculator. And this by itself is actually a very powerful tool. Before you go on to the next video, I encourage you to try out the exercises at the end of the notebook to practice what you've learned. And always remember that you can ask the chatbot at any point for help. When you're learning to code, building the habit of asking the chatbot is a very useful one. In the next video, we'll learn about a key technique for printing things in Python called f-strings, and this will allow you to print out both strings and numbers together. So please try the exercises, and I will then see you in the next video.

所以就是这样。你现在已经看到了Python中的数据类型，以及如何将Python用作计算器。仅此本身就是一个非常强大的工具。在你进入下一个视频之前，我鼓励你尝试笔记本末尾的练习，以练习你所学到的内容。并且请始终记住，你可以随时向聊天机器人寻求帮助。当你学习编码时，养成向聊天机器人提问的习惯是非常有用的。在下一个视频中，我们将学习一种在Python中打印内容的关键技术，称为f-strings，这将允许你同时打印字符串和数字。所以请尝试这些练习，然后我将在下一个视频中见到你。

## **Summary**

In this text, we explored the importance of data in computer programming and AI, defining data and providing examples from everyday life. We discussed different types of data, focusing on text and numbers, and how Python handles them, including strings, integers, and floats. We also covered practical applications of Python as a calculator, the significance of order of operations, and the importance of using parentheses for clarity. Finally, we encouraged practicing coding skills and looking forward to learning about f-strings in the next video.

在这段文字中，我们探讨了数据在计算机编程和人工智能中的重要性，定义了数据并提供了日常生活中的示例。我们讨论了不同类型的数据，重点关注文本和数字，以及Python如何处理它们，包括字符串、整数和浮点数。我们还涵盖了Python作为计算器的实际应用，运算顺序的重要性，以及使用括号以确保清晰度的重要性。最后，我们鼓励练习编码技能，并期待在下一个视频中学习f-strings。