## Develop Your Own Backend

### Step1 - Project Creation

The first step before starting to implement your own backend connector is to clone the NeoEMF repository:

    git clone -b master --single-branch  https://github.com/atlanmod/NeoEMF.git

Warning: we recommand to use the command above instead of the classical `git clone`, because developement and `gh-pages` branches are heavy and not required.

Once your local repository has been clones you can create a local branch that will be used later to submit a pull request:

    git checkout -b my_backend

Now you have everything setup to start implementing your own backend connector!

### Step2 - A little bit of Maven



### Step1 - A new URI Scheme

Every database used in NeoEMF is associated to a dedicated URI scheme. This allows the framework to understand from a given Resource URI which connector should be used to access the model. For example, if the provided URI is `neo-blueprints:/path/to/my/resource/resource.graphdb` the framework parses the scheme `neo-blueprints` and associate the provided folder `resource.graphdb` to the Blueprints backend.

Note that NeoEMF URI schemes are prefixed with `neo` to avoid clashes.

Warning: Make sure the URI scheme you defined for your own backend implementation doesn't override an existing one!



### Step2 - Persistence Backend and PersistenceBackend Factory

### Step3 - Low level data store

### Step4 - Test

### Step5 - Pull request!
