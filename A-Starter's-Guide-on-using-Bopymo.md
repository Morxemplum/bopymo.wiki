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

# Getting Started

Now that we've addressed potential misconceptions and the benefits you'd get from using Bopymo, let's introduce ourselves to the general workflow of Bopymo as we introduce the basic features behind them.

## Setting Up a Bopymo Script

Make you that you have read the [requirements](../#requirements) for Bopymo so you have the appropriate environment.

First thing's first, we need to create a new Python script and set it up so that we can start using Bopymo. Fortunately, Bopymo is designed in a "plug and play" fashion, so all you really need to do is import Bopymo to access the entire module. In the repository, create a new Python file and add this line

```python
from bopymo import *
```

This line will immediately import the entire Bopymo module and gives you access to all the classes and types. Now, *it is bad convention to use a \* for importing modules*, but since we are creating our level we don't want to have to deal with manually importing Bopymo classes and types constantly. When we get to finalizing our level, we will be replacing this by only importing the classes and types we need.

To follow regular Python convention, we are also going to be implementing a `main()` method to put all of our code in. So now, your initial script should look like this:
```python
from bopymo import *

def main():
    pass

if __name__ == "__main__":
    main()
```

## Setting Up Our Bopimo Level

Now that we have our script set up, let's start our Bopymo script by creating a `Bopimo_Level` object. The `Bopimo_Level` class contains metadata, level settings, and all of the objects inside the level. Bopimo calls their objects "Blocks", but for the sake of this guide, I am going to be referring to all blocks as "objects". 

The following line of code below will create a brand new Level object that we can use.
```python
level = Bopimo_Level()
```

This is legal Bopymo code that will create a level object. However, I'm sure that most of us want to give our level a name and a description. Fortunately, the level object can be instantiated with a given name and description.

### Declaring Metadata

```python
level = Bopimo_Level(name = "Starting Guide Level", description = "This level is gonna teach me how to write Bopimo levels using Python!")
```
>[!NOTE]
> The `level` and `description` keywords are the names of the parameters, and are not required to instantiate a level. However, in Bopymo, it is strongly recommended that you supply keyword arguments rather than sequential arguments. This will ensure your code is less likely to break in future updates.

Perfect! Now we have a Bopimo level that has a custom name and description. And by default, the Bopimo version that our level will be using will be the latest feature version that is correlated to the Bopymo version. So we can assume that our module will have access to the latest features.

### Changing Level Settings

Now, let's start changing the level settings. The way we change level settings is by modifying the attributes of our Level object. For example, Bopimo's default value on a death plane has a relatively low altitude to where we are going to be building our level. So when players fall into the void, there will be a noticeable delay before they reach the death plane and die. The death plane is represented by the `death_plane` attribute, so we're going to set our level's death plane to have a lower value. We're going to set it to a value of `-100` instead of the default `-1000`. To modify an attribute of an object, you will write a line of code in the following format:
```
<OBJECT>.<ATTRIBUTE> = <VALUE>
```
Employing this format to change the death plane, our code stub should now look like this:

```python
level = Bopimo_Level(name = "Starting Guide Level", description = "This level is gonna teach me how to write Bopimo levels using Python!")
level.death_plane = -100
```

Great! Now when players fall off the map, they will reach the death plane quicker and respawn faster.

Let's start changing our level's environment. We're going to be changing the level's skybox to something a little more relaxing. Bopimo represents the skybox attribute by an integer value. By default, we're going to have a value of `0`, which is the "Day" skybox. Let's lower the sun and get a nice sunset. The "Sunset" skybox is represented by a value of `1`. The skybox attribute is called `sky`. This following line of code will change the level skybox to our Sunset skybox.

```python
level.sky = 1
```

### Introduction to Enums

The line of code that we wrote to change the sky is legal Bopymo code, and is how the data is represented verbatim in a bopjson file. However, there are a couple of problems with assigning a direct integer to a property like the skybox.

* Memorizing what integers represent what values is not easy. Oftentimes, properties that rely on integer values will have dozens of values that represent different settings. Keeping up with the latest values is difficult and exhausting
* This makes you prone to typing in an incorrect, or worst case *nonexistent*, value. When typing in nonexistent values, you will get undefined behavior, or worst case have the client error and crash.
* These values can be changed at **any time** by the Bopimo developers. An integer that represents one value may represent another in a future version. This will break your code and require you to correct the value(s) to work in later versions.

This poses a significant problem. Fortunately, Bopymo solves this issue by using something called *enums*. Short for enumerated types, enums abstract constant integers into human-readable values. This not only makes it easier to access different values, but also helps future-proof your code and abandons the need to memorize values. Bopymo has various defined enums to accommodate many different settings.

Let's go back to our skybox. Instead of using an integer to change the sky, we are going to be using the `Sky` enum to set the skybox for our level. For the "Sunset" skybox, the value would be `Sky.SUNSET`. Using the new enum, the line of code should now be

```python
level.sky = Sky.SUNSET
```

Now our skybox will be guaranteed the sunset skybox. Python will handle the Enum behind the scenes and fill it in with the equivalent integer. This means that the appropriate enum is interoperable with integers on a given property.

### Working with Data Structures (Arrays)

Let's change the level's music. These are a collection of songs from the official Bopimo soundtrack that will play in the background and enhances your level's atmosphere by adding a diegetic element players will be listening to while playing your level. Since we have a relaxing level, let's choose some songs that give a relaxing feeling. I find that the songs "Serene", "Sicilian Street", and "Late Night Fireworks" tend to fit the tone pretty well, so that's what I want to use. The `Music` enum will have all of the song titles we can choose from.

But here's the thing, I want to add *multiple* songs to my level music, but how would I do that? Bopjson has special types within their format that help represent the data structures that we'll need to add all of our music. Since enums will be translated to their respective integer values by Python, we will simply use an array of integers. Bopjson uses 32-bit integers to represent their music values, so the type that we'll need to use is `Bopimo_Int32Array`. The following lines of code will add all of our music to our level.

```python
level.music = Bopimo_Int32Array()
level.music.add_int(Music.SERENE)
level.music.add_int(Music.SICILIAN_STREET)
level.music.add_int(Music.LATE_NIGHT_FIREWORKS)
```

Great. But we can improve this code and do this all in one assignment. Fortunately, `Bopimo_Int32Array` does allow you to give a Python list as an argument and create the array. So now it should look like this:

```python
level.music = Bopimo_Int32Array(
    [
       Music.SERENE,
       Music.SICILIAN_STREET,
       Music.CAVE_AMBIENCE,
       Music.LATE_NIGHT_FIREWORKS
    ]
)
```
>[!WARNING]
>Python does not have a bit limit on their integers, unlike most programming languages. However, as implied by the number "32", the integers in this array (and for most integer properties in Bopjson) are represented by only 32 bits. If you give a number that cannot be represented by 32 bits, you will have a value that will [overflow](https://en.wikipedia.org/wiki/Integer_overflow) into a value that *can* be. When an array is given an integer that can't be represented in the appropriate bits, Bopymo will throw an error. It is the level maker's responsibility to handle overflowing and under-flowing values.
 
Great! Now we have set our level's music by using an integer array and will play the songs we want to our players. There are far many more things we can customize about our level, but we are going to move on to actually making our level.

Our script so far should look like this
```python
from bopymo import *

def main():
    level = Bopimo_Level(name = "Starting Guide Level", description = "This level is gonna teach me how to write Bopimo levels using Python!")
    level.death_plane = -100
    level.sky = Sky.SUNSET
    level.music = Bopimo_Int32Array(
        [
           Music.SERENE,
           Music.SICILIAN_STREET,
           Music.CAVE_AMBIENCE,
           Music.LATE_NIGHT_FIREWORKS
        ]
    )

if __name__ == "__main__":
    main()
```

## Creating Objects In Our Level

Alright, now that we have finished configuring our level metadata and settings, it's now time to start creating our level. The various objects that are available in Bopimo are encapsulated in Python classes, each with their specific attributes and methods that we can use to create and configure our objects to how we would want them.

First, what is our level going to be about? Well, considering Bopimo is a 3D platforming game, it's only fair that for this guide we should create a simple platforming course that demonstrates all of the basics of Bopymo. We're not going to worry too much about a theme here.

### Creating Primitives

To start off, we're going to focus on creating primitives. What are primitives? Your cubes, ramps, cylinders, and all of the basic blocks in Bopimo are what I call "Primitives". They are the basic building blocks for what helps give your level shape and structure. In Bopymo, primitives are all represented by one class: `Bopimo_Block`.

Let's start by creating the primitive that the Bopimo level editor starts you out with: The Baseplate. Despite it being a baseplate, there are a couple of configurations that we'll need to perform on a block object to get it to match the characteristics, and we can do this by setting properties.

Let's create a variable called `baseplate` and assign it a brand new instance of `Bopimo_Block`.
```python
baseplate = Bopimo_Block()
```

By default, when you create a block object, it will be in the shape of a Cube (or rectangular prism if you want to be a geometry nerd). However, the shape for the default baseplate is not a cube; it is a cylinder. To change the shape of a block to a different primitive, we are going to be setting the `id` attribute using the `Block_ID` enum. The `Block_ID` enum comprehensively lists nearly all possible object IDs in Bopimo, but we're going to be focusing on the primitive IDs. The value for a cylinder is `Block_ID.CYLINDER`. 

```python
baseplate = Bopimo_Block()
baseplate.id = Block_ID.CYLINDER
```

#### Introducing The Vector3 Type

So now our block is the correct shape, but there are a couple other properties we need to change to get it to match the original: position and size. This is where `Bopimo_Vector3` is going to come into use. The Vector3 class encapsulates mathematical vectors used to define values in 3D space, using X, Y, and Z numeric values (in that order). This is used by 3D engines to represent various transformation data, such as position, rotation, scale, or directions. Bopimo is no exception. 

While we can change the attributes individually, `Bopimo_Vector3` requires you to specify the XYZ values to construct an instance (there are alternative and special constructors, but we'll worry about those later). Bopimo puts the default baseplate at a position of `(0, -6, 0)`. It is odd that the baseplate is not in the origin position, but I'm assuming the developers have done this to not only adjust for the thickness of the plate, but also so that a Bopi's head position will be at a Y level of 0. In addition, Bopimo scales the default baseplate to a size of `(250, 6, 250)`. Not only for plenty of thickness, but also plenty of building space for level makers to start building from. To set our baseplate to these values, we will instantiate `Bopimo_Vector3` instances with those XYZ values.

```python
baseplate = Bopimo_Block()
baseplate.id = Block_ID.CYLINDER
baseplate.position = Bopimo_Vector3(0, -6, 0)
baseplate.scale = Bopimo_Vector3(250, 6, 250)
```

Congratulations, we now have a 1:1 recreation of the default baseplate using Bopymo.

#### Introducing the Color Type

Bopymo's classes will have default values for attributes that are meant to mimic the default values for Bopimo's level editor. So technically, our baseplate is already in the correct color. But that's boring. I want our level to at least have a little bit of pizazz. One of the easiest ways that we can make our newly created baseplate unique is by changing the color. To do this, we need to use a special type called `Bopimo_Color`. The class encapsulates your typical [RGB color model](https://en.wikipedia.org/wiki/RGB_color_model) with 8-bit unsigned integer values, meaning that each channel's value will range from 0 to 255. There is no alpha channel present in this color object; while it is valid bopjson, the alpha channel is never used and is planned on being removed in a future version of Bopimo.

Let's make our baseplate represent sand. Using an online color picker, I found an optimal sand color that has an RGB value of `(232, 182, 118)`. So let's apply this value to our baseplate using `Bopimo_Color`

```python
baseplate.color = Bopimo_Color(232, 182, 118)
```

Great, but the underlying checkerboard pattern doesn't give a convincing representation that this is supposed to be sand. I think the "Waves" block pattern will help sell that this is meant to be a sandy material. Fortunately, we can use the `Block_Pattern` enum to set the `block_pattern` attribute of our baseplate.

```python
baseplate.block_pattern = Block_Pattern.WAVES
```

Perfect! Now we have taken the default baseplate and further customized it's attributes to change its appearance. So now the entire baseplate configuration should look like this

```python
baseplate = Bopimo_Block()
baseplate.id = Block_ID.CYLINDER
baseplate.position = Bopimo_Vector3(0, -6, 0)
baseplate.scale = Bopimo_Vector3(250, 6, 250)
baseplate.color = Bopimo_Color(232, 182, 118)
baseplate.block_pattern = Block_Pattern.WAVES
```

#### Introduction to "Quickhanding"

So far, the setup for making blocks in Bopimo seems pretty straightforward. However, it took us 6 statements to create and define our baseplate to the way we wanted it. What if there was a way that we can take all of that configuration and declare it upon instantiation? Fortunately, the `Bopimo_Block` class offers parameters that you can put in to quickly define the most commonly used attributes. Nearly all of the attributes that we have defined can be offered as arguments in the constructor, with the exception of `block_pattern`. Taking advantage of these constructor parameters with keyword arguments, we can get this baseplate created using only 2 statements.

```python
baseplate = Bopimo_Block(
    id=Block_ID.CYLINDER, 
    position=Bopimo_Vector3(0, -6, 0), 
    scale=Bopimo_Vector3(250, 6, 250), 
    color=Bopimo_Color(232, 182, 118)
)
baseplate.block_pattern = Block_Pattern.WAVES
```

What this code block demonstrates is a concept that I informally like to call "quickhanding". Bopymo classes have varying attributes that can be quickhanded, but the main purpose of quickhanding is to use keyword arguments to quickly define objects without the need to assign them to a variable. And you will see where this concept will come into good use.

## Adding Objects to Our Level

We managed to create a sandy baseplate using some Python code, but if we were to take the code we have so far and translate it into a bopjson file, you'll still have an empty level with no blocks. Where did my baseplate go? Well, you did create the baseplate, but we need to take our block object and add it to our level's `blocks` structure, represented by a Python dictionary. **A level will only contain the blocks you have added to its dictionary**. A common mistake you'll probably run into when using Bopymo is _forgetting to add the block into the level_. So let's add our baseplate into our level so it will show up.

The `Bopimo_Level` class has various methods on how to handle a level's blocks. The one we're going to focus on is a method called `add_object`. This method is what we're going to use to add our block object into the level.
```python
level.add_object(baseplate)
```

Now when we go to generate our level, the final bopjson file will have our created baseplate. 

If you are an especially keen observer, you'll realize that this method actually returns an integer. The integer that is being returned is the object's `UID` in the level. This UID serves as a integer reference to our block object in the level's object dictionary. This is a default attribute in the bopjson format to help uniquely identify objects, so they are randomly generated. Bopymo will ensure that no collisions will occur when objects are added to a level in the very rare chance they happen. In future Bopimo versions, this UID value will be required to reference other objects (example: the Portal object and its destinations) when configuring objects. 

