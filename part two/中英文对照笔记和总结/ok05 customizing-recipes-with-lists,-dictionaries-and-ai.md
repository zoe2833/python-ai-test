## **Organizing Food Preferences with Dictionaries and Lists**

As you've seen, dictionaries and lists are both useful ways to organize data.  
正如你所看到的，字典和列表都是组织数据的有用方式。

In this lesson, I'd like to go through with you a fun example about storing your friend's food preferences in a list or a dictionary or a combination of both, and then using that as data to customize a prompt to get AI to suggest recipes for your friend.  
在本课中，我想和你一起探讨一个有趣的例子，关于如何将你朋友的饮食偏好存储在列表或字典中，或者两者的结合，然后使用这些数据来定制一个提示，以便让AI为你的朋友建议食谱。

This gives us a more sophisticated way to store data and use that data to customize a prompt that's fed to a large language model to then generate some pretty interesting and hopefully delicious outputs.  
这为我们提供了一种更复杂的方式来存储数据，并利用这些数据定制一个提示，输入到大型语言模型中，从而生成一些相当有趣且希望美味的输出。

Let's take a look. I'm going to define a dictionary to store the food preferences of Tommy.  
让我们来看看。我将定义一个字典来存储汤米的饮食偏好。

Remember, we're using curly braces here because this is a dictionary.  
请记住，我们在这里使用大括号，因为这是一个字典。

Then the key dietary restrictions maps to the string vegetarian.  
然后，键“dietary restrictions”映射到字符串“vegetarian”。

Favorite ingredients maps to a list of two favorite ingredients, tofu and olives.  
“Favorite ingredients”映射到两个最喜欢的成分的列表，豆腐和橄榄。

This is his experience level as a chef and maximum spice level, six on a scale of 10.  
这是他作为厨师的经验水平和最大辣度，满分10分中的6分。

So let me run this first cell and the second cell.  
所以让我运行第一个单元和第二个单元。

And you notice that this dictionary has four keys, as well as four values.  
你会注意到，这个字典有四个键，以及四个值。

And the first value is a string, the second value is a list of strings, the third value is a string, and the fourth value is just a number.  
第一个值是一个字符串，第二个值是一个字符串列表，第三个值是一个字符串，第四个值只是一个数字。

Just as we saw in the previous lesson, if you want, you can print out the keys of the dictionary, and you can also print out the values of the dictionary, like so.  
正如我们在上一课中看到的，如果你愿意，可以打印出字典的键，也可以打印出字典的值，如此。

Now, if I want to recommend a recipe for Tommy to try out, I could use a prompt like this.  
现在，如果我想推荐一个食谱给汤米尝试，我可以使用这样的提示。

So this says, please suggest a recipe that tries to simplify the ingredients, and then this is an F-string, so curly braces as usual for an F-string.  
所以这句话是，请建议一个尝试简化成分的食谱，然后这是一个F字符串，所以大括号和往常一样用于F字符串。

And then food preferences, Tommy, which is the dictionary we defined up on top.  
然后是“food preferences, Tommy”，这是我们在上面定义的字典。

Square brackets to look up the value associated with the key favorite ingredients.  
使用方括号查找与键“favorite ingredients”关联的值。

So this should plug in tofu and olives.  
所以这应该插入豆腐和橄榄。

Recipe should be here to find dietary restrictions, the lookup, Tommy's dietary restrictions.  
食谱应该在这里找到饮食限制，查找汤米的饮食限制。

Difficulty of recipe should be, this should pull up the value intermediate as its experience level, and then the maximum spice level on a scale of 10 is six and provide a two-sentence description.  
食谱的难度应该是，这应该提取出“中等”作为其经验水平，然后最大辣度在10分中为6，并提供两句描述。

So let me run that.  
所以让我运行一下。

If you want, you can actually take a look at what this prompt looks like.  
如果你愿意，你实际上可以看看这个提示是什么样子的。

And here's the prompt.  
这是提示。

And you see that all the values in the curly braces in my f-string have been filled in by pulling the right pieces of data from the food preferences Tommy dictionary.  
你会看到，我的F字符串中大括号里的所有值都通过从“food preferences Tommy”字典中提取正确的数据片段填充了。

And if we now print our response, we then end up with this.  
如果我们现在打印我们的响应，我们就得到了这个结果。

Try to make it Mediterranean tofu and olive stir-fry, sautéed cubed tofu with bell peppers.  
尝试制作地中海风味的豆腐和橄榄炒菜，炒制的豆腐块与甜椒。

You know, I don't know, sounds pretty good, and this is vegetarian.  
你知道，我不知道，听起来不错，而且这是素食的。

And you notice that this recipe included both tofu and olives, so we've gotten both of his favorite ingredients.  
你会注意到，这个食谱包含了豆腐和橄榄，所以我们得到了他两个最喜欢的成分。

Feel free to pause the video and plug in your own favorite ingredients and your own dietary restrictions and so on and see if this gives a result to your liking.  
随意暂停视频，插入你自己喜欢的成分和饮食限制等等，看看这是否给出了你喜欢的结果。

Now let me just run through one more example of customizing this a little bit further.  
现在让我再举一个例子，进一步定制这个。

You notice that all the data we have so far relate to Tommy's food preferences, so it makes sense to create a variable, in this case a dictionary, to store his preferences.  
你会注意到，到目前为止我们拥有的所有数据都与汤米的饮食偏好有关，因此创建一个变量，在这种情况下是一个字典，来存储他的偏好是有意义的。

