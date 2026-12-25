## **Understanding the For Loop in Programming**

### **Introduction to For Loop**

In this lesson, you learn about a very important concept in programming: the for loop. This is a special code pattern or command found in many programming languages. It lets you tell the computer to repeatedly perform actions on all of the items in a list in an automated way, without rewriting code over and over. 

在本课中，您将学习编程中一个非常重要的概念：for 循环。这是一种在许多编程语言中找到的特殊代码模式或命令。它允许您告诉计算机以自动化的方式对列表中的所有项重复执行操作，而无需一次又一次地重写代码。

### **How For Loop Works**

If you have a list with many data items, a for loop allows you to tell the computer to do the same thing to item 0 (we start from 0), then item 1, item 2, and so on to all the items in the list. 

如果您有一个包含许多数据项的列表，for 循环允许您告诉计算机对项 0（我们从 0 开始）执行相同的操作，然后是项 1、项 2，依此类推，直到列表中的所有项。

### **Example of Using For Loop**

Let’s take a look. Let's start by loading some helper functions like we did before. From the previous lesson, we saw this example of a list of tasks. If I run this, it shows this list printed out down here. 

让我们来看看。让我们像之前一样加载一些辅助函数。在上一课中，我们看到了一个任务列表的示例。如果我运行这个，它会在这里打印出这个列表。

We saw how you can set `task` equal to `list of tasks[0]`, then run this, and then maybe change this to `1` and rerun this, and then change this to `2` and rerun this. This way of getting the LM to run through all three tasks felt very manual, as we needed to type and run code like this three times. 

我们看到您可以将 `task` 设置为 `list of tasks[0]`，然后运行它，然后可能将其更改为 `1` 并重新运行，然后将其更改为 `2` 并重新运行。让 LM 运行这三个任务的这种方式感觉非常手动，因为我们需要像这样输入和运行代码三次。

### **Automating with For Loop**

Let’s take a look at how you could use a for loop to automate this process. A for loop lets you repeat a set of commands for each element in the list. 

让我们看看如何使用 for 循环来自动化这个过程。for 循环允许您对列表中的每个元素重复一组命令。

This is what the code to use a for loop looks like. In plain English, this is saying, for each task in a list of tasks, let's print the response to that task. 

这是使用 for 循环的代码。用简单的英语来说，这意味着对于任务列表中的每个任务，让我们打印该任务的响应。

### **Understanding the Code Structure**

This piece of code, which is called a for loop, is equivalent to writing all of these different lines of code: `print(response, list of tasks[0])`, `print(response, list of tasks[1])`, and so on, for as many elements or items as there are in the list of tasks. 

这段代码称为 for 循环，相当于编写所有这些不同的代码行：`print(response, list of tasks[0])`、`print(response, list of tasks[1])`，依此类推，直到任务列表中的所有元素或项。

Let’s go through the details of exactly what every single part of this code is doing. 

让我们详细了解这段代码的每个部分在做什么。

- `for` here mixes a for command or a for statement.
- `task` is the name you define for the variable that would take on the value of `list of tasks[0]`, `list of tasks[1]`, `list of tasks[2]`, and so on.
- `in` is another special Python keyword, and there's the list that we had with the elements we want to go through.
- We use a colon to tell Python where the start of the command we wanted to run on every item in the list is, and that's the command that it will repeat on each element of the list.

- 这里的 `for` 混合了一个 for 命令或一个 for 语句。
- `task` 是您为变量定义的名称，该变量将获取 `list of tasks[0]`、`list of tasks[1]`、`list of tasks[2]` 等的值。
- `in` 是另一个特殊的 Python 关键字，后面是我们要遍历的元素列表。
- 我们使用冒号告诉 Python 我们想要在列表中的每个项上运行的命令的起始位置，这就是它将在列表的每个元素上重复的命令。

### **Indentation in Python**

Now, one of the special parts of this code is there are four spaces over here. In coding, we call this an indentation, and that just means `print(response)` is indented or shifted four spaces to the right. 

现在，这段代码的一个特殊部分是这里有四个空格。在编码中，我们称之为缩进，这意味着 `print(response)` 被缩进或向右移动了四个空格。

By convention, Python programmers use four spaces, and so I would recommend you stick to that convention. 

根据惯例，Python 程序员使用四个空格，因此我建议您遵循该惯例。

### **Running the Code**

Let’s take a look at this code in action. We’ve already set this `task` to be equal to this up here, and so I'm going to say `for task in list of tasks:`, and then because I wrote a colon, when I hit enter, Python already knew I wanted to indent this four spaces, so I brought my cursor there. 

让我们看看这段代码的实际运行。我们已经将 `task` 设置为上面的值，因此我将说 `for task in list of tasks:`，然后因为我写了一个冒号，当我按下回车键时，Python 已经知道我想将其缩进四个空格，所以我把光标放在那里。

Then let me just say `print(task)`. So what this will do is, it will say for each task in this list of three tasks, print out that task. 

