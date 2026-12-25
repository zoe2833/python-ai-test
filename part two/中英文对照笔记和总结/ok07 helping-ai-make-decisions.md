## **Lesson Overview**

In this lesson, you take the Boolean variables that you learned about in the last video and combine that with a new type of programming pattern called a conditional to help a computer make decisions. 

在本课中，您将学习在上一个视频中了解到的布尔变量，并将其与一种新的编程模式——条件语句结合起来，以帮助计算机做出决策。

This will let us write some really cool programs where the outcome depends on the data. So depending on the data, it might do A or it might do B. 

这将使我们能够编写一些非常酷的程序，其中结果取决于数据。因此，根据数据，它可能执行A，也可能执行B。

One of the examples we'll see in this video will be using this to help prioritize what things to do first on your to-do list. 

在本视频中，我们将看到的一个例子是使用此方法来帮助优先安排待办事项列表中首先要做的事情。

Let's take a look. 

让我们来看看。

## **Task List Example**

Let's go through an example with a more sophisticated to-do list or task list. 

让我们通过一个更复杂的待办事项列表或任务列表的示例来进行说明。

I'm going to define a task list with four tasks here. 

我将在这里定义一个包含四个任务的任务列表。

First task is to compose a brief email to my boss, and so on. 

第一个任务是给我的老板写一封简短的电子邮件，等等。

And that will take me about three minutes to compose it using an AI large language model, and then it takes a few minutes to send it off. 

使用AI大型语言模型撰写这封邮件大约需要三分钟，然后发送它需要几分钟。

Then screen an outline for a presentation on remote work. 

接下来，准备一份关于远程工作的演示文稿大纲。

And beyond the outlines, I've cleaned it up, edited, and sent it to some people. 

在大纲之外，我已经整理、编辑并发送给了一些人。

So let's say that takes me 60 minutes. 

所以我们假设这需要我60分钟。

Write the 300 words, review the movie "The Arrival," which takes 30 minutes. 

写300字，审阅电影《降临》，这需要30分钟。

And lastly, create a shopping list for a meal with tofu and olive stir fry with my friends Tommy, Isabel, and Daniel. 

最后，为与我的朋友Tommy、Isabel和Daniel一起享用的豆腐橄榄炒菜准备购物清单。

And that shopping list would take me five minutes to put together. 

而这个购物清单大约需要我五分钟来整理。

So structuring the tasks will let us do more sophisticated things with it. 

因此，结构化任务将使我们能够更复杂地处理它。

## **Using Conditionals**

Let's say it is nearly lunchtime and you're about to head out the door to lunch, but you have just a little bit of time to do any quick task. 

假设快到午餐时间了，你正准备出门吃午餐，但你还有一点时间来做任何快速的任务。

Here's how you can use a new type of programming pattern called a conditional to go through your task and decide whether or not to do each one. 

以下是如何使用一种新的编程模式——条件语句，来遍历您的任务并决定是否执行每个任务。

So first, let me set task equal to taskList[0], and let's print what that is. 

所以首先，让我将任务设置为taskList[0]，然后打印出它是什么。

So maybe not surprisingly, that is the first task up here in your task list. 

所以也许不出所料，这就是您任务列表中的第一个任务。

And if you're on your way out the door to lunch, one thing you might want to do is check if a task can be done in less than five minutes. 

如果您正准备出门吃午餐，您可能想做的一件事是检查某个任务是否可以在五分钟内完成。

Let's see if this task has a time to complete that is less than or equal to five minutes. 

让我们看看这个任务的完成时间是否少于或等于五分钟。

Because if it's a quick task, maybe we just get it done quickly before we head out to lunch, and this turns out to be true. 

因为如果这是一个快速任务，也许我们可以在出门吃午餐之前快速完成它，而这恰好是正确的。

Let me just go ahead and show you the code to make a program do a task only if it takes five minutes or less. 

让我直接给您展示代码，以使程序仅在任务需要五分钟或更少的时间时执行该任务。

It's going to look like this. 

它将如下所示。

I'm going to say if the task at the time to complete is less than or equal to five, so what I've highlighted here will be a Boolean value that'll be either true or false, and then a colon. 

我将说，如果任务的完成时间小于或等于五，那么我在这里突出显示的内容将是一个布尔值，它将是true或false，然后是一个冒号。

One thing you see in Python is whenever there's a colon, almost always the next line is indented. 

在Python中，您会看到的一件事是，每当有一个冒号时，几乎总是下一行是缩进的。

So indented four spaces here. 

所以这里缩进了四个空格。

But this says if the task takes less than or equal to five minutes to complete, then let's set the task to do to be a description of the task, and then let's get the LM to process that task to do to be equal to the description of the task, and then let's get the LM to process that task to do as a prompt and print the response. 

但这表示，如果该任务的完成时间少于或等于五分钟，则让我们将要执行的任务设置为该任务的描述，然后让LM处理该任务，使其等于该任务的描述，然后让LM将该任务作为提示进行处理并打印响应。

