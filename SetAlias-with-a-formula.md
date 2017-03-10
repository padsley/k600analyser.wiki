Maybe all of you already know about this but I found it out yesterday and I tough that it is quite useful.
If you want to set an alias by using a formula with parameters defined in your code without writing them explicitly in the alias you can you use this command line:

DATA->SetAlias("X1new",Form("X1_Y1new-(%g+(%g*(tof-%g)+(%g*pow(tof-%g,2))))",b0,b1,tofmean,b2,tofmean));

(the %g should be set accordingly to the type of parameters that need to be used).
Have fun ;)
Luna
