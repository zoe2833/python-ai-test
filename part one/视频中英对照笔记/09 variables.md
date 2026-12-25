## **Understanding Variables in Computer Programming**

In computer programming, variables are a fundamental concept related to how you store as well as process data. Let's take a look at what this means. 

在计算机编程中，变量是一个基本概念，涉及到如何存储和处理数据。让我们来看看这意味着什么。

Please run every code cell in this lesson in the same order as I do from top to bottom. This is important. If you don't run every code cell in the same order, you might have unexpected errors pop up.

请按照我从上到下的顺序运行本课程中的每个代码单元。这很重要。如果您不按照相同的顺序运行每个代码单元，您可能会遇到意想不到的错误。

Let me start by illustrating this with a code snippet. I'm going to say age equals 28. What this does is it creates a variable and stores the value 28 to it. 

让我通过一个代码片段来说明这一点。我将说年龄等于28。这会创建一个变量并将值28存储到其中。

Now if I say print age, guess what this will do? This prints out the number 28. 

现在如果我说打印年龄，猜猜这会怎么做？这会打印出数字28。

Let's look in detail at what just happened here. With the line of code age equals 28, what you're telling Python to do is to create a space, which you can think of as an empty box to store the number 28. 

让我们详细看看刚刚发生了什么。通过代码行年龄等于28，您告诉Python做的是创建一个空间，您可以将其视为一个空盒子来存储数字28。

So whenever I use this variable age, Python knows I mean 28. Now, I can decide to change what age stores. If I were to have a line of code that says age equals five, this is my daughter's age, then what this is saying is, forget the old value that we stored in the box 28, let's get rid of that and store the value five inside this box instead. 

因此，每当我使用这个变量年龄时，Python知道我指的是28。现在，我可以决定更改年龄存储的内容。如果我有一行代码说年龄等于5，这是我女儿的年龄，那么这就是说，忘记我们存储在盒子里的旧值28，让我们把它去掉，改为在这个盒子里存储值5。

So now age is equal to 5. So to illustrate that in code, at this moment age is equal to 28. But if we were to now say age equals 5 and then print age, age has now been replaced with the number 5. 

所以现在年龄等于5。为了在代码中说明这一点，此时年龄等于28。但是如果我们现在说年龄等于5，然后打印年龄，年龄现在已被数字5替换。

Variables can be used to store strings or numbers. In the example we saw, we assigned the value 28 to age, or you can have a variable called name and assign to it the string "auto." 

变量可以用来存储字符串或数字。在我们看到的例子中，我们将值28分配给年龄，或者您可以有一个名为名称的变量，并将字符串“auto”分配给它。

Or if you have a garden gnome, you can create a variable called gnomeHeight and save the number 12.7. Let's take a look at how this works in code. 

或者如果您有一个花园侏儒，您可以创建一个名为gnomeHeight的变量并保存数字12.7。让我们看看这在代码中是如何工作的。

So I'm going to say name equals "auto," gnomeHeight equals 12.7. And if I were to use an F-string to print the variable age, this will print age 5. 

所以我将说名称等于“auto”，gnomeHeight等于12.7。如果我使用F字符串打印变量年龄，这将打印年龄5。

And similarly, now that I've set name to "auto" and gnomeHeight to 12.7, I can print name "auto" gnomeHeight 12.7. 

同样，现在我已经将名称设置为“auto”，将gnomeHeight设置为12.7，我可以打印名称“auto”gnomeHeight 12.7。

When you're defining variables, it's important to use the exact same name. So if I were to change this to gnomeHeight, this won't work. This will generate an error message. 

在定义变量时，使用完全相同的名称是很重要的。因此，如果我将其更改为gnomeHeight，这将不起作用。这将生成错误消息。

See, I've used the exact same name for it to be correct and switching the load from lowercase to uppercase confuses Python. 

请看，我使用了完全相同的名称以使其正确，而将负载从小写切换到大写会使Python感到困惑。

So variables can be used to give a value, like someone's age, a name to use later in one or more places. 

因此，变量可以用来给一个值，比如某人的年龄，赋予一个名称，以便在一个或多个地方稍后使用。

Another common use available is to use the same name to refer to a value that changes. 

另一个常见的用法是使用相同的名称来引用一个变化的值。

So for example, if you are playing the game of Tetris, your score may start off with zero, but after you play for a while, your score increases to 50 and then to 450. 

例如，如果您正在玩俄罗斯方块游戏，您的得分可能从零开始，但在玩了一段时间后，您的得分增加到50，然后到450。

After the game ends, you save the high score to memorialize your accomplishment playing Tetris. 

游戏结束后，您保存高分以纪念您在玩俄罗斯方块时的成就。

In this example, your score may start off as zero, but then after you've earned another 50 points in the game, we can set score equals score plus 50. 

在这个例子中，您的得分可能从零开始，但在您在游戏中获得另外50分后，我们可以设置得分等于得分加50。

What this means is, take the old value of score, add 50 to it, and use the assignment operator. 

这意味着，取得分的旧值，加50，并使用赋值运算符。

Dear computer, please take the old value of score and replace it with the new value of score, which is score plus 50. 

亲爱的计算机，请取得分的旧值，并将其替换为得分的新值，即得分加50。

And now if you earn another 100 points, you're going to take the old value of score, which is 50, add 100 to it, store that in the box labeled score, and so now your score is 150. 