But if he tells us that in his kitchen he's running low on spices except for these four, cumin, turmeric, oregano, paprika, then we can write this prompt and let's run this to set the available spices variable.  
但是如果他告诉我们，在他的厨房里除了这四种香料外，其他香料都不多了，孜然、姜黄、牛至、红椒粉，那么我们可以写这个提示，让我们运行这个来设置可用香料变量。

And let's now run this to generate the new prompt.  
现在让我们运行这个以生成新的提示。

And in my F-string here, available spices gets inserted over here, which is why the prompt now looks like this.  
在我的F字符串中，可用香料被插入到这里，这就是为什么提示现在看起来像这样。

Spices are cumin, turmeric, oregano, paprika.  
香料是孜然、姜黄、牛至、红椒粉。

And if I set recipe equals getL response and let's print a recipe ourselves, then this generates a Mediterranean tofu and olive stir-fry that uses, wow, cumin, oregano, and paprika and doesn't use any other spices than the ones that he says he has in his kitchen right now.  
如果我将食谱设置为getL响应并打印一个食谱，那么这会生成一个地中海风味的豆腐和橄榄炒菜，使用了，哇，孜然、牛至和红椒粉，并且没有使用他现在厨房里说的其他香料。

So that's pretty good.  
所以这相当不错。

In this example, I use mainly short recipes where we ask it to provide a two-sentence description so you don't have too much to read.  
在这个例子中，我主要使用简短的食谱，我们要求它提供两句描述，这样你就不需要阅读太多内容。

I encourage you to change the prompt to have it give you step-by-step cooking instructions.  
我鼓励你更改提示，让它给你逐步的烹饪说明。

And also maybe try adding a key-value pair to the dictionary that indicates your favorite cuisine to see if it can suggest a recipe in your favorite cuisine.  
也许尝试向字典中添加一个键值对，指示你最喜欢的菜系，看看它是否可以在你最喜欢的菜系中建议一个食谱。

And the nice thing about writing code like this is if, say, Tommy were to run out of another spice, say he used up all of his oregano, then you could delete oregano, rerun this, regenerate the prompt, and then with this code, have it generate a new recipe with a different set of available spices.  
编写这样的代码的好处是，如果汤米用完了另一种香料，比如他用完了所有的牛至，那么你可以删除牛至，重新运行这个，重新生成提示，然后用这段代码生成一个新的食谱，使用不同的可用香料。

So I encourage you to try out different variations with providing different types of data in the available spices or the food preferences Tommy, or you can change it to your name, food preferences your name, and see what interesting recipes you can get.  
所以我鼓励你尝试不同的变体，提供不同类型的数据在可用香料或汤米的饮食偏好中，或者你可以将其更改为你的名字，饮食偏好你的名字，看看你能得到什么有趣的食谱。

So you've learned a lot about lists and dictionaries and how you can use them to customize prompts.  
所以你已经学到了很多关于列表和字典的知识，以及如何使用它们来定制提示。

As a preview of what you see in the next lesson, you saw earlier that we had set food preferences Tommy dietary restrictions to be vegetarian.  
作为对下一课的预览，你之前看到我们将汤米的饮食偏好设置为素食者。

It turns out that there's another way to store this data, which is if we were to say food preferences Tommy, is Tommy vegetarian or not, true or false, and I can store a value with the is vegetarian key to be associated with the value true.  
事实证明，还有另一种存储这些数据的方法，即如果我们说汤米的饮食偏好，汤米是否是素食者，真或假，我可以将一个值与“is vegetarian”键关联为真。

And if I do this, then food preferences Tommy now becomes a dictionary with five keys, where there's a key is vegetarian that's associated with the value true.  
如果我这样做，那么汤米的饮食偏好现在变成一个有五个键的字典，其中有一个键“is vegetarian”与值“true”关联。

And for someone else that's not vegetarian, we could replace true with false, and the computer will know how to handle that as well.  
对于其他不是素食者的人，我们可以将“true”替换为“false”，计算机也会知道如何处理。

And it turns out that there are some advantages to storing some values explicitly as true-false, such as you want to make sure you really keep track of whether or not someone is vegetarian to make available the right food options available to them.  
事实证明，将某些值明确存储为真或假是有一些好处的，比如你想确保你真的跟踪某人是否是素食者，以便为他们提供合适的食物选择。

But to learn about all this and how to compare data, which will set us up to let AI help us make decisions, let's go on to the next video.  
但要了解所有这些以及如何比较数据，这将为我们提供让AI帮助我们做出决策的基础，让我们继续观看下一个视频。

---

## **Summary**

In this lesson, we explored how to use dictionaries and lists to store and customize data, specifically focusing on food preferences.  
在本课中，我们探讨了如何使用字典和列表来存储和定制数据，特别关注饮食偏好。

We defined a dictionary for a friend named Tommy, including his dietary restrictions, favorite ingredients, experience level, and spice tolerance.  
我们为一个名叫汤米的朋友定义了一个字典，包括他的饮食限制、最喜欢的成分、经验水平和辣度耐受性。

We learned how to create prompts to suggest recipes based on this data and how to modify the data dynamically.  
我们学习了如何根据这些数据创建提示以建议食谱，以及如何动态修改数据。

Additionally, we discussed the advantages of explicitly storing certain values as true or false, particularly for dietary preferences.  
此外，我们讨论了将某些值明确存储为真或假，特别是饮食偏好的好处。

Overall, this lesson provided insights into organizing data effectively and using it to generate customized outputs.  
总的来说，本课提供了有效组织数据和使用数据生成定制输出的见解。