然后让我说 `print(task)`。所以这将做的是，对于这个三项任务列表中的每个任务，打印出该任务。

If I run it (shift + enter), what you're seeing is that the task is being replaced each time by one of the items in the list of tasks. 

如果我运行它（shift + enter），您会看到任务每次都被列表中的一项替换。

### **Common Errors with For Loops**

Now let’s do `for task in list of tasks:` and now let’s print `lm response task`, and let’s run that. 

现在让我们做 `for task in list of tasks:`，现在让我们打印 `lm response task`，然后运行它。

This takes a little bit of time. There’s the first task, there’s the second task, the birthday message, and there’s the third task, the review. 

这需要一点时间。第一个任务、第二个任务、生日消息，以及第三个任务、评论。

Just to show you some common errors with for loops, if I didn’t have four spaces here, if I were to not indent this and I were to run it, this would have an error. 

为了向您展示一些常见的 for 循环错误，如果我这里没有四个空格，如果我不缩进这个并运行它，这将会出错。

But if you were to put a few spaces there, four spaces is a convention, then this would work. 

但是如果您在这里放几个空格，四个空格是一个约定，那么这将有效。

Another common mistake in using for loops is to forget the colon here. So if I were to run this, this also generates an error. 

使用 for 循环的另一个常见错误是忘记在这里加冒号。因此，如果我运行这个，这也会生成一个错误。

If you see an error, well, this actually says syntax error expected colon. 

如果您看到错误，那么这实际上说的是语法错误，期望冒号。

But if you were to see an error like this and not be quite sure exactly what to do, well, if you ask your AI Chatbot companion to please help me debug this code, and then let me paste the code there, then it's actually pretty good. 

但是如果您看到这样的错误而不太确定该怎么做，那么如果您请您的 AI 聊天机器人助手帮我调试这段代码，然后让我把代码粘贴在那里，那么它实际上是相当不错的。

It says, "Looks like there's a syntax error; a colon is missing," and then it actually fixes up the code for you. 

它会说：“看起来有一个语法错误；缺少冒号”，然后它实际上会为您修复代码。

It reminds you of the missing colon. Sometimes, all of us will just miss a colon in our code or miss a single character in our code. 

它提醒您缺少的冒号。有时，我们所有人都会在代码中错过一个冒号或错过代码中的一个字符。

Many programmers have spent many hours staring at the code to try to figure out what is that one little bug, that one little character in our code. 

许多程序员花了很多时间盯着代码，试图找出代码中的一个小错误，一个小字符。

But since AI chatbots became widely available, our ability to copy-paste our code into a chatbot to have it help us figure out what might be wrong has helped many programmers find bugs and fix them much more efficiently. 

但自从 AI 聊天机器人广泛可用以来，我们将代码复制粘贴到聊天机器人中以帮助我们找出可能出错的地方的能力，帮助许多程序员更有效地找到和修复错误。

### **Using AI for Writing Tasks**

Here’s another example where we're going to use a large language model to automate a writing task, specifically creating ice cream flavor descriptions. 

这是另一个示例，我们将使用大型语言模型来自动化写作任务，特别是创建冰淇淋口味描述。

Here are some ice cream flavors. If you want to have descriptions of each of these ice cream flavors, maybe because you're writing marketing copy or marketing text for a website. 

这里有一些冰淇淋口味。如果您想要每种冰淇淋口味的描述，也许是因为您正在为网站撰写营销文案或营销文本。

This is what you can do. You can say, `for flavor in ice cream flavors:`, and then I'm going to set the prompts to be, "For the ice cream flavor listed below, provide a captivating description they could use for promotional purposes." 

您可以这样做。您可以说 `for flavor in ice cream flavors:`，然后我将设置提示为：“对于下面列出的冰淇淋口味，请提供一个引人注目的描述，以便他们用于促销目的。”

And then here's the flavor. Lastly, I'm going to tell it to print the response for that prompt. 

然后是口味。最后，我将告诉它打印该提示的响应。

So let's run this. Here's the description of vanilla ice cream. Here's chocolate ice cream, which is actually my favorite. Strawberry ice cream, and that's mint chocolate chip ice cream. 

所以让我们运行这个。这是香草冰淇淋的描述。这是巧克力冰淇淋，实际上是我最喜欢的。草莓冰淇淋，还有薄荷巧克力片冰淇淋。

### **Indentation in Code Blocks**

One thing I want to point out is that this entire block of code is indented, meaning that all of this code is shifted by four spaces to the right. 

我想指出的一点是，这整个代码块都是缩进的，这意味着所有这些代码都向右移动了四个空格。

Python looks at what code is indented to figure out what is the code you wanted to run four times, once for each of these ice cream flavors. 

Python 查看缩进的代码以确定您想要运行四次的代码，每种冰淇淋口味运行一次。

So in contrast, if you were to run this, this won't work because this will cause Python to run `prompt = the prompts with vanilla`, then chocolate, and so on. 