现在，如果您再获得100分，您将取得分的旧值，即50，添加100，并将其存储在标记为得分的盒子中，因此现在您的得分是150。

If you earn another 300 points in the game, now the score is 450, and if you say your final score is score, this would print 450. 

如果您在游戏中再获得300分，现在得分是450，如果您说您的最终得分是得分，这将打印450。

Now, some things about variable names. If you were to try my score equals 450, this generates an error message. 

现在，关于变量名称的一些事情。如果您尝试我的得分等于450，这会生成错误消息。

Because names are variables, you cannot contain spaces in them. If you want to space, use instead an underscore like that, and that will work. 

因为名称是变量，您不能在其中包含空格。如果您想要空格，请使用下划线，这样就可以了。

If I hadn't told you this, you can also find out from the chatbot on why doesn't this code work. 

如果我没有告诉您这一点，您还可以通过聊天机器人查找为什么这段代码不起作用。

And this will then tell you, see, you can put an underscore or just eliminate the space. 

这将告诉您，您可以放一个下划线或直接消除空格。

Let's look at a fun dog age example. Let's say our friend Otto is 49 years old and so if you want to compute his dog age, you would print 49 divided by 7, which is 7. 

让我们看看一个有趣的狗年龄示例。假设我们的朋友奥托49岁，所以如果您想计算他的狗年龄，您将打印49除以7，结果是7。

If you want to print out all those dog ages, you could do so like this. All those ages in dog years is 7.0. 

如果您想打印出所有这些狗的年龄，您可以这样做。所有这些以狗年计算的年龄是7.0。

I can define a variable, dog age equals 49 divided by 7. And now dog age is going to be equal to seven. 

我可以定义一个变量，狗年龄等于49除以7。现在狗的年龄将等于7。

And where this comes in handy is if I want to write a paragraph of text that refers to all those dog ages multiple times. 

而这在我想写一段多次提到所有狗年龄的文本时非常方便。

Before we had variables, you could write this. It's just a little bit annoying to write 49 divided by seven multiple times. 

在我们有变量之前，您可以这样写。多次写49除以7有点烦人。

And if all dogs ever become a year older, then we need to go to the code and change this to 50 multiple times. 

如果所有的狗都变得大一岁，那么我们需要去代码中多次将其更改为50。

There's actually a better way to do this, which is you could use this code to print out the same result, having computed dog age just once. 

实际上，有一种更好的方法可以做到这一点，您可以使用此代码打印出相同的结果，只需计算一次狗的年龄。

And if ever, although ages by year, you can actually set dog age equals 50 divided by 7. 

如果每年都增加年龄，您实际上可以设置狗的年龄等于50除以7。

If I rerun this code, it now updates in all of the different places. 

如果我重新运行此代码，它现在会在所有不同的地方更新。

By defining a variable once, you could use it in multiple places. 

通过定义一个变量一次，您可以在多个地方使用它。

This is why variables help make computer programs much more efficient. 

这就是为什么变量有助于使计算机程序更加高效的原因。

You can also even change out the name Otto. If you decide you want to refer to Otto by his last name as well, like Otto Matic, then you can rerun this code and you have his full name printed out in all three places. 

您甚至可以更改名字奥托。如果您决定也想用他的姓氏来称呼奥托，比如奥托·马蒂克，那么您可以重新运行此代码，您会在所有三个地方打印出他的全名。

Otto Matic, hope you got that joke. 

奥托·马蒂克，希望您明白这个笑话。

Just to walk through in detail how f-strings and variables work together, this is the example we had just now, where the dog age was seven. 

为了详细说明f字符串和变量是如何一起工作的，这是我们刚才的例子，其中狗的年龄是7。

And so when Python finds dog age in curly braces, this causes it to check for a box with the name dog age, whereupon it finds the number 7.0, replaces that part of the f-string with 7.0. 

因此，当Python在大括号中找到狗年龄时，这会导致它检查一个名为狗年龄的盒子，然后找到数字7.0，将f字符串的那部分替换为7.0。

And similarly for the other two places, which is why it then prints out the string that you saw in the code. 

同样适用于其他两个地方，这就是为什么它会打印出您在代码中看到的字符串。

This f-string pattern that you see here, where you have some text and you insert the value of a variable to customize the string, it turns out this pattern is one that's very useful for customizing the prompt that you can then pass on to an AI language model using a Python program. 

您在这里看到的f字符串模式，其中有一些文本，您插入变量的值以自定义字符串，结果证明这种模式对于自定义提示非常有用，您可以使用Python程序将其传递给AI语言模型。

So please take some time to practice using f-strings and variables together by trying out the exercises below. 

因此，请花一些时间通过尝试下面的练习来练习将f字符串和变量一起使用。

Talk to the chatbot to help you resolve any problems you might encounter. 

与聊天机器人交谈，以帮助您解决可能遇到的任何问题。

And when you're ready, join me in the next video to take a closer look at using f-strings to build prompts for large language models. 

当您准备好时，请加入我观看下一个视频，仔细了解如何使用f字符串构建大型语言模型的提示。

## **Summary**

In summary, variables are essential in programming for storing and processing data. They allow you to assign values, change them, and refer to them throughout your code. Understanding how to define and use variables, including naming conventions and the use of f-strings, is crucial for effective programming.

总之，变量在编程中对于存储和处理数据至关重要。它们允许您分配值，改变它们，并在代码中多次引用它们。理解如何定义和使用变量，包括命名约定和f字符串的使用，对于有效编程至关重要。