## **Working with Data in Python**

You now have a lot of tools for working with data, variables, lists, for loops, dictionaries, and conditional statements.  
您现在拥有许多处理数据、变量、列表、循环、字典和条件语句的工具。

I know I went through a lot of the materials quite quickly, and if you don't remember everything, that's okay.  
我知道我快速浏览了很多材料，如果您不记得所有内容，也没关系。

You can revisit materials, or even better, ask your AI chatbot companion to remind you of any concepts that you want to refresh on.  
您可以重新查看材料，或者更好的是，向您的AI聊天机器人伙伴询问您想要复习的任何概念。

Professional programmers don't remember everything either, and also often ask chatbots for help.  
专业程序员也不记得所有内容，他们也常常向聊天机器人寻求帮助。

### **Building on Your Knowledge**

In the next course, you build on everything you've already seen and learn how to get Python and AI to work on your own data.  
在下一个课程中，您将基于您已经看到的所有内容，学习如何让Python和AI在您自己的数据上工作。

I don't know if you think you have data, but let me say you definitely do.  
我不知道您是否认为自己有数据，但我可以肯定地说您确实有。

Let me show you an example.  
让我给您举个例子。

You probably own data stored in your own files, like your own documents or to-do lists or emails or spreadsheets and so on.  
您可能拥有存储在自己文件中的数据，比如自己的文档、待办事项列表、电子邮件或电子表格等等。

For the example we'll get to in a minute, let's say you're a food critic and keep a journal of travels to different cities, and your journal includes descriptions of restaurants and specialty dishes.  
在我们马上要讨论的例子中，假设您是一名美食评论家，记录了前往不同城市的旅行，并且您的日记中包括餐厅和特色菜的描述。

Say you want to analyze your journal entries and highlight the restaurants and the names of the dishes.  
假设您想分析您的日记条目，并突出显示餐厅和菜品的名称。

In this video, you see briefly how to load your own journal text into Python, and use AI to highlight these restaurants and dishes in your data.  
在这个视频中，您将简要看到如何将自己的日记文本加载到Python中，并使用AI在您的数据中突出显示这些餐厅和菜品。

For the purposes of this video, don't worry about the specifics of how the code you see in this video works.  
为了本视频的目的，请不要担心您在此视频中看到的代码的具体工作原理。

You'll learn about all the details in the next course.  
您将在下一个课程中学习所有细节。

### **Loading and Analyzing Your Journal**

Here I'm going to load some helper functions, and then here are some Python codes that read a text file stored on my hard disk that contains a text journal.  
在这里，我将加载一些辅助函数，然后这里有一些Python代码，用于读取存储在我硬盘上的文本文件，该文件包含文本日记。

So let me load it and print it out.  
所以让我加载它并打印出来。

And here's my journal.  
这是我的日记。

Embarking on Gastronomic Journal through Cape Town, review a city and so on.  
开始通过开普敦的美食日记，评论这座城市等等。

And then I'm gonna write a prompt that says, given the following journal entry from a food critic, identify the restaurants and the specialties.  
然后我将写一个提示，说明根据以下美食评论家的日记条目，识别餐厅和特色菜。

For each restaurant, highlight its name and specialties in both and use different comments for each, provide the output as HTML.  
对于每个餐厅，突出显示其名称和特色菜，并为每个使用不同的注释，将输出提供为HTML。

So here's the prompt, we're going to insert the journal using an F-string, get an AI response and we'll get an HTML formatted response.  
所以这是提示，我们将使用F字符串插入日记，获取AI的响应，并将获得HTML格式的响应。

Web pages are formatted with HTML and we're going to get the AI to return an HTML response.  
网页是用HTML格式化的，我们将让AI返回HTML响应。

And then lastly, we can display the HTML.  
最后，我们可以显示HTML。

And if I run this, which takes a few seconds to run, you end up with this result, where it has highlighted the names of restaurants, the test kitchen, La Colombe in bold, and the different dishes in corresponding colors.  
如果我运行这个，运行几秒钟后，您将得到这个结果，其中突出显示了餐厅的名称，测试厨房，La Colombe以粗体显示，以及不同菜品的对应颜色。

I don't know if you're a food critic or not, but I hope this gives you an illustration of how, if you have text files stored on your hard disk, you can, with a few lines of code, get AI to help you mark up your own text.  
我不知道您是否是一名美食评论家，但我希望这能给您一个示例，说明如果您在硬盘上存储文本文件，您可以通过几行代码让AI帮助您标记自己的文本。

And in the next course, we're actually going to use this to try to plan out a great vacation that involves visiting lots of restaurants and eating lots of delicious food.  
在下一个课程中，我们实际上将使用这个来尝试计划一次美好的假期，涉及访问许多餐厅并品尝许多美味的食物。

### **Conclusion**

Congratulations on making it through this course.  
恭喜您完成了本课程。

You've learned really important concepts and programming patterns that professional developers use every day in their work.  
您学习了专业开发人员在工作中每天使用的非常重要的概念和编程模式。

You've learned about lists and dictionaries that can be used to store collections of data items.  
您学习了可以用来存储数据项集合的列表和字典。

You've learned about the for loop, which lets you automate repetitive tasks by telling Python to do the same thing to all the items in the list.  
您学习了for循环，它可以让您通过告诉Python对列表中的所有项执行相同的操作来自动化重复任务。

You learned about Boolean variables, which should only be either true or false, and how they use them in if statements that help a computer program make a decision depending on the data it sees.  
您学习了布尔变量，它们只能是真或假，以及如何在if语句中使用它们，帮助计算机程序根据看到的数据做出决策。

You've covered a lot and I hope that you see that you now have the programming tools to maybe start building some things using AI.  
您已经学习了很多内容，我希望您能看到，您现在拥有编程工具，可以开始使用AI构建一些东西。

And there's still more to learn.  
而且还有更多要学习的内容。

I look forward to seeing you in the next course where you get Python and AI to work with your own data.  
我期待在下一个课程中见到您，在那里您将学习如何让Python和AI与您自己的数据一起工作。

## **Summary**

In this course, you learned various programming tools and concepts in Python, including data handling, lists, dictionaries, loops, and conditional statements.  
在本课程中，您学习了Python中的各种编程工具和概念，包括数据处理、列表、字典、循环和条件语句。

You also explored how to use AI to analyze your own journal entries and highlight important information.  
您还探索了如何使用AI分析自己的日记条目并突出重要信息。

This foundational knowledge will enable you to build more complex applications and utilize AI effectively in your projects.  
这些基础知识将使您能够构建更复杂的应用程序，并在项目中有效利用AI。

I look forward to your continued learning in the next course.  
我期待您在下一个课程中继续学习。