## **Understanding Lists and Dictionaries in Python**

### **Introduction to Data Storage**
A long list can be a good way to store a lot of data. If you have a long list and you want to use a for loop to do something with every single element of that list, then that's fine. But if there's one specific element or one specific item in that list that you want to find, but you don't know the number or the index of that item, then it can be hard to access or to pull out that one item.

一个长列表可以很好地存储大量数据。如果你有一个长列表，并且你想用一个for循环对列表中的每个元素做一些事情，那是可以的。但如果列表中有一个特定的元素或项目你想找到，但你不知道这个项目的编号或索引，那么访问或提取这个项目就会很困难。

### **Using Dictionaries for Better Organization**
There's another way to organize collections of data in Python called a dictionary that makes it much easier to pull out one specific item from your collection of data. We'll learn about that in this lesson, and we'll also see a fun example of using a dictionary to prioritize things on your to-do list, such as high versus medium versus low priority. Let's dive in and see how dictionaries work.

还有另一种在Python中组织数据集合的方法，称为字典，它使从数据集合中提取特定项目变得更加容易。在本课中，我们将学习这个内容，同时还会看到一个有趣的例子，使用字典来优先处理待办事项，例如高、中、低优先级。让我们深入了解字典是如何工作的。

### **Example: Ice Cream Flavors**
Let's start off by loading some helper functions as usual, and then I'm going to use the example of ice cream flavors and their descriptions. So here's a longer list of ice cream flavors together with descriptions. Vanilla is classically creamy with a rich smooth flavor, and so on. The problem with using a list like this is if you want to look up the description of a specific ice cream flavor, say mango ice cream, and you don't remember the number or index associated with this, it's pretty hard to pull up this description of mango ice cream.

让我们像往常一样加载一些辅助函数，然后我将使用冰淇淋口味及其描述的例子。所以这里有一个更长的冰淇淋口味列表以及描述。香草冰淇淋经典地奶油味浓郁，口感顺滑，等等。使用这样的列表的问题是，如果你想查找特定冰淇淋口味的描述，比如芒果冰淇淋，而你不记得与之相关的编号或索引，那么提取芒果冰淇淋的描述就会非常困难。

### **Dictionaries vs. Lists**
Dictionaries in Python are inspired by real-world dictionaries that people use to look up the meanings of words. In a paper dictionary, you might have a word and then the definition of that word, and then another word, like say apple, and then a description or definition of that word. In Python, there is a similar mapping from words to definitions, except that we call them keys and values.

Python中的字典受到人们用来查找单词含义的现实世界字典的启发。在纸质字典中，你可能会有一个单词及其定义，然后是另一个单词，比如苹果，然后是该单词的描述或定义。在Python中，有一个类似的单词到定义的映射，只不过我们称之为键和值。

### **Defining a Dictionary**
For example, you might have a key that captures the concept of mint chocolate chip ice cream, and that maps to a description of that flavor, while a different key, cookie dough, may then map to the description of cookie dough. Here's the Python snippet of code you would use to define a dictionary, where we set ice cream flavors to be a dictionary, mapping mint chocolate chip to its description and cookie dough to its description.

例如，你可能有一个键来表示薄荷巧克力片冰淇淋的概念，它映射到该口味的描述，而另一个键，曲奇面团，可能映射到曲奇面团的描述。以下是你用来定义字典的Python代码片段，我们将冰淇淋口味设置为字典，将薄荷巧克力片映射到其描述，将曲奇面团映射到其描述。

### **Components of a Dictionary**
Let's walk through all the components of this code in detail. What I've highlighted in blue here are the keys of the dictionary, and highlighted in orange are the values. In a dictionary, different keys (the ice cream flavors) map to different values (in this case, the descriptions). Notice that keys and values are separated by colons. Here, ice cream flavors is the name of this dictionary that we're defining. The equal sign is the usual assignment operator. To define the dictionary, you use curly braces to open and close or to start and end the definition of the content of the dictionary. We also have commas separating the different key-value pairs in this dictionary.

让我们详细了解一下这段代码的所有组成部分。我在这里用蓝色突出显示的是字典的键，用橙色突出显示的是值。在字典中，不同的键（冰淇淋口味）映射到不同的值（在这种情况下是描述）。请注意，键和值之间用冒号分隔。这里，冰淇淋口味是我们定义的字典的名称。等号是通常的赋值运算符。要定义字典，你使用大括号来打开和关闭，或开始和结束字典内容的定义。我们还有逗号分隔字典中的不同键值对。

### **Accessing Dictionary Items**
If you want to look at the keys, I can print `ice_cream_flavors.keys()` like so, and this prints out the three names as expected. If you want to print out the values, you can run this, and it prints out the dictionary's values. Now, dictionaries might look a bit like lists, but they behave differently. If you want to try to access the first item in this dictionary via `print(ice_cream_flavors[0])`, this will not work because there is no such thing as the zero element.

如果你想查看键，我可以像这样打印`ice_cream_flavors.keys()`，这将按预期打印出三个名称。如果你想打印出值，你可以运行这个，它会打印出字典的值。现在，字典可能看起来有点像列表，但它们的行为不同。如果你想通过`print(ice_cream_flavors[0])`尝试访问字典中的第一个项目，这将不起作用，因为没有零元素的概念。

### **Accessing Specific Items**
So how do I access a single item in this dictionary? Let's try asking a chatbot. I'm going to ask how to access a single item in the dictionary, and let's see what it says. Here it says `cookie_dough_description = ice_cream_flavors['cookie dough']`, and then `print(cookie_dough_description)`. Let's give that a try. I'm going to copy this code and go back to my Jupyter notebook and paste that in. And let's run that. And there you go. It printed out the description: vanilla ice cream with chocolate chip cookie dough.

