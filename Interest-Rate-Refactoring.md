Refactor Model Hierarchy; Factor out Interest Rate trait; Break
contracts.examples down into models and examples.

[[https://github.com/yuriylesyuk/scala-contracts/commit/ceb1c9f73a639c06cb6e0c6dc70d8a5420fbe99d]]


The idea behind it was to implement an alternative Model and while doing it create a little bit more useful Interest Rate Model, as per one of the original Anton's TODO suggestions. 

The [[http://www.columbia.edu/~mh2078/LatticeModelsFE1.pdf]] article was taken, and as part of its implementation the Geometric Interest Rate Model was coded and used for pricing a Zero-Coupon Bond. 

It is derived from [[Luenberger's Investment Science|http://www.amazon.com/Investment-Science-David-G-Luenberger/dp/0199740089]], which we would like to follow eventually, but for now it's a nice example in a single place.


That code is in LatticeModelsFE1Examples.scala file. 

Before:
[[/images/examplesbeforerefactoring.png|width=400px]]

After:

[[/images/modelsandratesrefactored.png]]



The object ExampleModel is now an abstract class GenericModel (would the DiscreteTimeModel be the more appropriate name?) and it uses abstract trait InterestRateModel with abstract method rateModels, used by discCalc and implemented by concrete subclasses. 

Two traits, ArithmeticInterestRateModel and GeometricInrestRateModel are specific implementations of original PJE (Payton-Jones, Eber) and MH (Martin Haugh) papers respectively.

There are two models now in form of objects, instantiated with specific traits, ExampleModel (better name - PJEModel) and LatticeFE1Model. 

The Cashflows object is now extending GenericModel with an appropriate rate model and overriding eval method. I am wondering if this design follows your original intent?

Just below dash lines I have drawn 'example' objects that use corresponding models. 

So you can use this part of the diagram to 'navigate' among examples. 

Classes from .contracs.examples packages are broken into .models and .examples as appropriateness. 
