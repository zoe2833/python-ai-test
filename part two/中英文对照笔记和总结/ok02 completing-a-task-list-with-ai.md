## **Course Overview**

In this course, you learn how to automate tasks with code.  
在本课程中，您将学习如何使用代码自动化任务。

That is, have Python do repetitive things, as well as sometimes make decisions for you.  
也就是说，让 Python 执行重复的任务，有时还为您做出决定。

In the previous course, the data you worked with was always a single item, such as a single name, or an age, or some other single piece of data.  
在之前的课程中，您处理的数据总是单个项目，例如单个名称、年龄或其他单个数据。

But Python has the ability, using something called a list, to store multiple pieces of data together.  
但是，Python 具有使用称为列表的东西将多个数据项一起存储的能力。

This will make it easier to tell Python to carry out repetitive tasks for you.  
这将使您更容易告诉 Python 为您执行重复的任务。

## **Using Lists in Python**

Let's take a look at how to use lists in Python.  
让我们看看如何在 Python 中使用列表。

Let's start by importing some functions that we'll use in this notebook.  
让我们先导入一些将在此笔记本中使用的函数。

I'm going to hit shift + enter and load those two functions.  
我将按 Shift + Enter 来加载这两个函数。

And now, let's say I want to write a poem for three of my friends.  
现在，假设我想为我的三个朋友写一首诗。

Here's how we could use a large language model to do it.  
这就是我们如何使用大型语言模型来做到这一点。

I'm going to set the variable name to be the name of my first of the three friends, which is Tommy.  
我将把变量名称设置为我三个朋友中的第一个朋友的名字，即 Tommy。

Now, here's a prompt using an F-string, which you learned about in the previous course, which says, "Write a full-line birthday poem for my friend, then insert the name here. The poem should be inspired by the first letter of my friend's name."  
现在，这里有一个使用 F 字符串的提示，您在之前的课程中学习过，它说：“为我的朋友写一首完整的生日诗，然后在这里插入名字。诗应该受到我朋友名字首字母的启发。”

Let's run that.  
让我们运行它。

And so this outputs, "Terrific Tommy, full of cheer."  
因此，这输出了：“了不起的 Tommy，充满欢笑。”

That's pretty cool; I like that.  
这很酷，我喜欢这个。

And I want to write these poems for three of my friends, so if I want to now go on to my second friend, I will set the variable name to now be Isabel, and then rerun this.  
我想为我的三个朋友写这些诗，所以如果我现在想继续我的第二个朋友，我将把变量名称设置为 Isabel，然后重新运行这个。

And now here's a poem for Isabel: "Infinite joy and laughter," and so on.  
现在这是为 Isabel 写的诗：“无尽的欢乐与笑声”，等等。

Wow, another nice poem.  
哇，又一首不错的诗。

Then finally for the third friend, Daniel, we now get "Dashing Daniel, dear Andrew," and so on.  
最后，对于第三个朋友 Daniel，我们得到了“英俊的 Daniel，亲爱的 Andrew”，等等。

As a reminder, if you run these cells yourself, remember to run them in the same order as I was as well, because running the cells in a different order may result in an unexpected error.  
提醒一下，如果您自己运行这些单元，请记得按照我之前的顺序运行它们，因为以不同的顺序运行单元可能会导致意外错误。

But you saw that this process of writing three poems was a little bit repetitive.  
但您看到写三首诗的过程有点重复。

I had to go here, set the name three times to different values, and then run the prompt and print the response three times.  
我必须在这里将名字设置三次为不同的值，然后运行提示并打印响应三次。

It turns out using lists in Python lets you store the names of all three friends at the same time, and then eventually, we'll give you a more efficient way to generate these three poems.  
事实证明，使用 Python 中的列表可以让您同时存储所有三个朋友的名字，最终，我们将为您提供一种更有效的方法来生成这三首诗。

## **Creating a List**

Let's take a look.  
让我们看看。

