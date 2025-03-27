# Preamble

A while ago an initial parser and internal model for Protobuf/gRPC support was merged.
Before that, there were rudimentary IFEX-model to protobuf templates (Jinja), but it was clear that for **reading** protobuf/gRPC IDL and for translating fully to-and-from gRPC, a more comprehensive approach was necessary.

This post, although published some months later, documents the way that part of the tooling is designed and some of the challenges in the implementation - it can be useful to understand why the implementation looks the way it does.

Furthermore, it could also give an insight into how future implementations are likely to be designed, with the model-to-model transformation method.

----

# Protobuf input and conversion

## Stepwise approach

The protobuf/gRPC language appears simple, and somewhat primitive but the official grammar shows it still has a fairly complex syntax.  Parsing and fully interpreting the interface descriptions in Protobuf and converting it via IFEX turned out to be a challenging task.

The originally presumed approach was:

1. Use some existing protobuf parser from the protobuf project/ecosystem.
2. Write code that traverses the internal python representation of the parsed .proto files, and convert this model to the IFEX Core IDL internal model (ifex_ast).

There are standard python libraries provided for protobuf.  However, they seem created to provide an API to produce or consume protobuf messages from Python, and that is actually quite different from the task to parse and "understand" (and traverse/translate) the input IDL itself, not the messages that adhere to the IDL.  One clue is that these libraries expect the original `protoc` compiler to be run on the input IDL first, and then they process a pre-processed intermediate format created by `protoc`.

Trying to traverse the object-model used by these libraries was frankly a complete mess.  It seems likely that these libraries are some sort of automated python-wrappers on top of a C implementation, because within the object model is an endless supply of very "low-level" concepts, like C-style enumerations with explicit integer values, and an internal representation that seems very over-complicated for a high-level language like Python.  For example, the model included multiple collections referring to the same objects, and pointers/references between objects, and back to their parents, etc.   This might be necessary in a low-level C implementation, but not for our python-based abstraction level.  In the end, I found no documentation on the internals of these libraries, and it was close to impossible to reverse-engineer them in order to understand how to use the parsed information.

The revised approach was therefore:

1. Find or write a separate grammar for the protobuf language (BNF/EBNF))
2. Use a parser generator to create a parser for the grammar to create a _new_ parser for the .proto IDL files.
3. Traverse the abstract syntax tree provided by the parser and produce the necessary output (e.g. create an IFEX Core IDL AST from it)
4. Continue with IFEX AST (for example print it out as YAML/IDL, or transform to another format)

After analyzing the complexity, as well as the results of Lark, the approach was modified a bit further.  Especially step 3 can be seen to be done in two stages - traversing and interpreting the input stream, and creating a nicely abstracted Protobuf AST from it.

[Lark](https://github.com/lark-parser/lark) is more than a Lexer that produces only a stream of tokens -- it is a Parser that produces a Tree-like structure that reflects the "objects" that have been identified according to the grammar.  However, the output is at first only slightly more useful than a stream of tokens since it is quite a low-level representation.  There are only two major node types: Tree, and Token.  It includes a lot of details that directly reflect the (many) grammar rules (and, depending on how the grammar is written, sometimes details missing).  The situation can be improved by tweaking the grammar to identify objects and information we actually want to keep, and which information should be thrown away.  The Lark documentation suggests how to process/modify the tree to improve it.  Despite that, the output does not quite present the results in the fully abstracted and easy-to-use Abstract Syntax Tree (AST) representation that we would prefer.

The hierarhical tree made up of @dataclasses that represent each node have been useful for IFEX Core IDL.  A similar approach could be done for Protobuf, to define our "ideal" AST representation (something easy to analyze, understand, and process further).  Even if there is significant work in defining this and then using it as an intermediate format, it breaks the problem down into smaller steps.  The approach requires more work than first expected, but it does make each step less complex and ultimately managable.

Furthermore, when it comes to finding/adopting a grammar, I did not find one an appropriate one (see comments in the grammar file).  I therefore was required to write the grammar from scratch, based on the protobuf documentation.  The documentation includes BNF-like grammar statements that could be partially reused, but additional context is needed, and overall the documentation seemed incomplete and even wrong in a few places.

### The new stepwise approach:

1. Write a [new Lark grammar](https://github.com/COVESA/ifex/blob/master/models/protobuf/protobuf.grammar), by using the EBNF grammar rules from [the protobuf specification](https://protobuf.dev/programming-guides/editions/), and modifying them to fit Lark syntax. Optimize some of the definitions to make the Lark grammar smaller/more expressive (which in turn makes the output tree simpler).
2. Define an "ideal" AST representation of protobuf.  See `protobuf_ast.py` which written in the same way as `ifex_ast.py` for IFEX.
3. Define some Tree "patterns" to identify in the Lark output tree, and write pattern-matching code that can be used to extract information from the tree.   This is to simplify the interpretation of the Lark output.
4. Traverse the Lark output tree, match against recognized Tree/Token patterns, and do any other needed processing to build up a Protobuf AST in our new preferred format.
5. Now, for translation, traverse the Protobuf AST we just created again, and from there produce an IFEX AST (model-to-model transformation).
5.1 We can note at the time of writing, Protobuf-to-IFEX is using the direct and imperative-code style of creating the IFEX objects 
(see level 2 in [5+1 levels of transformation](https://github.com/COVESA/ifex/wiki/2024%E2%80%9011%E2%80%9005-The-5--Levels-of-IDL-translation-approaches) blog post).

6. Continue with the IFEX AST (for example print it out as YAML/IDL, or transform to another format)

### A comment on Field Numbers

Enumerating each fields is a particular quirk of the protobuf language.  For now we're assuming that the field numbers
are not relevant when converting away from protobuf, (our focus is more on RPC-style interfaces and gRPC usage than the
protobuf extensible message format).  

As far as I have understood, the field numbers control the serialization order, and is inteded to allow the protobuf message formats to
be extensible and future-compatible.  It can also seemingly be used for some special tricks such as specifying
in a derived type what fields should not be used in a particular situation.  For most of the embedded use-cases where
IFEX is currently deployed, we are in control of the interface definition and guarantee compatibility, instead of
complex approaches to growing the message formats with (questionable) backwards compatibility.   

At the time of writing this, the field numbers are not stored in the model when converting protobuf/gRPC to something else.  However, the handling of the field numbers could be added if someone sees a need for them, and when converting IFEX *to* protobuf, new field numbers could presumably be created by just enumerating the fields.

