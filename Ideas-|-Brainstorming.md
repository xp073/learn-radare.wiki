I don't yet have a structure for this document, let's see how things play out.

---

### codingame.org idea

Create bunch of reverseme/patchme/**radareme** challenges to be deployed on a server and interacted through the tutorial kinda like codingame.org

_**Pros**_:
* It gives the real radare experience. lol sounds like a hotel or smt.
* ..

_**Cons**_:
*  I don't know how I'd go about implementing that.
* Sounds resource intensive and definitely not something I can do in a website without a backend.
* ..
---

### static validation idea
Explain the user how to do something, then ask user to do stuff (like seek to address 0x745ff) and expect an answer in return (s 0x745ff). I think this is how codeacademy does it, although not sure.

_**Pros**_:
* This is not meant to be a tutorial on reverse engineering or exploit dev, so I'm good with not giving them the "full radare experience."
* ..

_**Cons**_:
* How will it stay current?
1. Call the help functions from radare on build and replace the help accordingly.
2. It doesn't need to necessarily stay current for the basics and fully implemented features.
* Will it be as interactive?

* It'll only support limited ways of doing things, like you can't use a different command that does the same thing.
* ..

---

### frontend validation with backend

So, I just looked at their (codeacademy's) python tutorial. It seems to run the code in the backend and have a console next to the coding area.

Codeacademy's UI is divided into 3 columns. Left is the written part of the tutorial and the task (kinda like instructions). Middle is the scripting area and the right is the console.
I'm thinking we could have a similiar UI with scripting area and console put into one 2-col wide console displaying radare. The textual part will still be to the left.

When the user types a command the app will first validate if it's the right command with frontend logic, if it's the right command it'll send it to the backend and the console will update.
**When the undoing logic get built in radare, users can be allowed to execute wrong commands and undo.**

_**Pros**_:
* It gives users the full radare experience while keeping resources in control (no restarting the console as often).
* A markdown extension could be made for expecting specific key sequences, so tutorials won't need to be coded.
* I've found a working, beautiful console emulator @ https://github.com/webscopeio/react-console
* ..

_**Cons**_:
* It'll only support limited ways of doing things (but the author of the tutorial will be to blame, hahaha <evil laugh>), like you can't use a different command that does the same thing.
* It still uses a backend. -> I know a free backend provider called heliohost. They have flask support, but I don't know if I can install radare on it.
* There'll need to be many environments as people will patch files. -> maybe specify many versions of a file with the markdown extension I've mentioned earlier.
* ..

---
### frontend running with tutorial database backend

Frontend will tap into the user's radare install dir and use r2pipe for javascript rather than running radare in the backend.

_**Pros**_:
* Doesn't require a beefy backend
* I've found a working, beautiful console emulator @ https://github.com/webscopeio/react-console
* ..

_**Cons**_:
* Users will need to install radare -> making it easier to go from tutorial to actual workflow but making it harder to get to tutorial.
* This doesn't work because I couldn't figure out a way to tap into user's radare installation.
---

### standalone desktop app with pyqt

Console emulator: https://github.com/lxqt/qtermwidget
Qt display/edit markdown: https://github.com/smoqadam/pyqt-md-reader


_**Pros**_:
* Doesn't require a website at all.
* It will be much easier to make than a complex backend.
* ..

_**Cons**_:
* Users may need to download tutorials -> maybe have a simple tutorial browsing site?
* ..
---

### markdown extension

Features:
- Expect input with hints and the correct answer.
- Automate certain points of tutorial by giving input.

_**Pros**_:
* Python-markdown has extension support.
* ..

_**Cons**_:
* 
* ..

**_Syntax I'm thinking:_**
<$ expect "aaa" hints=["it starts with a", "it is not recommended"] $>
<$ automate "ood" $>