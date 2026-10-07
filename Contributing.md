## Contributing

### Contributing to the documentation
If you would like to enhance the documentation with your personal experiences, then please feel free to contribute to this wiki or to the [discussions](https://github.com/leihs/leihs/discussions), e.g.:
* reports and tips on installing leihs
* reports and tips on upgrading leihs
* other reports and tips

### Writing new features, contributing source code

Please follow these guidelines so that your contribution can be integrated as easily as possible:

* Look through the [Issue list](https://github.com/leihs/leihs/issues) before you implement something, to make sure no one else is working on a similar feature.
* Create a fork of the leihs project.
* Base your changes off the `master` branch.
* Make your changes in your own fork of leihs.
* Write tests for your work and ensure they pass. See the READMEs of the respective submodule repos for some hints on how to do that.
* Flatten your changes into one single commit. Push to your own fork.
* Submit a pull request.
* If our review approves it and if it applies cleanly, we'll run the whole test suite on our CI and in case all is green, merge it as soon as we can.

If you have any trouble, do not hesitate to ask in the [discussions](https://github.com/leihs/leihs/discussions) and we'll try to help you.

### General prerequisites for merging

Your code:

* Must not break any existing tests (checked by us on our CI server)
* Must satisfy our coding guidelines (checked by us on our CI server)
* Must be covered by new tests if it introduces new functionality

### Technical documentation

Technical notes (e.g. on the architecture and business logic) are found in the [documentation submodule](https://github.com/leihs/leihs_documentation/tree/master). The READMEs of the respective submodules describe how to set up, run and test them.

Some of our scenarios are specified in `.feature` files written in a human-readable syntax (Gherkin), mainly in the `legacy` and `integration-tests` submodules. They are run as tests in our continuous integration setup. See also [Feature tests](Feature-Tests).

### Contributing translations

You can translate leihs into your language quite easily! See the [Translation-Guide](Translation-Guide) for the available languages and instructions on how to create a translation.

### Sponsoring the development of features

You're not a programmer? No problem, your organization can sponsor a development company to create the features you need. Just look for a company that creates and maintains Clojure/ClojureScript, React and Ruby on Rails web applications, or contact [functional.swiss](https://functional.swiss) (see [Support](Support)). Any of them should be able to help you. Make sure to point the company at this guide so that they know how to bring their changes back into the project.