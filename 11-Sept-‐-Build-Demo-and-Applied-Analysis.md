Welcome to the nicotine-plus wiki!
# Build Demo and Applied Analysis
## 1. Build Notes
At first, I was slightly taken aback by the source code for this project. I didn't think setup.py really seemed to be the way to compile it at first glance. I figured that I shouldn't worry about it yet, however, because I didn't even have git installed by this point.

I installed GitHub Desktop, a program I used before and quite liked. I can use git commands on my own but I never liked messing around with system PATH, and frankly I don't see why Windows makes me do that and not the program installers. I forked the project onto my own repository and marked it as upstream without any headaches.

Back to the confusing matter at hand. I am now thankful that AI is encouraged here, because I asked it for compilation help and it set me down some roads I hadn't considered before. First, it informed me that nicotine-plus was not intended to be compiled with cmd or with powershell, but rather a bash shell for windows called MSYS2, which I installed from its [website](www.msys2.org)promptly. Second, setup.py did indeed turn out to be the file I wanted to run, which required installing python. A quick trip to the Microsoft store sorted that one out as well.

I was further told to complete the build from the MSYS2 CLANG64 environment. I ran `pacman -Syu` to update all of the software I would then require before restarting the application and running it again to ensure completeness. This process went on for a few minutes. The next instructions from GPT involved installing Git and forking the original project, which I had already done so I just had to move to the folder that came from that.

That was easier said than done. the CLANG64 environment treats its own program directory as the root file, and the rest of my C: drive was subordinate to it. Only a small hiccup though, it turns out, because running `cd /c` got me in the right direction and before I knew it I was where I needed to be to run the following commands:

export ARCH=x86_64
pacman --noconfirm -S --needed mingw-w64-clang-$ARCH-python
python3 build-aux/windows/dependencies.py

Now that all of the dependencies are installed I could finally install the real thing. And all it took was `python3 -m build`.

The time it took between my first blank stare at the github and me running `./nicotine` and seeing it successfully open was about 25 minutes and it was very stress free, but I got all of the help from GPT's link aggregation skills and almost none from the README on the github.

## 2. Analysis and Design

During analysis of Nicotine+, I could investigate the rules surrounding shared files. I would want to know what files a user is allowed to share, who should be able to view them, and whether different categories of users should have different levels of access. Those are domain questions because they describe what the system needs to represent and enforce from a user's perspective.

During design, I would decide how those rules should be represented in the software. For example, Nicotine+ distinguishes public, buddy, trusted, and banned permission levels in pynicotine/shares.py. A design decision would be whether those access levels should remain centralized in the sharing subsystem or be represented through separate objects or policies. The code also checks a user's permission level before returning shared-folder information.

## 3. Domain Model

```mermaid 
classDiagram
    class User {
        name
        joinDate
        likes
        dislikes
        upload slots
        IP address
    }
    class SharedFile {
        name
        size
        hash
        extension
        
    }
    class FileTransfer {
        sender
        recipient
        speed
        progress
    }
    class Search {
        query
    }
    class SearchResult {
        fileName
        size
        queuePosition
    }
    User "1" -- "0..*" SharedFolder : shares
    SharedFolder "1" -- "0..*" SharedFile : contains

    User "1" -- "0..*" Search : performs
    Search "1" -- "0..*" SearchResult : produces

    SearchResult "1" -- "1" SharedFile : identifies
    SearchResult "1" -- "1" User : offeredBy

    FileTransfer "1" -- "1" SharedFile : transfers
    FileTransfer "1" -- "1" User : source
    FileTransfer "1" -- "1" User : destination
```

## 4. Representational Gap


Domain concept | Where it lives in the code | How close is the match?
-- | -- | --
Search | pynicotine/search.py — SearchRequest, Search | Close match. SearchRequest represents an individual search, while Search manages active searches.
FileTransfer | pynicotine/transfers.py — Transfer; also downloads.py and uploads.py | Partial match. Transfer stores file, peer, status, speed, progress, and queue information. Sender/recipient roles depend on whether it is an upload or download.
User | pynicotine/users.py — WatchedUser, Users; some related data in config.py | Poor match. User data is spread across several objects and dictionaries instead of one User object. IP, status, interests, and other information are stored separately.

While I figure this poor match could be intentional for privacy, it costs the project some degree of legibility for those unfamiliar.

## 5. Iteration in a Live Project

Nicotine Plus is a mature project that largely accomplishes all the tasks it needs to. As such, its recent updates have become smaller than in the past. I will now read out the changelog from the most recent release, 3.3.10: " 1. Fixed file transfers not working ". This is not totally fair out of context, though, as that seems to have been a hotfix from 3.3.9 which, in addition to causing that bug, also fixed an edge case crash, marginally improved some UI tweaks, and fixed "minor inconsistencies". The point is that Nicotine Plus squarely fits into the Transition phase of development because it is not receiving brand new features and is rather fixing the odd bug that users report.