Here's how we can create our first list.  
这就是我们如何创建第一个列表。

I'm going to say `friends_list`.  
我将说 `friends_list`。

This is another variable, but this variable will take the value of a list.  
这是另一个变量，但这个变量将取列表的值。

And this is how it works.  
这就是它的工作原理。

I'm going to open square brackets that tell Python I want to create a list.  
我将打开方括号，告诉 Python 我想创建一个列表。

And then the first item of the list is Tommy, which, as you saw from the previous courses, is a string, and then a comma.  
然后列表的第一个项目是 Tommy，正如您在之前的课程中看到的那样，这是一个字符串，然后是一个逗号。

And then the second item, Isabel, comma, and then the third item, Daniel.  
然后第二个项目是 Isabel，逗号，然后第三个项目是 Daniel。

And then lastly, close square brackets here in order to tell Python that this is the end of the list.  
最后，在这里关闭方括号，以告诉 Python 这是列表的结束。

And if I were to run this, I've now created a new variable called `friends_list` that stores three pieces of data: Tommy, Isabel, and Daniel all at the same time.  
如果我运行这个，我现在创建了一个名为 `friends_list` 的新变量，它同时存储三条数据：Tommy、Isabel 和 Daniel。

If you now tell Python to print `friends_list` and run that, it now prints back out this list.  
如果您现在告诉 Python 打印 `friends_list` 并运行它，它现在会将此列表打印出来。

Let's take a look at how lists work.  
让我们看看列表是如何工作的。

We wrote this piece of code that said `friends_list = [Tommy, Isabel, Daniel]`, and you can think of this as creating a set of little trailers or a set of little cards shown here, each of which can hold a single piece of data.  
我们写了这段代码，表示 `friends_list = [Tommy, Isabel, Daniel]`，您可以将其视为创建一组小拖车或一组小卡片，每个卡片可以容纳一条数据。

So this card here holds the piece of data Tommy, the next one Isabel, and this last one Daniel.  
所以这里的卡片包含数据 Tommy，下一个是 Isabel，最后一个是 Daniel。

And `friends_list` is like a little tractor that puts together and allows you to assemble these three little cards together, each of which has one of these three friends' names.  
而 `friends_list` 就像一个小拖拉机，将这三张小卡片组合在一起，每张卡片都有这三个朋友的名字之一。

Now, each of these little cards also has a number associated with it.  
现在，这些小卡片每个都有一个相关的数字。

That's what these numbers 0, 1, and 2 are.  
这就是这些数字 0、1 和 2 的含义。

Whereas people often start counting from one, so we said Tommy's the first name, Isabel the second, and Daniel is the third, computers and the Python programming language in particular, like to start counting from zero rather than counting from one.  
而人们通常从一开始计数，所以我们说 Tommy 是第一个名字，Isabel 是第二个，Daniel 是第三个，计算机，尤其是 Python 编程语言，喜欢从零开始计数，而不是从一开始计数。

So that's why this first card is actually numbered with zero because it starts counting from zero, not from one.  
这就是为什么这张第一张卡片实际上标记为零，因为它是从零开始计数，而不是从一开始计数。

And then the next one is card number one, and then the one after that is card number two.  
然后下一个是卡片编号一，之后的一个是卡片编号二。

These numbers will be important later when we want to refer to specific items.  
这些数字在我们想要引用特定项目时将很重要。

Sometimes you say specific elements in this list of three items.  
有时，您会在这三个项目的列表中说特定元素。

You will see later in this course that we'll be able to add, delete, retrieve, or edit different elements or different items in this list.  
您将在本课程后面看到，我们将能够在此列表中添加、删除、检索或编辑不同的元素或项目。

## **Creating a List in Code**

Let's go over the exact code needed to create a list.  
让我们看看创建列表所需的确切代码。

There is the list of a name, which is `friends_list`.  
这是一个名称列表，即 `friends_list`。