因此，相比之下，如果您运行这个，这将不起作用，因为这将导致 Python 运行 `prompt = the prompts with vanilla`，然后是巧克力，依此类推。

It'll do that four times without ever calling `printlnResponse`, and only after running this highlighted code four times will it try to `printlnResponse`. 

它将这样做四次，而不调用 `printlnResponse`，只有在运行此高亮代码四次后，它才会尝试 `printlnResponse`。

And so this code won't work. Feel free to try it and see what happens. 

因此，这段代码将无法正常工作。欢迎您尝试一下，看看会发生什么。

It's only by indenting all of this code that it then runs all of this code four times, which is what you want. 

只有通过缩进所有这些代码，它才会运行所有这些代码四次，这正是您想要的。

Feel free to modify this code and play with it to see if you can understand what it's doing. 

欢迎您修改这段代码并进行尝试，以查看您是否能理解它在做什么。

### **Understanding Variable Changes**

I want to point out that as you run through this block of code, every time you run this, `flavor` takes on a different value, where it's vanilla, then chocolate, then strawberry, then mint chocolate chip. 

我想指出的是，当您运行这段代码时，每次运行时，`flavor` 的值都会不同，依次为香草、巧克力、草莓和薄荷巧克力片。

And every time you run through this code, this `prompt` variable is set to a different value. 

每次您运行这段代码时，`prompt` 变量都会被设置为不同的值。

So it runs `printout response` on a different prompt. If you want, one thing you could do is print out the prompt here so you can see the prompt before it's passed on to the large language model. 

因此，它会在不同的提示上运行 `printout response`。如果您愿意，您可以在这里打印出提示，以便在传递给大型语言模型之前查看提示。

I'm not going to run this, but feel free to pause the video and make this change and run this code if you're interested. 

我不会运行这个，但如果您感兴趣，请随时暂停视频并进行更改并运行这段代码。

### **Saving Descriptions to a List**

Now, let's look at one last example before we wrap up this video, which is we had a list of four ice cream flavors. 

现在，让我们在结束本视频之前看最后一个示例，我们有一个包含四种冰淇淋口味的列表。

What if you want to take the descriptions that the large language model is generating and save the descriptions to their own list? 

如果您想获取大型语言模型生成的描述并将描述保存到自己的列表中，该怎么办？

Let me show you how you could do that. I'm going to create a new list, `emotional_descriptions = []`, and then I'm going to create an empty list. 

让我来告诉您如何做到这一点。我将创建一个新列表，`emotional_descriptions = []`，然后我将创建一个空列表。

So open square bracket, and then without putting anything in the list, I'm going to create an empty list. 

所以打开方括号，然后不在列表中放置任何内容，我将创建一个空列表。

Then here's the code we're going to use. We're going to say `for flavor in ice cream flavors:`, and as usual, remember the colon, and then all this code is indented. 

然后这是我们要使用的代码。我们将说 `for flavor in ice cream flavors:`，并像往常一样记得冒号，然后所有这些代码都是缩进的。

So we're going to run all of this code multiple times. We'll set the prompt to be "For the ice cream flavor listed, write a captivating description." 

因此，我们将多次运行所有这些代码。我们将设置提示为“对于列出的冰淇淋口味，写一个引人注目的描述。”

Then we're going to set the `description` variable to be `get_ononse(prompt)`. 

然后我们将设置 `description` 变量为 `get_ononse(prompt)`。

So now `description` is one of those delicious descriptions of these ice cream flavors. 

所以现在 `description` 是这些冰淇淋口味之一的美味描述。

And then we're going to take `promotional_descriptions`, which starts off as an empty list, and append to it the description that we just had. 

然后我们将获取 `promotional_descriptions`，它最初是一个空列表，并将我们刚刚得到的描述附加到其中。

In the examples we've seen so far, we largely initialize the list with all of the items it needed to have, be it the list of friends' names, or the list of tasks, or the ice cream flavors. 

在我们迄今为止看到的示例中，我们主要用所需的所有项初始化列表，无论是朋友姓名的列表、任务列表还是冰淇淋口味的列表。

But it's actually a pretty common coding pattern in Python to start off with an empty list, and then repeatedly add or append items to the end of that list, and then build up that list. 

但实际上，在 Python 中，开始时使用空列表，然后重复添加或附加项到该列表的末尾并构建该列表是一种相当常见的编码模式。

### **Running the Code for Descriptions**

Let’s run this code. It'll actually take a few seconds to run because it's now calling the large language model four times to generate these descriptions. 

让我们运行这段代码。它实际上需要几秒钟才能运行，因为它现在调用大型语言模型四次以生成这些描述。

Now, if we were to print `promotional_descriptions`, then this is a list of all the four descriptions. 

现在，如果我们打印 `promotional_descriptions`，那么这就是所有四个描述的列表。

It's a little bit hard to read in this format, but if I want to print out, say, the description