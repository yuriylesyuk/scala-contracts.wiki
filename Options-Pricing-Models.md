The Scala Contracts project is a set of components, that implements ideas expressed in Peyton-Jones-Eber's papers to the point that it lets
a student of a typical Financial Engineering course to experiment with contract definitions (i.e., define and interpret them).

As a demonstration of the approach let's implement two term-structure lattice pricing models.

To make it more useful for a potential reader who would like to study the theory of the lattice models themselves, let's follow the contents of two popular articles on the subject.

## American Type Employee Stock Options by Anthony R. Banks

The firs one is "The binomial lattice option-pricing model for valuing American type
employee stock options" bu Anthony R. Banks, 2005. See: <http://www.bvresources.com/pdfs/WB081513/BVU%200805.pdf>, <http://www.bvresources.com/pdfs/WB081513/BVU%200805.pdf>.

The [EmployeeStockOptionsModel.scala](https://github.com/channingwalton/scala-contracts/blob/master/src/main/scala/org/casualmiracles/finance/models/EmployeeStockOptionsModel.scala) and [EmployeeStockOptionsSuite.scala](https://github.com/channingwalton/scala-contracts/blob/master/src/test/scala/org/casualmiracles/finance/models/EmployeeStockOptionsSuite.scala) classes implement 
contents of these articles using scala-contracts engine.

##Term Structure Lattice Models by Martin Haugh

A the same time, Martin Haugh's lecture provides slightly but different set of examples.  

http://www.columbia.edu/~mh2078/LatticeModelsFE1.pdf

This one is implemented in [LatticeModelsFE1Model.scala](https://github.com/channingwalton/scala-contracts/blob/master/src/main/scala/org/casualmiracles/finance/models/LatticeModelsFE1Model.scala) and tested in [LatticeModelsFE1Suite.scala](https://github.com/channingwalton/scala-contracts/blob/master/src/test/scala/org/casualmiracles/finance/models/LatticeModelsFE1Suite.scala) classes.



**Appendix.** Rather boring output of the tracing facility. The DSL interpreter outputs salient interim input/output parameters of the processed statements. This output makes it is easier to follow existing calculations, as well as debug contracts.

```
(0,In:evalC(model,USD)
(0,Interest Rate Model)
0:   6.000
1:   5.400   7.500
2:   4.860   6.750   9.375
3:   4.374   6.075   8.438  11.719
4:   3.937   5.468   7.594  10.547  14.648
5:   3.543   4.921   6.834   9.492  13.184  18.311
6:   3.189   4.429   6.151   8.543  11.865  16.479  22.888

(0,p: 0.0)
(0,(U, D) : ($model.up, $model.down))
Stock lattice:
	(1,In:Upto(o,c) => comp(k,evalO(o), eval(c)))
		(2,eval0)
		0: true
		1: false false
		2: false false false
		3: false false false false
		4: false false false false false
		5: false false false false false false
		6: false false false false false false false

		(2,In:Scale(o, c) => evalO(o) %* eval(c))
			(3,eval0)
			0: 100.000
			1: 100.000 100.000
			2: 100.000 100.000 100.000
			3: 100.000 100.000 100.000 100.000
			4: 100.000 100.000 100.000 100.000 100.000
			5: 100.000 100.000 100.000 100.000 100.000 100.000
			6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

			(3,In:One(k2) => model.exch(k)(k2))
			(3,Out:One(k2) => model.exch(k)(k2))
			0:   1.000
			1:   1.000   1.000
			2:   1.000   1.000   1.000
			3:   1.000   1.000   1.000   1.000
			4:   1.000   1.000   1.000   1.000   1.000
			5:   1.000   1.000   1.000   1.000   1.000   1.000
			6:   1.000   1.000   1.000   1.000   1.000   1.000   1.000

		(2,OutScale(o, c) => evalO(o) %* eval(c))
		0: 100.000
		1: 100.000 100.000
		2: 100.000 100.000 100.000
		3: 100.000 100.000 100.000 100.000
		4: 100.000 100.000 100.000 100.000 100.000
		5: 100.000 100.000 100.000 100.000 100.000 100.000
		6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

	(1,Out:Upto(o,c) => comp(k,evalO(o), eval(c)))
	0: 100.000
	1:  89.420 111.830
	2:  79.959  99.998 125.059
	3:  71.500  89.419 111.828 139.854
	4:  63.935  79.958  99.997 125.057 156.399
	5:  57.171  71.499  89.417 111.826 139.852 174.901
	6:  51.122  63.934  79.957  99.995 125.055 156.396 195.591

0: 100.000
1:  89.420 111.830
2:  79.959  99.998 125.059
3:  71.500  89.419 111.828 139.854
4:  63.935  79.958  99.997 125.057 156.399
5:  57.171  71.499  89.417 111.826 139.852 174.901
6:  51.122  63.934  79.957  99.995 125.055 156.396 195.591
7:  45.713  57.170  71.497  89.416 111.825 139.850 174.898 218.730
8:  40.877  51.121  63.933  79.955  99.994 125.053 156.394 195.588 244.606
9:  36.552  45.713  57.169  71.496  89.414 111.823 139.847 174.895 218.726 273.543

European Call:
	(1,In:When(o,c) => disc(k,evalO(o), eval(c)))
		(2,eval0)
		0: false
		1: false false
		2: false false false
		3: false false false false
		4: false false false false false
		5: true true true true true true
		6: false false false false false false false

		(2,In:Or(c1,c2) => max(eval(c1), eval(c2)))
			(3,In:And(c1,c2) => eval(c1) %+ eval(c2))
				(4,In:Upto(o,c) => comp(k,evalO(o), eval(c)))
					(5,eval0)
					0: true
					1: false false
					2: false false false
					3: false false false false
					4: false false false false false
					5: false false false false false false
					6: false false false false false false false

					(5,In:Scale(o, c) => evalO(o) %* eval(c))
						(6,eval0)
						0: 100.000
						1: 100.000 100.000
						2: 100.000 100.000 100.000
						3: 100.000 100.000 100.000 100.000
						4: 100.000 100.000 100.000 100.000 100.000
						5: 100.000 100.000 100.000 100.000 100.000 100.000
						6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

						(6,In:One(k2) => model.exch(k)(k2))
						(6,Out:One(k2) => model.exch(k)(k2))
						0:   1.000
						1:   1.000   1.000
						2:   1.000   1.000   1.000
						3:   1.000   1.000   1.000   1.000
						4:   1.000   1.000   1.000   1.000   1.000
						5:   1.000   1.000   1.000   1.000   1.000   1.000
						6:   1.000   1.000   1.000   1.000   1.000   1.000   1.000

					(5,OutScale(o, c) => evalO(o) %* eval(c))
					0: 100.000
					1: 100.000 100.000
					2: 100.000 100.000 100.000
					3: 100.000 100.000 100.000 100.000
					4: 100.000 100.000 100.000 100.000 100.000
					5: 100.000 100.000 100.000 100.000 100.000 100.000
					6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

				(4,Out:Upto(o,c) => comp(k,evalO(o), eval(c)))
				0: 100.000
				1:  89.420 111.830
				2:  79.959  99.998 125.059
				3:  71.500  89.419 111.828 139.854
				4:  63.935  79.958  99.997 125.057 156.399
				5:  57.171  71.499  89.417 111.826 139.852 174.901
				6:  51.122  63.934  79.957  99.995 125.055 156.396 195.591

				(4,In:Give(o, c) => bigK(-1.0) %* eval(level+1, c))
					(5,In:Scale(o, c) => evalO(o) %* eval(c))
						(6,eval0)
						0: 100.000
						1: 100.000 100.000
						2: 100.000 100.000 100.000
						3: 100.000 100.000 100.000 100.000
						4: 100.000 100.000 100.000 100.000 100.000
						5: 100.000 100.000 100.000 100.000 100.000 100.000
						6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

						(6,In:One(k2) => model.exch(k)(k2))
						(6,Out:One(k2) => model.exch(k)(k2))
						0:   1.000
						1:   1.000   1.000
						2:   1.000   1.000   1.000
						3:   1.000   1.000   1.000   1.000
						4:   1.000   1.000   1.000   1.000   1.000
						5:   1.000   1.000   1.000   1.000   1.000   1.000
						6:   1.000   1.000   1.000   1.000   1.000   1.000   1.000

					(5,OutScale(o, c) => evalO(o) %* eval(c))
					0: 100.000
					1: 100.000 100.000
					2: 100.000 100.000 100.000
					3: 100.000 100.000 100.000 100.000
					4: 100.000 100.000 100.000 100.000 100.000
					5: 100.000 100.000 100.000 100.000 100.000 100.000
					6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

				(4,OutGive(o, c) => bigK(-1.0) %* eval(level+1, c))
				0: -100.000
				1: -100.000 -100.000
				2: -100.000 -100.000 -100.000
				3: -100.000 -100.000 -100.000 -100.000
				4: -100.000 -100.000 -100.000 -100.000 -100.000
				5: -100.000 -100.000 -100.000 -100.000 -100.000 -100.000
				6: -100.000 -100.000 -100.000 -100.000 -100.000 -100.000 -100.000

			(3,Out:And(c1,c2) => eval(c1) %+ eval(c2))
			0:   0.000
			1: -10.580  11.830
			2: -20.041  -0.002  25.059
			3: -28.500 -10.581  11.828  39.854
			4: -36.065 -20.042  -0.003  25.057  56.399
			5: -42.829 -28.501 -10.583  11.826  39.852  74.901
			6: -48.878 -36.066 -20.043  -0.005  25.055  56.396  95.591

			(3,In:Zero: bigK(0))
			(3,Out: Zero: bigK(0))
			0:   0.000
			1:   0.000   0.000
			2:   0.000   0.000   0.000
			3:   0.000   0.000   0.000   0.000
			4:   0.000   0.000   0.000   0.000   0.000
			5:   0.000   0.000   0.000   0.000   0.000   0.000
			6:   0.000   0.000   0.000   0.000   0.000   0.000   0.000

		(2,Out:Or(c1,c2) => max(eval(c1), eval(c2)))
		0:   0.000
		1:   0.000  11.830
		2:   0.000   0.000  25.059
		3:   0.000   0.000  11.828  39.854
		4:   0.000   0.000   0.000  25.057  56.399
		5:   0.000   0.000   0.000  11.826  39.852  74.901
		6:   0.000   0.000   0.000   0.000  25.055  56.396  95.591

	(1,Out:When(o,c) => disc(k,evalO(o), eval(c)))
	0:  12.794
	1:   5.767  19.610
	2:   1.585   9.787  29.170
	3:   0.000   3.098  16.228  41.832
	4:   0.000   0.000   6.053  26.052  57.393
	5:   0.000   0.000   0.000  11.826  39.852  74.901

--------------------
(0,In:evalC(model,USD)
(0,Interest Rate Model)
0:   6.000
1:   5.400   7.500
2:   4.860   6.750   9.375
3:   4.374   6.075   8.438  11.719
4:   3.937   5.468   7.594  10.547  14.648
5:   3.543   4.921   6.834   9.492  13.184  18.311
6:   3.189   4.429   6.151   8.543  11.865  16.479  22.888

(0,p: 0.0)
(0,(U, D) : ($model.up, $model.down))
American Call:
	(1,In:Anytime(o,c) => snell(k, evalO(o), eval(c)))
		(2,eval0)
		0: false
		1: false false
		2: false false false
		3: false false false false
		4: false false false false false
		5: true true true true true true
		6: false false false false false false false

		(2,In:Or(c1,c2) => max(eval(c1), eval(c2)))
			(3,In:And(c1,c2) => eval(c1) %+ eval(c2))
				(4,In:Upto(o,c) => comp(k,evalO(o), eval(c)))
					(5,eval0)
					0: true
					1: false false
					2: false false false
					3: false false false false
					4: false false false false false
					5: false false false false false false
					6: false false false false false false false

					(5,In:Scale(o, c) => evalO(o) %* eval(c))
						(6,eval0)
						0: 100.000
						1: 100.000 100.000
						2: 100.000 100.000 100.000
						3: 100.000 100.000 100.000 100.000
						4: 100.000 100.000 100.000 100.000 100.000
						5: 100.000 100.000 100.000 100.000 100.000 100.000
						6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

						(6,In:One(k2) => model.exch(k)(k2))
						(6,Out:One(k2) => model.exch(k)(k2))
						0:   1.000
						1:   1.000   1.000
						2:   1.000   1.000   1.000
						3:   1.000   1.000   1.000   1.000
						4:   1.000   1.000   1.000   1.000   1.000
						5:   1.000   1.000   1.000   1.000   1.000   1.000
						6:   1.000   1.000   1.000   1.000   1.000   1.000   1.000

					(5,OutScale(o, c) => evalO(o) %* eval(c))
					0: 100.000
					1: 100.000 100.000
					2: 100.000 100.000 100.000
					3: 100.000 100.000 100.000 100.000
					4: 100.000 100.000 100.000 100.000 100.000
					5: 100.000 100.000 100.000 100.000 100.000 100.000
					6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

				(4,Out:Upto(o,c) => comp(k,evalO(o), eval(c)))
				0: 100.000
				1:  89.420 111.830
				2:  79.959  99.998 125.059
				3:  71.500  89.419 111.828 139.854
				4:  63.935  79.958  99.997 125.057 156.399
				5:  57.171  71.499  89.417 111.826 139.852 174.901
				6:  51.122  63.934  79.957  99.995 125.055 156.396 195.591

				(4,In:Give(o, c) => bigK(-1.0) %* eval(level+1, c))
					(5,In:Scale(o, c) => evalO(o) %* eval(c))
						(6,eval0)
						0: 100.000
						1: 100.000 100.000
						2: 100.000 100.000 100.000
						3: 100.000 100.000 100.000 100.000
						4: 100.000 100.000 100.000 100.000 100.000
						5: 100.000 100.000 100.000 100.000 100.000 100.000
						6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

						(6,In:One(k2) => model.exch(k)(k2))
						(6,Out:One(k2) => model.exch(k)(k2))
						0:   1.000
						1:   1.000   1.000
						2:   1.000   1.000   1.000
						3:   1.000   1.000   1.000   1.000
						4:   1.000   1.000   1.000   1.000   1.000
						5:   1.000   1.000   1.000   1.000   1.000   1.000
						6:   1.000   1.000   1.000   1.000   1.000   1.000   1.000

					(5,OutScale(o, c) => evalO(o) %* eval(c))
					0: 100.000
					1: 100.000 100.000
					2: 100.000 100.000 100.000
					3: 100.000 100.000 100.000 100.000
					4: 100.000 100.000 100.000 100.000 100.000
					5: 100.000 100.000 100.000 100.000 100.000 100.000
					6: 100.000 100.000 100.000 100.000 100.000 100.000 100.000

				(4,OutGive(o, c) => bigK(-1.0) %* eval(level+1, c))
				0: -100.000
				1: -100.000 -100.000
				2: -100.000 -100.000 -100.000
				3: -100.000 -100.000 -100.000 -100.000
				4: -100.000 -100.000 -100.000 -100.000 -100.000
				5: -100.000 -100.000 -100.000 -100.000 -100.000 -100.000
				6: -100.000 -100.000 -100.000 -100.000 -100.000 -100.000 -100.000

			(3,Out:And(c1,c2) => eval(c1) %+ eval(c2))
			0:   0.000
			1: -10.580  11.830
			2: -20.041  -0.002  25.059
			3: -28.500 -10.581  11.828  39.854
			4: -36.065 -20.042  -0.003  25.057  56.399
			5: -42.829 -28.501 -10.583  11.826  39.852  74.901
			6: -48.878 -36.066 -20.043  -0.005  25.055  56.396  95.591

			(3,In:Zero: bigK(0))
			(3,Out: Zero: bigK(0))
			0:   0.000
			1:   0.000   0.000
			2:   0.000   0.000   0.000
			3:   0.000   0.000   0.000   0.000
			4:   0.000   0.000   0.000   0.000   0.000
			5:   0.000   0.000   0.000   0.000   0.000   0.000
			6:   0.000   0.000   0.000   0.000   0.000   0.000   0.000

		(2,Out:Or(c1,c2) => max(eval(c1), eval(c2)))
		0:   0.000
		1:   0.000  11.830
		2:   0.000   0.000  25.059
		3:   0.000   0.000  11.828  39.854
		4:   0.000   0.000   0.000  25.057  56.399
		5:   0.000   0.000   0.000  11.826  39.852  74.901
		6:   0.000   0.000   0.000   0.000  25.055  56.396  95.591

	(1,Out:Anytime(o,c) => snell(k, evalO(o), eval(c)))
	0:  10.499
	1:   4.675  17.003
	2:   1.277   8.439  26.598
	3:   0.000   2.682  14.827  39.854
	4:   0.000   0.000   5.632  25.057  56.399
	5:   0.000   0.000   0.000  11.826  39.852  74.901
```
--------------------