Then the equal sign to say we're going to set `friends_list` to be equal to this list on the right.  
然后是等号，表示我们将把 `friends_list` 设置为等于右侧的列表。

The square brackets indicate the start and end of the list.  
方括号表示列表的开始和结束。

And then in the middle are the elements or the items of the list separated by commas.  
然后在中间是用逗号分隔的列表元素或项目。

So if you remember the `type` function, if we ask what is the type of the `friends_list` we created, you find that it is a list.  
因此，如果您记得 `type` 函数，如果我们询问我们创建的 `friends_list` 的类型，您会发现它是一个列表。

And you remember the `len` function, which tells you the length of a string.  
您还记得 `len` 函数，它告诉您字符串的长度。

It turns out you can also ask what's the length of a list.  
事实证明，您也可以询问列表的长度。

And if you run this, you get three because there are three names in this list.  
如果您运行这个，您会得到三，因为这个列表中有三个名字。

Now we've created a list that sorts the names of all three friends simultaneously.  
现在我们已经创建了一个同时排序所有三个朋友名字的列表。

I can create a prompt like this: "Write a set of four-line birthday poems for our friends," and then `friends_list` in here, and let's print out this prompt.  
我可以创建一个这样的提示：“为我们的朋友写一组四行的生日诗”，然后在这里使用 `friends_list`，让我们打印出这个提示。

Write a set of four-line birthday poems for my friends: Tommy, Isabel, Daniel, and it is storing the list here in the prompt in square brackets, which maybe isn't the best-written prompt, but it's okay.  
为我的朋友们写一组四行的生日诗：Tommy、Isabel、Daniel，它在提示中用方括号存储列表，这可能不是写得最好的提示，但没关系。

The large language model is pretty smart, and I think you'll figure it out.  
大型语言模型非常聪明，我想您会弄明白的。

And if I then run `print(response)`, the model generates three poems.  
如果我然后运行 `print(response)`，模型会生成三首诗。

This works.  
这有效。

The last language model was smart enough to understand this prompt and write three poems.  
最后一个语言模型足够聪明，能够理解这个提示并写出三首诗。

## **Accessing List Items**

Let's take a look at how to access one specific item or one specific element of the `friends_list`.  
让我们看看如何访问 `friends_list` 中的一个特定项目或特定元素。

If my `friends_list` has Tommy, Isabel, and Daniel, how do I access one of the names?  
如果我的 `friends_list` 有 Tommy、Isabel 和 Daniel，我该如何访问其中一个名字？

Well, rather than me giving the answer, why don't we ask our AI chatbot?  
好吧，与其让我给出答案，不如我们问问我们的 AI 聊天机器人？

So now it's a chatbot. How do I access a specific element of this list?  
所以现在它是一个聊天机器人。我该如何访问此列表的特定元素？

And it tells me that you can access the first friend as `friends_list[0]`, and this outputs Tommy, or `friends_list[1]` gives us Isabel, and `friends_list[2]` gives me Daniel.  
它告诉我，您可以通过 `friends_list[0]` 访问第一个朋友，这会输出 Tommy，或者 `friends_list[1]` 给我们 Isabel，`friends_list[2]` 给我 Daniel。

So I'm going to copy this from the chatbot.  
所以我将从聊天机器人那里复制这个。

And remember, this hash sign or pound sign is just a comment.  
请记住，这个井号或井号只是一个注释。

So Python doesn't run anything to the right of this hash sign.  
因此，Python 不会运行此井号右侧的任何内容。

And if I run this code, it prints out Tommy.  
如果我运行这段代码，它会打印出 Tommy。

I just want to call out that here we're using square brackets, not parentheses.  
我只是想指出，这里我们使用的是方括号，而不是圆括号。

And if you were to run this with normal parentheses, they wouldn't work, and in fact, you would generate an error.  
如果您使用普通的圆括号运行此代码，它们将无法工作，实际上，您会生成一个错误。