那么我如何访问字典中的单个项目呢？让我们尝试问一个聊天机器人。我将询问如何访问字典中的单个项目，让我们看看它怎么说。这里它说`cookie_dough_description = ice_cream_flavors['cookie dough']`，然后`print(cookie_dough_description)`。让我们试试这个。我将复制这段代码，回到我的Jupyter笔记本并粘贴进去。让我们运行它。结果，它打印出了描述：香草冰淇淋与巧克力曲奇面团。

### **Adding and Updating Dictionary Items**
Now, let's look at how we can add an item to the dictionary. Let's add to this dictionary a description of Rocky Road flavored chocolate. If I want to add the description of Rocky Road, I would say `ice_cream_flavors['rocky road'] = 'chocolate ice cream mixed with other ingredients'`. If I now print out again, `ice_cream_flavors`, it has now expanded my dictionary to also have Rocky Road as a new key that maps to this description. 

现在，让我们看看如何向字典中添加一个项目。让我们向这个字典添加一个关于洛基路口味巧克力的描述。如果我想添加洛基路的描述，我会说`ice_cream_flavors['rocky road'] = 'chocolate ice cream mixed with other ingredients'`。如果我现在再次打印`ice_cream_flavors`，它现在已经扩展了我的字典，还包含洛基路作为一个新键，映射到这个描述。

### **Dictionaries Can Hold Various Data Types**
Now, it turns out dictionaries can hold all sorts of data. In the example we used, we had ice cream flavors mapped to descriptions of the ice cream flavor, but dictionaries can also map to numbers instead of strings. For example, if I want to create a dictionary of facts about Isabel, that her age is 28 and her favorite color is red, then I can construct a dictionary like this.

现在，事实证明字典可以保存各种数据。在我们使用的例子中，我们有冰淇淋口味映射到冰淇淋口味的描述，但字典也可以映射到数字而不是字符串。例如，如果我想创建一个关于伊莎贝尔的事实字典，她的年龄是28岁，最喜欢的颜色是红色，那么我可以像这样构建一个字典。

### **Storing Lists in Dictionaries**
If Isabel has three cats and I want to store the names of all of her cats, one thing I might do is create a list. So here's a list. I've created a list with square brackets, and then Charlie, Smokey, Tabitha is the name of her three cats. But how do I store the names of these cats? One thing I could do is create an extra key, `isabel_facts['cat_names'] = ['Charlie', 'Smokey', 'Tabitha']`. 

如果伊莎贝尔有三只猫，我想存储她所有猫的名字，我可以做的一件事是创建一个列表。所以这是一个列表。我用方括号创建了一个列表，然后查理、斯莫基、塔比莎是她三只猫的名字。但我如何存储这些猫的名字呢？我可以做的一件事是创建一个额外的键，`isabel_facts['cat_names'] = ['Charlie', 'Smokey', 'Tabitha']`。

### **Prioritizing Tasks with Dictionaries**
Before we wrap up this video, I'd like to go through one fun example of using a dictionary to help you keep track of and complete high-priority tasks. You previously saw an example of using a list to keep track of a set of tasks, which was one way to do this. But let's level up our personal organization game by storing these tasks in three lists organized by priority.

在我们结束这个视频之前，我想通过一个有趣的例子来展示如何使用字典帮助你跟踪和完成高优先级任务。你之前看到过使用列表来跟踪一组任务的例子，这是这样做的一种方式。但让我们通过将这些任务存储在三个按优先级组织的列表中来提升我们的个人组织水平。

### **Creating a Task Dictionary**
So I'm going to say `prioritize_tasks = {}`, and then I'm going to create a key `high_priority` that maps to `high_priority_tasks`, and similarly for `medium_priority` and `low_priority`. Now, let's say you want to use a large language model to do the high-priority task. I can look up the high-priority task by looking up `prioritize_tasks['high_priority']`.

所以我将说`prioritize_tasks = {}`，然后我将创建一个键`high_priority`，它映射到`high_priority_tasks`，同样适用于`medium_priority`和`low_priority`。现在，假设你想使用大型语言模型来完成高优先级任务。我可以通过查找`prioritize_tasks['high_priority']`来查找高优先级任务。

### **Conclusion**
You've learned a lot about dictionaries and lists. In the next lesson, we'll go further with dictionaries and use the key-value pairs, specifically the values of the dictionaries, to create customized prompts for a large language model. We'll go through a fun example where we'll use a large language model to write custom food recipes for us. Let's go take a look at that in the next video.

你已经学到了很多关于字典和列表的知识。在下一课中，我们将进一步探讨字典，并使用键值对，特别是字典的值，来为大型语言模型创建定制的提示。我们将通过一个有趣的例子，使用大型语言模型为我们编写定制的食谱。让我们在下一个视频中看看这个内容。

## **Summary**
In this lesson, we explored the differences between lists and dictionaries in Python. Lists are useful for storing ordered collections of items, but dictionaries provide a more efficient way to access specific items using keys. We learned how to define dictionaries, access their items, and even store various data types, including lists. Finally, we discussed how to prioritize tasks using dictionaries, setting the stage for more advanced applications in future lessons.

在本课中，我们探讨了Python中列表和字典之间的区别。列表适用于存储有序的项目集合，但字典提供了一种更有效的方式来使用键访问特定项目。我们学习了如何定义字典、访问其项目，甚至存储各种数据类型，包括列表。最后，我们讨论了如何使用字典优先处理任务，为未来课程中的更高级应用奠定了基础。