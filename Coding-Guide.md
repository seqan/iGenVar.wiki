# Where to write the code documentation: in .cpp or in .hpp files?

- Write short categorizing comments in the header files, to keap them relatively clean and clear. Describe the API designs and how they are used.. These comments discribe your public interface for clients. -> `.hpp` files.
- Write detailed comments next to the implementation files to ensure code understanding and make changes to algorithms easier.
Describe the implementation alternatives / issues and decisions in the implementation: that’s for yourself and other maintainers, even someone reviewing the design as input to some next-gen system years hence. -> `.cpp` files.

This is a much discussed problem. You can read more about it [here (exceptionshub)](https://exceptionshub.com/c-where-to-write-the-code-documentation-in-cpp-or-in-hpp-files.html) and [here (stackoverflow)](https://stackoverflow.com/questions/355619/where-to-put-the-doxygen-comment-blocks-for-an-internal-library-in-h-or-in-cpp).

# Doxygen Commands
https://www.doxygen.nl/manual/commands.html

# Coding Style
- Structs and classes should start with a capital letter.

# Commit Style
- We follow the rules of seqan: https://docs.seqan.de/seqan/3-master-user/about_contributing.html