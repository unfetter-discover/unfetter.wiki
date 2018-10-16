The Unfetter repo for the Unfetter Discover GitHub organization houses the main control software to stand up and run Unfetter Discover.  Unfetter Discover is built using Docker Containers to logically break apart the code, and uses REST services between those containers.

Check out the [User Guide](https://github.com/unfetter-discover/unfetter/wiki/User-Guide) and the [Unfetter Website](http://www.unfetter.io)

# Deploying Unfetter Discover
We switched to Ansible because it gives us more flexibility in configuring and customizing Unfetter.  You can read about it on the [Ansible Page](https://github.com/unfetter-discover/unfetter/wiki/Ansible-In-Unfetter)

# Upgrading
Upgrading from one version to another has been made easier after we moved to ansible. You can read about it in our [Upgrade Page](https://github.com/unfetter-discover/unfetter/wiki/Upgrading-Unfetter)

# Running Unfetter Discover for developers
If you are a developer this page on [Unfetter for Developers](https://github.com/unfetter-discover/unfetter/wiki/Developers-Page) lays out how we do development and might help you setup your IDE the way we do.

# Testing Unfetter Discover
Unfetter Discover is building out Unit tests as described in our [Testing Process](https://github.com/unfetter-discover/unfetter/wiki/Testing-Process).  We are exploring the use of Jenkins for integration testing.  More to come soon.

# Customizing the Deployment
There are a number of items you can configure in the deployment:
* You can setup [Email Alerting](https://github.com/unfetter-discover/unfetter/wiki/Email-Alerting).
* Since our backend uses [STIX 2.0](https://oasis-open.github.io/cti-documentation/stix/intro), we have [TAXII 2.0](https://oasis-open.github.io/cti-documentation/taxii/intro) Servers and Clients that can be setup to exchange STIX Data.  [TAXII Integration](https://github.com/unfetter-discover/unfetter/wiki/TAXII-Integration) pages will help you do that.


