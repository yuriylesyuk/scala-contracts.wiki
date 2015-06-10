# Scala-Contracts Project

The contracts engine is a domain-specific language for describing financial contracts, like bonds, futures, options, etc., as well as their combinations.

It implements the ideas, based on seminal paper, written in 2000 by Haskell expect Simon Peyton-Jones and financial expert Jean-Marc Eber, describing  a usage of a functional language for the purpose of financial contracts description.

It is a port from a Haskell implementation written by Haskell expert Anton van Straaten in 2007 http://web.archive.org/web/20130326233424/http://contracts.scheming.org/.

In 2012, Scala expert Channing Walton has ported most of the DSL engine and recently I have joined him to finish the port and progress the work further by evolving additional functionality.

The three main components are contracts engine, server, and client. The engine is written in Scala; server - Scala/Lift, and client is an Angular2 Single-Page Application.

The working demos of the server, embedding the engine, and the client are deployed on the Google App Engine platform.

The server is accessible via http://scala-contracts-server.appspot.com URL and a tool like Postman can be used to interact with it directly.




## Implementation Methodology
I know-I know, it's Agile as there is no alternative for it anymore anyway.

But I am old enough to be originally educated on RAD/JAD techniques and this article demonstrates benefits and assumptions behind heavy stress on the prototype as the product of RAD/JAD process as well as an overlap between two approaches.

[[https://bobsleanlearning.wordpress.com/reference/what-is-rad-jad/]]

## Deployment Diagram
[[images/scala-contracts-deployment.png]]


## [[FELEE|felee]]

## [[Scala Contracts UML|scala-contracts]]


## Appendix C [[Financial Schematics Diagrams|finschemas]]
After Mr. Goyder's one described in [[Optimal Architecture for modern analytics platforms|http://bfi.cl/papers/Goyder%20Gibbs%202011%20-%20Optimal%20architecture%20for%20modern%20analytics%20platforms.pdf]]
15/03/2012, 26 pp paper, see Fig.1.
