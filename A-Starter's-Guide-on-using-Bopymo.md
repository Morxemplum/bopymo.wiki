>[!WARNING]
> This guide is a work in progress and unfinished. What you are seeing in this page is not final and subject to change

This is a starter guide written by the founder and maintainer of the Bopymo module to help interested level makers learn the basics of the module and how they can use the modules to make their own Bopimo levels.

# Why Use Bopymo?

Before I start teaching you the basics of Bopymo, we need to answer a couple of questions you probably have, along with ruling out any misunderstandings regarding what this wrapper is and what it is about.

## Bopymo does NOT incorporate scripting into Bopimo

One of the things I see plenty of new users of Bopimo suggest when wanting to develop levels is a way for them to "program" in Bopimo. If we were to take this statement at face value, Bopymo incorporates this suggestion head-on. With Bopymo, you program in Python and allows you to channel your programming skills into designing and developing your own Bopimo levels.

However, this is not what people usually mean when they say they want programming in Bopimo. Most of these people come from platforms such as Roblox or Garry's Mod, which has built-in features for programming through what is known as *scripting*. Scripting allows for users to write code -- in the example of Roblox, using the Lua programming language -- in-engine and translates the code inside of a script to affect game logic or in-engine behavior before or during a live session. Bopymo is _NOT that_. Bopimo's engine currently does not offer a way for level makers to make and execute custom scripts inside their engine, and is considered to be an upcoming feature that will be implemented in a future version of Bopimo.

### Instead, Bopymo does this

Although I like to call Bopymo a wrapper, if you want to be technical, _Bopymo is a translation tool_. Bopymo reverse engineers the bopjson format, Bopimo's plaintext version of their level format in the JSON format, and encapsulates the types, objects, and attributes in Python classes. When you write a Python script using Bopymo, you are technically making a bopjson file being represented by Python instances. It is when you decide to export the level to a file, translation methods are called to convert the Bopymo instances into Python dictionaries, and finally converted into the JSON objects that make up the bopjson format. 

So Bopymo scripts _do not directly modify in-engine behavior_ during a live session unlike the scripting you see in other sandbox titles. Rather, Bopymo is taking your script and generating a playable Bopimo level with the code you've written. While it may not sound as exciting as you think, if you really have a yearn for programming and want to do programming in Bopimo, this module is the closest you're ever going to get until the developers add their own methods.

## Bopymo is NOT a full replacement for the Bopimo level editor

Bopymo technically incorporates (nearly) all of the bopjson format, so you can theoretically create your own engine that follows the bopjson format. If your engine is fully conformant with bopjson, then this module will be effective in writing files for your engine as well. At the end of the day, bopjson is a bunch of text in a file, whose standards are dictated by Bopimo. For that file to mean anything, you need to have an engine that can read bopjson and load your level. 

Even I, the founder and maintainer of Bopymo, still use the Bopimo client and in-built level editor; the level editor is useful for me to help design new level ideas, play test my generated levels, and quickly stage fixes that I will mirror to my script.

### Instead, it is an alternative backend that opens up new workflows

Consider Bopymo a companion to your level making experience in Bopimo. With Bopymo, you are able to use the full Python programming language to make your levels. This includes the ability to use custom Python packages and translate higher-level concepts into Bopymo scripts that can help you pull off features that would otherwise be incredibly difficult or impossible to pull off with the Bopimo level editor. In addition, if you find some of the editor's features dubious (e.g. Bopimo's "Pending Changes" instead of an undo system, Bopimo's backup feature not reliable enough), you can have full confidence by working in the comfort of the text editor/IDE of your choice. 

## Remaining Questions

Now, the question "Why use Bopymo?" is quite a generic and vague question, so let's break this up into a couple more specific questions that I can answer:

### Why should I have to use a programming language? This sucks

You have every right to use the current Bopimo level editor if you are not interested in programming. I did not make this module expecting it to overtake the level editor or expecting it to be ubiquitous. I made this out of my own love of programming and I found this to help me relearn my Python skills. This is meant for people who love programming and desperately want to incorporate coding into their development process.

