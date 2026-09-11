Welcome to the nicotine-plus wiki!
# Build Notes
At first, I was slightly taken aback by the source code for this project. I didn't think setup.py really seemed to be the way to compile it at first glance. I figured that I shouldn't worry about it yet, however, because I didn't even have git installed by this point.

I installed GitHub Desktop, a program I used before and quite liked. I can use git commands on my own but I never liked messing around with system PATH, and frankly I don't see why Windows makes me do that and not the program installers. I forked the project onto my own repository and marked it as upstream without any headaches.

Back to the confusing matter at hand. I am now thankful that AI is encouraged here, because I asked it for compilation help and it set me down some roads I hadn't considered before. First, it informed me that nicotine-plus was not intended to be compiled with cmd or with powershell, but rather a linux-esque shell for windows called MSYS2, which I installed promptly. Second, setup.py did indeed turn out to be the file I wanted to run, which required installing python. A quick trip to the Microsoft store sorted that one out as well.

