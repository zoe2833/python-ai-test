## **Boolean Variables in Python**

At the end of the last lesson, you saw me allude to a true value variable, where we said "Tommy is vegetarian" is true. In this video, we'll take a look at these true/false value variables, which we call in computer science Boolean variables, and see how you can use these variables in Python to compare data with each other. Ask questions like, "Which number is bigger?" Then also use these comparisons to answer questions about data. Let's take a look.

在上节课结束时，你看到我提到一个真实值变量，我们说“汤米是素食者”是真的。在这个视频中，我们将看看这些真/假值变量，在计算机科学中我们称之为布尔变量，并看看你如何在Python中使用这些变量来比较数据。问一些问题，比如“哪个数字更大？”然后也使用这些比较来回答有关数据的问题。让我们来看看。

### **Using Boolean Variables**

In the last video, you saw me use a dictionary like this one to store Tommy's food preferences. I want to use a Boolean variable to store whether or not he is vegetarian, so I'm just going to comment out this line, and let's run these three cells like so. If I now print food preferences for Tommy, we end up with this showing that "is vegetarian" is true, and we don't need to store the vegetarianism of Tommy under this dietary restrictions key anymore.

在上一个视频中，你看到我使用像这样的字典来存储汤米的饮食偏好。我想使用一个布尔变量来存储他是否是素食者，所以我将注释掉这一行，让我们像这样运行这三个单元。如果我现在打印汤米的饮食偏好，我们最终会看到“是否素食者”为真，我们不再需要在这个饮食限制键下存储汤米的素食主义。

True as well as false are special values in Python. If I were to type print true and print false, you might think that these would generate an error because I didn't put true and false in quotation marks. But if you run this, it is actually valid. What's going on here? If you were to check the type of true, the type of true is bool, which stands for Boolean, and if we were to look at the type of false, that too is bool or Boolean.

真和假都是Python中的特殊值。如果我输入print true和print false，你可能会认为这些会产生错误，因为我没有把true和false放在引号中。但是如果你运行这个，它实际上是有效的。这里发生了什么？如果你检查true的类型，true的类型是bool，代表布尔类型，如果我们查看false的类型，那也是bool或布尔类型。

### **Understanding Boolean Data Type**

So you've seen integers, floats, strings, lists, and dictionaries. This here is a new data type called a Boolean variable, or Boo for short. Just as integers allow only certain values like -1, 0, 1, 2, 3, but not 1.5, Boolean allows only certain values and those values are either true or false. If you're curious why this is called a Boolean, let's ask our chatbot companion. Why is a true or false data type called a Boolean? 

所以你已经看到了整数、浮点数、字符串、列表和字典。这是一个新的数据类型，称为布尔变量，简称Boo。就像整数只允许某些值，比如-1、0、1、2、3，但不允许1.5，布尔值只允许某些值，这些值要么是true，要么是false。如果你想知道为什么这被称为布尔值，让我们问问我们的聊天机器人伙伴。为什么真或假数据类型被称为布尔值？

It turns out this is named after George Boole, a mathematician who developed Boolean algebra. And it turns out Boolean algebra is important for computer logic and designing digital circuits. We'll see later that Boolean values are often used in computer programming to help the computer decide, "Do we take this action or not? Yes or no?" You'll see more on the use of Boolean values in decision-making later in this course.

原来这是以乔治·布尔的名字命名的，他是一位发展了布尔代数的数学家。布尔代数对计算机逻辑和数字电路设计很重要。我们稍后会看到布尔值通常用于计算机编程，以帮助计算机决定“我们是否采取这个行动？是或不是？”在本课程的后面部分，你将看到更多关于布尔值在决策中的使用。

### **Recap of Boolean Values**

So to recap, Boolean is a data type that can take on only two values: true or false, like the outcome from a coin toss, which can be either heads or tails. You can think of Booleans as giving answers to yes or no, or true or false questions. For example, if you ask, "Is Tommy my friend?" you might set this to true if indeed he is, and you say, "Yes, he's a good friend of mine."

所以总结一下，布尔是一个数据类型，只能取两个值：真或假，就像抛硬币的结果，可以是正面或反面。你可以把布尔值看作是对“是”或“否”或“真”或“假”问题的回答。例如，如果你问“汤米是我的朋友吗？”如果他确实是，你可能会将其设置为true，并说“是的，他是我很好的朋友”。

