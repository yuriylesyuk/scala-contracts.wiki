# FELEE Project

(from mid-2013)

One of my spare-time research interests for a number of years, was a design of an application I have tentatively called **FELEE** - Financial Engineering Language Execution Engine. 

Working for a long time with different products that [usually] manually encode computational algorithms, I eventually came to the point of realisation of the benefits that a separation of declaration of computation and its implementation would bring for non-functional requirements. 

Introducing Financial Services Industry DSL (Domain-Specific Language), would make easier to capture calculation sequences, in a form, expected by a BA/QA; to define data structures in a manner easily mapped to input DBMS/XML messages; and to abstract away definition of execution environment. By means of execution hints/pragmas, we would let a compiler generate the code that would effectively optimise/utilise available resources as required under different platforms/deployment scenarios. 

I.e., during development/debugging of the algorithm(s), the code can be compiled into VBA/Python/Java and directly work against test data subset, meanwhile in production, we would be able to scale the code both vertically and horizontally, distributing computation or switching/mixing  backend storage as appropriate. 

An availability of API runtime connections would allow us to reuse COTS libraries, or add custom functionality as required.

The availability of such a domain-oriented language would enable a creation of a BA/QA oriented IDE-like front-end that could considerably improve the quality and productivity for end users.

And toolkits like ANTLR, llvm would let implement the above DSL and its ecosystem with a reasonable degree of confidence.

You can see a conceptual diagram of the proposed engine at the following illustration.

![FELEE Conceptual Diagram](images/felee-conceptual-diagram.png)