However, if you are a developer and feel super ambitious, I'm sure you will find a way to embed this module into a custom editor. If you ever need help with embedding, I'm here to help and I will be thrilled for my module to be more accessible.

### Why would you use Python? Why not use C, C++, Rust, or [Insert Trendy Language] instead?

When I pitched my wrapper out to the Bopimo community, several people -- including the main developer FireCatMagic -- made offhand comments about how Python is not their preferred programming language and would've preferred if I wrote it in *their* language instead. Upon a bit of deliberation, I chose the Python programming language for a couple of reasons:

* Python is one of (if not *THE*) most popular programming languages there are out there. Not just programmers use Python. Python is used by data scientists, researchers, web developers (besides JavaScript), engineers, and more. On top of that, new programmers tend to learn Python as their first (and often only) programming language. So by choosing Python, I am casting the largest net so that any Python programmer will be able to use their skills to make scripts.

* When it comes to syntax, Python is very legible and easy to write. It is easy for programmers to write quick Python scripts to do things. I don't want writing Bopimo levels to be a chore, so by adopting Python, writing levels can be **fun**. That is the most important thing I want people using this module to have.

* As of right now, performance is not the biggest concern. I know that there are plenty of programmers and users out there who want to get the most efficient machine code for performing tasks; I am one of those people. At the same time, it is important to recognize the priority of performance in an application; applications that are continuously running in real time or demand low latency are going to need any performance gains they can get. Since Bopymo generates levels ahead of time and doesn't modify behavior in a live session, performance is not critical. That being said, I will make optimizations overtime to ensure that generation times can be fast, even on weaker hardware. To quote an infamous computer scientist Donald Knuth: "premature optimization is the root of all evil."

### What benefits will I get by using Bopymo over the default level editor or manually modifying the bopjson?

By adopting Bopymo and writing levels through Python scripts, you do have several key benefits you will not get by using the level editor or editing a bopjson file.

* You can have a look over an entire Bopimo level that is more human-readable than bopjson. Bopjson is technically readable, but you're reading *pure data*. This does not scale very well and can make large levels difficult to read and understand, especially if you don't know how the format works. With Bopymo scripts, you are reading *instructions* on making a level. This can be further human-readable and understandable by the use of comments, a feature that is not standard in JSON (and bopjson). Legibility will depend on the person who wrote the script, but well documented code is a night and day difference over reading a bopjson file.

* Depending on how efficient your code is, Bopymo scripts will often have much smaller file sizes than an equivalent bopjson file. If you're really efficient, you can compare the file sizes to bop files: binary files of the Bopimo level format. This helps fix one of the biggest downsides of bopjson: it's large file size. By writing a level in pure Bopymo, you can save file space.

* The Bopimo level editor, while it supports all of the basic features needed to make a Bopimo level, it does not give level makers full access to everything in the Bopimo engine. There are many hidden, upcoming, or unfinished features that are present in the Bopimo engine that often requires modifying a bopjson file or settings files to obtain. Bopymo is meant to reverse engineer bopjson, which includes hidden features. With Bopymo, you are able to tap into hidden features of the Bopimo editor with a first-class experience.

* Following the previous point, Bopymo does more than just reverse engineering the bopjson format. It offers many additional tools and incorporates community-based features with a first-class experience.
    * The biggest example is Decals; decals are not an official object in Bopimo, but rather created using Item Meshes with clothing that display a texture. Especially with decals that use the pants mesh, using and modifying decals in the level editor is difficult in the level editor. Bopymo incorporates a Decal class that abstracts the pain points away and you can use Decals as if they were any other object.
    * In addition, I have incorporated several useful methods for Vectors, a type used in Bopimo to represent information in 3D space. Using these methods allows for programmers with an understanding in vector math to pull off impressive features in Bopimo.

* With Bopymo, the power you have over making levels is only limited by your programming skills. You are able to quickly script levels that would otherwise be very tedious to make in the Bopimo level editor. With Bopymo, you have full control and unrestricted freedom.