### **Comparisons in Python**

In Python, we'll often make comparisons between different pieces of data. When you compare two values, the result from comparing two values is a Boolean. Here are some Python operators for making comparisons. 

在Python中，我们经常会比较不同的数据。当你比较两个值时，比较两个值的结果是一个布尔值。以下是一些用于比较的Python运算符。

- Is one thing greater than another thing?
- Is something less than another thing?

In code, this is how you write greater than or equal. You write the greater than sign followed by the equal sign. This is less than or equal. Something we'll see later as well is to use two equal signs to check if two values are equal.

- 一个东西是否大于另一个东西？
- 某物是否小于另一个东西？

在代码中，你可以这样写大于或等于。你写大于符号后跟等号。这是小于或等于。我们稍后还会看到使用两个等号来检查两个值是否相等。

For example, if you want to check if Isabel's age is greater than or equal to Tommy's age, you would write `ageIsabel >= ageTommy`. This expression will return a value that's either true or false, that is a Boolean value, depending on whether or not `ageIsabel` is greater than or equal to `ageTommy`.

例如，如果你想检查伊莎贝尔的年龄是否大于或等于汤米的年龄，你可以写`ageIsabel >= ageTommy`。这个表达式将返回一个值，是真或假，即一个布尔值，取决于`ageIsabel`是否大于或等于`ageTommy`。

### **Examples of Boolean Comparisons**

Let's take a look at some examples in code. I'm going to assign `isTommyMyFriend = true`, and notice that "is" has a capital "T". And `isIsabelOlderThanMe = false`. If I print `isTommyMyFriend`, I get true. And if I print `isIsabelOlderThanMe`, I get back the value I had stored in this Boolean variable.

让我们看看代码中的一些示例。我将赋值`isTommyMyFriend = true`，注意“is”的“T”是大写的。而`isIsabelOlderThanMe = false`。如果我打印`isTommyMyFriend`，我得到true。如果我打印`isIsabelOlderThanMe`，我得到我在这个布尔变量中存储的值。

Now, let's say Isabel, Daniel, and Tommy are playing a game and they decide that whoever is youngest gets to go first in the game. Here are some things you could do in Python to compare these different numbers. I can check if Isabel's age is greater than Daniel's age, and this expression returns a bool. 

现在，假设伊莎贝尔、丹尼尔和汤米正在玩一个游戏，他们决定谁是最年轻的就先开始游戏。以下是你可以在Python中做的一些事情来比较这些不同的数字。我可以检查伊莎贝尔的年龄是否大于丹尼尔的年龄，这个表达式返回一个布尔值。

So let me print `isabelAge > danielAge`, and because Isabel is 28 and Daniel is 30, this should print out false, and yes indeed, that is false. Or if I were to print `isabelAge < danielAge`, then it is indeed true that Isabel's age, which is 28, is less than Daniel's age, which is 30. So if I run this, hopefully it'll print out true.

所以让我打印`isabelAge > danielAge`，因为伊莎贝尔28岁，丹尼尔30岁，这应该打印出false，没错，这确实是false。或者如果我打印`isabelAge < danielAge`，那么伊莎贝尔的年龄28岁确实小于丹尼尔的年龄30岁。所以如果我运行这个，希望它会打印出true。

Here's another nifty thing you could do. You can set a new variable, `isIsabelOlderThanDaniel`, to be equal to the result of `isabelAge > danielAge`. So what this does is it will carry out this comparison, see if Isabel's age is greater than Daniel's age, which is not. 

这里还有一个不错的事情。你可以设置一个新变量`isIsabelOlderThanDaniel`，等于`isabelAge > danielAge`的结果。所以这将执行这个比较，看看伊莎贝尔的年龄是否大于丹尼尔的年龄，实际上并不是。

### **Logical Operators in Python**

Now let's say I'm hanging out with two people, Tommy and Isabelle, and I have saved two variables: `isTommyMyFriend = true`, `isIsabelleMyFriend = true`, and we want to compute if both Tommy and Isabelle are my friends. It turns out Python has a logical operator called the "and" operator. 

