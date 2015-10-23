>__Note:__ This page is meant to be a scratchpad for on-going discussions of 'roadmap' nature. Some paragraphs are meant to be converted into issues and removed there. Other paragraphs are going to become issue labels and milestones.

## Milestones

**M1** [Done] Theme: As published originally; finish Anton's scope of work;

**M2** [Done] Theme: Options; add European and American options; add another use case (model and calculations); make the DSL more debug-friendly.

**M3** [In progress 80%] Theme: Usability; add GUI for interaction with existing contracts, add an ability to create new contract definitions; provide tracing on a client side; provide 
persistence services for storing an interim work.

**M4** [Planned] Grok lattice machinery and re-instate Currency and Date support; Documentation for using Models, and lattice 'algebra'

**M5** [Planned] let users use Web GUI to enter contract definitions and execute them [user-defined contracts] using scala interpreter interface.



## Current State

The unit test package implements a number of  models, using same core DSL:

1. EberModel, former Generic Model;
2. LatticeModelsFE1Model, Martin Haugh's FE course at Columbia University;
3. EmployeeStockOptionModel, as per Antony Banks articles.

| Decision    | Issue       | Comment |
|----|-----|------|
|There is a known issue with stock modelling. It is currently non-currency and non-date aware.|[Created](https://github.com/channingwalton/scala-contracts/issues/11)| |
|There is now Valuator object that effectively exposes pre-canned models, including options. It is aan excellent interface for client apps. I plan to use it for M3 phase, but it is also good for a command-line utility. Therefore, a question is: do we want a command line utility, that lets to interact with the scala-contracts project?| |

The M3 Theme, as per previous mail is to upgrade GUI to support valuation of the options. With it we would get 
ourselves to the level of online option calculators like 
http://www.hoadley.net/options/binomialtree.aspx?tree=B
or 
http://www.mngt.waikato.ac.nz/kurt/frontpage/studentwork/danielchainov2003/bitree2.htm