In this case, when the task is taskList[0], because the time to complete is less than or equal to five, that's true. 

在这种情况下，当任务是taskList[0]时，因为完成时间少于或等于五，所以这是正确的。

If I run this, it will take the task to do and then print the response like so. 

如果我运行此代码，它将执行该任务并打印响应，如此。

Let's go on and repeat this with the next item. 

让我们继续并对下一个项目重复此操作。

Since I have item 0, let's look at item 1 on the list. 

由于我有项目0，让我们查看列表中的项目1。

Item 1 takes 60 minutes, it's written in outline representation. 

项目1需要60分钟，它以大纲形式写成。

If I were to run this, what do you think will happen? 

如果我运行这个，你认为会发生什么？

I'm going to run it, nothing happens, which is exactly what we wanted because task time to complete less than or equal to five is equal to false. 

我将运行它，什么也不会发生，这正是我们想要的，因为任务完成时间小于或等于五的条件为false。

So it decided not to run this code. 

所以它决定不运行这段代码。

It did not print LM response because this says, if it takes less than five minutes, then do this. 

它没有打印LM响应，因为这表示，如果它需要少于五分钟，则执行此操作。

But because it's not true that it takes less than five minutes, it did not do the task. 

但因为它并不是真的需要少于五分钟，所以它没有执行该任务。

And if you want to go through your entire task list, then the next item was to write a review of the movie, which takes 30 minutes. 

如果您想遍历整个任务列表，那么下一个项目是写一篇电影评论，这需要30分钟。

And you run this, it does nothing again, which is exactly what we wanted. 

如果您运行此代码，它再次什么也不做，这正是我们想要的。

And finally, let me do this one last time. 

最后，让我再做一次。

The final task was to create that tofu and olive stir fry shopping list, which takes exactly five minutes. 

最后一个任务是创建豆腐和橄榄炒菜的购物清单，这正好需要五分钟。

So if I run this, it calls the large language model, and it does do this final task. 

所以如果我运行这个，它将调用大型语言模型，并确实执行了这个最后的任务。

## **Understanding the If Statement**

Let's take a look at what just happened. 

让我们看看刚刚发生了什么。

The if statement in Python is a control statement that lets you define different ways for the program to behave depending on the Boolean condition that it sees. 

Python中的if语句是一种控制语句，它允许您根据看到的布尔条件定义程序的不同行为方式。

For the if statement that we used, what we said was check if the task will be completed in less than or equal to five minutes. 

对于我们使用的if语句，我们所说的是检查任务是否将在少于或等于五分钟内完成。

If true, then do the task, print the response to that task. 

如果为真，则执行该任务，打印该任务的响应。

Otherwise, in this example, we don't do anything. 

否则，在这个例子中，我们不做任何事情。

We'll see later how to write code to tell it to take some other action if this Boolean value turns out to be false. 

稍后我们将看到如何编写代码以告诉它在这个布尔值为false时采取其他操作。

We'll come back to that in a little bit. 

我们稍后会回到这个问题。

Let's walk through the key components of this piece of code. 

让我们逐步了解这段代码的关键组成部分。

There's the if statement, and then there is a Boolean condition, which has got to take on either a true or a false value, and then a colon and indent. 

有if语句，然后是一个布尔条件，它必须取true或false的值，然后是一个冒号和缩进。

After that is the code to execute if the Boolean condition is true, and this code is indented. 

之后是如果布尔条件为真时要执行的代码，并且这段代码是缩进的。

So what you just saw me do was walk through the four tasks one at a time and write a little snippet of code like this, where for each of the tasks, task 0, then task 1, then task 2, then task 3, it will check if the time to complete is less than or equal to five minutes, and then if so, it will set the task to do to be a description and print the own response to that task to do. 

所以您刚刚看到我做的就是逐个遍历四个任务，并像这样编写一个小代码片段，对于每个任务，任务0，然后任务1，然后任务2，然后任务3，它将检查完成时间是否少于或等于五分钟，然后如果是这样，它将设置要执行的任务为描述并打印该任务的响应。

This is a pattern that we saw when we went through for loops. 

这是我们在遍历for循环时看到的模式。

And we saw that instead of having to manually write this code four times in this case, there's a more efficient way to do this using a single for loop to tell the computer to just do this step to every one of the four items on the task list. 

我们看到，在这种情况下，不必手动写这段代码四次，有一种更有效的方法可以使用单个for循环来告诉计算机对任务列表中的每个项目执行此步骤。

Let me just show you what the code to just do this step to every one of the four items on the task list looks like. 

让我给您展示一下对任务列表中的每个项目执行此步骤的代码是什么样的。

I'm going to say for task in taskList, and now notice this is indented, and we're going to repeat the same code that we had before. 

我将说对于任务在taskList中，现在请注意这是缩进的，我们将重复之前的相同代码。

If the task time to complete is less than five, and if I hit enter again, notice something funny has happened. 