Seeing errors is a normal part of coding.  
看到错误是编码的正常部分。

So feel free to pause this video and try this with parentheses rather than with square brackets, and you see that won't work.  
因此，请随时暂停此视频，并尝试使用圆括号而不是方括号，您会发现这行不通。

To print out the name of the next friend, we can also do this: `print(friends_list[1])`, and now let's run that, and this prints out Isabel.  
要打印出下一个朋友的名字，我们也可以这样做：`print(friends_list[1])`，现在让我们运行它，这会打印出 Isabel。

And lastly, let me try one more thing.  
最后，让我再试一件事。

If I tell it to print `friends_list[3]`, what do you think will happen?  
如果我告诉它打印 `friends_list[3]`，您认为会发生什么？

If I ask it to print `friends_list[3]`, it gives an error because in my list there is no friend number three; there are only friends number zero, one, and two.  
如果我让它打印 `friends_list[3]`，它会给出一个错误，因为在我的列表中没有朋友编号三；只有朋友编号零、一和二。

And this error message says "list index out of range" because this number, three in this example, we sometimes call that the list index, and three is too large, which is why it gives an error.  
这个错误消息说“列表索引超出范围”，因为这个数字，在这个例子中是三，我们有时称之为列表索引，而三太大了，这就是它给出错误的原因。

Don't worry too much about what the error message here is saying.  
不要太担心这里的错误消息在说什么。

I find Python error messages sometimes a little bit cryptic.  
我发现 Python 的错误消息有时有点难以理解。

If you want it explained in a more easy-to-understand way, feel free to copy-paste this error message into the chatbot and ask it to explain it to you.  
如果您想以更易于理解的方式解释，请随时将此错误消息复制粘贴到聊天机器人中，并请它为您解释。

And in contrast, if I want to print out Daniel's name, I should print it as `friends_list[2]`.  
相反，如果我想打印出 Daniel 的名字，我应该打印为 `friends_list[2]`。

Now, Python also gives you some nice tools to modify the elements in a list.  
现在，Python 还为您提供了一些很好的工具来修改列表中的元素。

You can add, remove, edit items, and so on.  
您可以添加、删除、编辑项目，等等。

So here's the `friends_list`, and if you want to add an element, you could do this: `friends_list.append('Harlow')`.  
所以这是 `friends_list`，如果您想添加一个元素，可以这样做：`friends_list.append('Harlow')`。

Let me shift + enter to run that, and if I now print `friends_list` again, we now have Tommy, Isabel, Daniel, and then we just appended Harlow to the end of the list.  
让我按 Shift + Enter 来运行这个，如果我现在再次打印 `friends_list`，我们现在有 Tommy、Isabel、Daniel，然后我们刚刚将 Harlow 添加到列表的末尾。

So I encourage you to pause the video and go take this list of four friends and append another name to it to add a fifth friend to this list.  
因此，我鼓励您暂停视频，获取这四个朋友的列表，并将另一个名字附加到其中，以便在此列表中添加第五个朋友。

Now, in addition to adding elements or adding items to the list, you can also delete elements.  
现在，除了向列表添加元素或项目外，您还可以删除元素。

So let's say you're using a list to track friends you need to send birthday cards to, and Tommy's had his birthday; you've sent a card, so you can now remove him from the list.  
假设您正在使用列表跟踪需要发送生日卡的朋友，而 Tommy 的生日已经到了；您已经发送了一张卡片，因此您现在可以将他从列表中删除。

Then you could do this: `friends_list.remove('Tommy')`, and to be clear, I still like Tommy; we're still friends, just removing him because we've already sent him his birthday card.  
然后您可以这样做：`friends_list.remove('Tommy')`，为了明确，我仍然喜欢 Tommy；我们仍然是朋友，只是因为我们已经给他发送了生日卡而将他移除。

And if you do this and print the new `friends_list`, you end up with just Isabel