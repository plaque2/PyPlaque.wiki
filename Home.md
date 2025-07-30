Welcome to the PyPlaque wiki!

Here we provide links to our 4 main modules that have under them relevant classes and subsequent methods and functions.
The modules are the following:

1. The [*Experiment* module](https://github.com/plaque2/PyPlaque/wiki/PyPlaque_experiment) which can be viewed as a logical container for several Petri dishes or multi-titre plates united by a similar experimental purpose. For example, an Experiment could be a virus titre determination performed in three biological replicas, which would combine three dishes into one OOP object.

2. The [*Specimen* module](https://github.com/plaque2/PyPlaque/wiki/PyPlaque_specimen) in continuation of the above example could constitute an individual dish or biological replicate. 

3. Following the same example, the [*Phenotype* module](https://github.com/plaque2/PyPlaque/wiki/PyPlaque_phenotypes) encompasses, what one may expect to find within this dish, i.e. several plaques - Phenotypes in our abstraction. 

4. And lastly, the [*View* module](https://github.com/plaque2/PyPlaque/wiki/PyPlaque_view) which in our design aims to contain any kind of OOP class aimed for analysis or visualisation obtained from the classes in the three modules mentioned above. The choice of the class to be used in order to construct a specific *View* defines the granularity of the results. For e.g., if the *View* is constructed for the granularity of the *Phenotype*, it would contain measurements of an individual plaque. Whereas if a *View* is constructed for the entire *Experiment* it would contain average measurements of plaques in this experiment. Once the classes are instantiated, this information is stored as nested dictionaries. 