如果任务完成时间少于五分钟，如果我再次按回车键，请注意发生了一些有趣的事情。

Instead of being indented four characters, my cursor is indented eight characters now, and then I'm going to have the rest of this code over here. 

我的光标现在缩进了八个字符，而不是四个字符，然后我将在这里添加其余的代码。

So notice that what we did was take this code that we wanted to run four times and we indented all of this code another four spaces to the right, resulting in this block of code that's inside the for loop. 

所以请注意，我们所做的是将我们想要运行四次的代码缩进了另外四个空格，从而形成了这个位于for循环内的代码块。

What this for loop will do is for task 0, task 1, task 2, task 3, remember we start counting from zero, it will run this set of codes, will repeatedly check if the task can be done in less than five minutes, and if so, then it will print out a response of that task to do, which is a description of the task. 

这个for循环将对任务0、任务1、任务2、任务3执行操作，记住我们从零开始计数，它将运行这组代码，反复检查任务是否可以在五分钟内完成，如果可以，它将打印出该任务的响应，即任务的描述。

Let's go ahead and run this and see what result we get. 

让我们运行这个，看看我们得到什么结果。

So it decides to do the first task and the final task, and it ignores task two and three, which is exactly what we wanted. 

所以它决定执行第一个任务和最后一个任务，而忽略任务二和三，这正是我们想要的。

## **Using Else Condition**

If you want to tell your code to do one thing if the Boolean condition is true, and do a different thing if the Boolean condition is false, here's how you can modify the code. 

如果您想告诉您的代码在布尔条件为真时执行一项操作，而在布尔条件为假时执行另一项操作，您可以这样修改代码。

You could say if task time to complete is less than five minutes, then do the task, and then else and colon again. 

您可以说，如果任务完成时间少于五分钟，则执行该任务，然后再写else和冒号。

You see this a lot in Python. 

在Python中，您会经常看到这个。

Whenever there's a colon, usually the next line is indented. 

每当有一个冒号时，通常下一行是缩进的。

If this is true, do it. Otherwise, or else, if it's anything but true or if it's false, print "we will do this task later." 

如果这是真的，就执行它。否则，如果它不是true或false，则打印“我们稍后会做这个任务。”

Let me modify this code to demonstrate the else condition. 

让我修改这段代码以演示else条件。

So here's what we had just now, and I'm going to write else and remember the colon, to complete later, time to complete some of the tasks. 

所以这是我们刚才的代码，我将写else并记住冒号，稍后完成，完成某些任务的时间。

So if I run this now, it does the first task, lets me know there's a task I'll do later that takes 60 minutes, another task that takes 30 minutes, and then it does the fourth task. 

所以如果我现在运行这个，它会执行第一个任务，让我知道还有一个我稍后会做的任务需要60分钟，另一个任务需要30分钟，然后它会执行第四个任务。

I know that this doesn't print out the task to complete later in the clearest way, but if you want, feel free to pause this video and modify this if you want. 

我知道这并没有以最清晰的方式打印出稍后要完成的任务，但如果您愿意，可以随时暂停此视频并进行修改。

Maybe over here, you could tell it task to do equals the description, and have it print out the description of the task that you are saving to complete later. 

也许在这里，您可以告诉它要执行的任务等于描述，并让它打印出您保存以稍后完成的任务的描述。

So feel free to pause the video and try to modify the code to make this printout a more detailed guide for what exactly we're saving to do later. 

因此，请随意暂停视频并尝试修改代码，使其打印出更详细的指南，以说明我们究竟保存了什么以便稍后完成。

## **Organizing Future Tasks**

Now, what we've done so far is for the tasks we're prioritizing for some other day, we're just printing out a message saying, well, we'll do this later. 

现在，到目前为止，我们所做的是对于我们优先安排的某些任务，我们只是在打印一条消息，表示我们稍后会做这个。

There's a nifty way to use something that you had learned about earlier in this course to save those future tasks in a better organized way. 

有一种巧妙的方法可以使用您在本课程早些时候学到的东西，以更好地组织保存这些未来的任务。

Here's what we can do. 

我们可以这样做。

You might remember the coding pattern of where we start off with an empty list. 

您可能还记得我们从一个空列表开始的编码模式。

So I'm going to start off with no tasks on my to-do list for later. 

所以我将从待办事项列表中没有任务开始。

And now here's a piece of code that will go through my task list and if it takes less than five minutes we'll just do it now otherwise if we're not doing it before lunch then we append it to tasks for later. 

现在，这里有一段代码将遍历我的任务列表，如果它需要少于五分钟，我们就立即完成它，否则如果我们在午餐前不做它，则将其附加到稍后的任务中。

So let's run this and see what we get. 

所以让我们运行这个，看看我们得到什么结果。

So we will do the first task, we will do that final task, and now if we print tasks for later, we end up with that task to create an outline that's going to take us 60 minutes, and it's that review of the movie "The Arrival" that takes 30 minutes that we'll save for some other