现在假设我和两个人汤米和伊莎贝尔在一起，我保存了两个变量：`isTommyMyFriend = true`，`isIsabelleMyFriend = true`，我们想计算汤米和伊莎贝尔是否都是我的朋友。原来Python有一个逻辑运算符叫做“and”运算符。

So you can ask, "Is Tommy my friend and is Isabel my friend?" and their answer will be true. If for some reason Isabel didn't want to be my friend anymore and that were false, then this would become false because it's no longer true that both Tommy and Isabel are my friends.

所以你可以问：“汤米是我的朋友，伊莎贝尔是我的朋友吗？”他们的回答将是真。如果出于某种原因，伊莎贝尔不再想做我的朋友，而那是假的，那么这将变成假，因为不再是真的汤米和伊莎贝尔都是我的朋友。

### **Summary of Logical Operators**

These are the most frequently used logical operators in Python. "And" is true if both of the inputs are true, and "or" is true if at least one is true. This is an example of the "and" statement that you saw in the code just now. Just to illustrate some other examples, "Is Tommy my friend or is Isabel my friend?" This is true. 

这些是Python中最常用的逻辑运算符。“And”在两个输入都为真时为真，而“or”在至少一个为真时为真。这是你刚才在代码中看到的“and”语句的一个示例。为了说明其他一些示例，“汤米是我的朋友还是伊莎贝尔是我的朋友？”这是真的。

Again, if Isabel doesn't like me anymore, then whether both are my friends is false, but whether at least one of them is still my friend, that still remains true. I know I just went through a lot of Boolean logic here. If any of this doesn't fully make sense, I encourage you to pause the video, try running the code yourself with different true/false values and see what you get.

再次，如果伊莎贝尔不再喜欢我，那么他们两个都是我的朋友就是假，但至少其中一个仍然是我的朋友，这仍然是真的。我知道我刚刚讲了很多布尔逻辑。如果这些内容中的任何部分没有完全理解，我鼓励你暂停视频，尝试用不同的真/假值自己运行代码，看看你得到什么。

### **Final Thoughts on Boolean Values**

Just to wrap up this example, if Isabel, Danny, and Tommy are playing a game and these are the ages we had defined previously, then we can set Boolean values to be: is Isabel younger than Tommy? Is Isabel younger than Daniel? To see if Isabel is the youngest, so she gets to go first, we can say, "Is Isabel younger than Tommy and is Isabel younger than Daniel?" Because if this is true, then she is the youngest of the three. Yes, indeed she is. She gets to go first in this game.

最后总结一下这个例子，如果伊莎贝尔、丹尼和汤米正在玩一个游戏，而这些是我们之前定义的年龄，那么我们可以设置布尔值：伊莎贝尔是否比汤米年轻？伊莎贝尔是否比丹尼年轻？要查看伊莎贝尔是否是最年轻的，以便她先开始，我们可以说：“伊莎贝尔是否比汤米年轻，伊莎贝尔是否比丹尼年轻？”因为如果这是真的，那么她就是三个人中最年轻的。是的，她确实是。她在这个游戏中先开始。

Now that you've learned about Boolean values, you'll be able to, in the next video, use Boolean values to help AI make decisions where it'll be able to compute whether something is true or false, and then depending on that value, decide what action to take. Let's take a look at how to do that in the next video.

现在你已经了解了布尔值，接下来你将能够在下一个视频中使用布尔值帮助AI做出决策，它将能够计算某事是否为真或假，然后根据该值决定采取什么行动。让我们看看在下一个视频中如何做到这一点。

---

## **Summary**

In this lesson, we explored Boolean variables in Python, which can only take on the values true or false. We learned how to use these variables for comparisons and logical operations, such as "and" and "or". Boolean values are essential for decision-making in programming, allowing us to determine outcomes based on conditions. 

在本课中，我们探讨了Python中的布尔变量，它只能取真或假的值。我们学习了如何使用这些变量进行比较和逻辑运算，例如“与”和“或”。布尔值在编程中的决策中至关重要，使我们能够根据条件确定结果。

As we move forward, we will apply these concepts to help AI make decisions based on Boolean logic, enabling it to evaluate conditions and determine actions accordingly.

随着我们的深入，我们将应用这些概念来帮助AI根据布尔逻辑做出决策，使其能够评估条件并相应地确定行动。