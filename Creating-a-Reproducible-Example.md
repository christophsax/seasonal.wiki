*This is a stripped-down and slighly altered version of [a
post](https://robjhyndman.com/hyndsight/minimal-reproducible-examples/) by Rob
Hyndman.*

A Minimal Reproducible Example is intended to reproduce an error using the
smallest amount of code. It saves package developers time in wading through
messy code that is not relevant to the apparent bug.

It should consist of **a single piece of R code** file that can be run without
error. It should contain the following two sections:

- Packages to be loaded, including `library(seasonal)`.
- The shortest amount of code that reproduces the problem.

Try to use one of the built-in datasets if possible, **`AirPassengers` works
great**.

But if you need to include your own data, then **use `dput()`** so the data can
be included as part of the same text file. For example, if you have a time
series `y`, it can be included in your code by running `dput(y)`, copying the
output, and then in the text file type `y <-` then paste.

**A Minimal Reproducible Example should be copyable to the R console and work
out of the box.** The best way to ensure it is reproducible is to use the
[*reprex*](http://reprex.tidyverse.org) package, but I do not insist on it.

Generally, I prefer resolving issues via 
[GitHub](https://github.com/christophsax/seasonal/issues), because it 
simplifies tracking
and allows other people to benefit from the discussion. If you really need to
send me an email, e.g., because your data is confidential, please copy and paste
your single piece of R code into the email text.

A more detailed discussion on reproducibility can be found [here](https://stackoverflow.com/questions/5963269/how-to-make-a-great-r-reproducible-example).