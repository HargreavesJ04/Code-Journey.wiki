To be honest this was a way less embarrassing experience than I imagined. The thought of me — someone who has coded before — doing "Hello, World" again upset me. Like, of course I know how to display a simple string… but do I know how the IDE actually turns my code into something that runs? Do I really understand what an IDE is, what .NET is, or even what a variable really means under the hood?

All things I didn’t know beforehand. And that was the real root of why I struggled so much with coding. I relied way too much on YouTube videos, wikis, and asking ChatGPT mind-numbing questions like “why won’t this method work?” I simply lacked the core fundamentals of programming, and I thought jumping in while watching tutorials would somehow just work — kind of like my experience with Unreal Blueprints (which, looking back, just proves I barely understood the nodes I was dragging around).

(below will mostly serve as notes and my experience — all logs will function like this. and although they may seem repetitive or useless to an experienced programmer, please keep in mind: the primary objective of this blog is for my studying)

for starters: .NET and an IDE.

.NET is a framework that C# runs on. I like to think of it like a game engine — it gives me tools to build stuff. One of those tools is the BCL (Base Class Library) which basically gives the IDE a ton of built-in classes and methods like System, which is used when calling methods like WriteLine().

an IDE (Integrated Development Environment) is just an app for writing code — kind of like how Photoshop is used to edit photos, the IDE is used to “edit” and write programs. It translates your C# code into CIL (Common Intermediate Language), which then gets executed by the .NET runtime (specifically the CLR, or Common Language Runtime), which turns it into machine code that the CPU understands.

technically, I could write my code in Notepad if I wanted, but I’d lose all the helpful stuff — like syntax highlighting, autocomplete, error detection, and especially debugging tools. so yeah… not recommended.

next up is syntax, which is like grammar for code.

a literal is something with an actual value — like "Hello, World" is a string literal. it's not a variable, just a raw value written in the code.

an identifier is just a name that points to something else — like a method, variable, class, etc. in Console.WriteLine(), the WriteLine part is an identifier referring to the method that prints stuff to the console.

