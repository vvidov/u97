[📋 Table of Contents](../toc.md)

---

# Wrapping 3GL Components

Uniface supports the reuse of old legacy code and packages to the 4GL developer by _wrapping_ the 3GL code so that the dependency and complexity are hidden. 3GL components can be executed through the application server. A wrapper component has an identifiable call-in and call-out interface that allows communication with Uniface via the Universal Request Broker. Developers no longer need to understand the 3GL addressed by the wrapper component. Uniface supports user-defined data types which reduces the time needed by developers to integrate existing code into the Uniface application.

**Related Information**  

[C, C++, and Other 3GLs](Integration_with_3GL_Intro.md "Uniface provides an API that makes it possible to integrate Uniface applications and programs created in 3GL programming languages such as C, C++, Visual Basic, Cobol, Fortran, and Pascal.")