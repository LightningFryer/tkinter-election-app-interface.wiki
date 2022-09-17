# Framing is important

**Framing your panels is important**, and don't let anyone tell you different. Imagine a panel in your window consisting of buttons and labels. Never try to hide the buttons and labels one by one, and I'm speaking from experience because there is a much simpler way. Using frames in tkinter to divide your panels is not only efficient but also helps you to plan a roadmap for your project in your mind easily. Imagine packing for a trip: Would you just take all your essentials in your hand? No way! You would instead organize everything in a _suitcase_! So imagine your frame to be your suitcase and your widgets to be the essentials to be organized in said suitcase. I hope you have an idea of how important framing is now.

# Know how it works

Yeah I know, it's a pretty obvious tip but always learn how things work before you try them out. For example if you were trying to make a scrollbar from scratch first **learn** how it can be made. Yes, copy-pasting code from a tutorial works, but you should always try to learn first and then try to attempt to do it yourself without help and if you get stuck somewhere you can pull up the tutorial again and redo it. This is the best way to learn coding in my opinion.

# Learn to use `ttk` widgets instead of `tk` widgets

`ttk` widgets are the modern, definitive version of widgets in tkinter. If you don't know what I mean check the image comparison below:

![image](https://user-images.githubusercontent.com/91123163/190858660-6df15b9c-d6cb-48d4-b9ef-39b15d755602.png)

The second button seems more modern right? That's because it _is_. So start using `ttk` instead of `tk`. You can do that by importing tkinter and `ttk` from tkinter like this:

`from tkinter import *`

`from tkinter import ttk`

After which you can use ttk widgets by writing `ttk.widget_name`. Do note that the Canvas widget does not have a ttk version.
   