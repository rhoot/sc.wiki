sc is meant to be embeddable. That is, you should be able to drop the source files inside your project and compile directly, without having to build and link sc separately. The fact that much of it is assembly can make this seem more complicated than it is. This page is meant to serve as a guide for how to achieve it in different configurations.

## GCC / Clang

When building with GCC (including MinGW) or Clang (*NOT* including the Visual Studio wrapper of Clang), embedding is fairly trivial:

* Ensure all **.c** and **.S** files in the **src** folder are being built.
* Ensure **.S** files are being assembled with preprocessor support. This is most easily achieved by making sure the compiler being used is `gcc` or `clang` rather than `as`.
* Ensure **sc.c** can find **sc.h** through `#include`.

As long as the above are true, it should compile properly for any platform.