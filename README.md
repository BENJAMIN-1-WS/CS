<div align="center">

# C# · Data Structures Lab

![C#](https://img.shields.io/badge/C%23-6741A7?style=flat-square) ![Data Structures](https://img.shields.io/badge/Data%20Structures-343F50?style=flat-square) ![Dotnet core](https://img.shields.io/badge/Dotnet%20core-485767?style=flat-square)

**Trace how values move through linked nodes, queues, stacks and binary trees in a set of C# console exercises.**

[Solution](Generics.sln) · [Driver](Generics/Program.cs) · [Data structures](Generics/) · [Games](Game/)

</div>

## Start with a queue

Open [Generics.sln](Generics.sln) in Visual Studio. The solution references [Generics.csproj](Generics/Generics.csproj), which targets .NET Core 3.1. Use a compatible SDK for the original project.

The demo calls inside `Main` are commented out. In a local working copy, enable `p8()` in [Program.cs](Generics/Program.cs) and run the console project. It inserts five numbers, removes the front item and prints the queue again.

| Operation | Expected contents, front first |
| --- | --- |
| Insert 10 through 14 | 10, 11, 12, 13, 14 |
| Remove the front item | Returns 10 |
| Inspect the queue | 11, 12, 13, 14 |

## Compare the implementations

| Structure | Read first | Try next |
| --- | --- | --- |
| Linked list | [Node.cs](Generics/Node.cs) | Follow an insertion in [List.cs](Generics/List.cs) |
| Queue | [Queue.cs](Generics/Queue.cs) | Trace the first removal in `p8()` |
| Stack | [Stack.cs](Generics/Stack.cs) | Compare [StackArray.cs](Generics/StackArray.cs) and [DoubleStack.cs](Generics/DoubleStack.cs) |
| Binary tree | [BinNode.cs](Generics/BinNode.cs) | Find the traversal methods in [the integer examples](Generics/BinTreeNode%28int%29Methods.cs) |

## Separate exercises

The [class exercises](Classes/), [shape inheritance example](ExtendClass/Shape.cs) and [card and dice games](Game/) sit alongside the solution. Open these files individually when exploring the coursework.
