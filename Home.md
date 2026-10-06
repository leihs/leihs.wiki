# leihs -- the equipment booking and inventory management system

leihs is a system with which universities or other organizations can **manage, book, lend and procure their equipment (and software)**. People can place reservations/bookings on items and then pick them up at e.g. a reservation desk. The system keeps track of who has which items and gives equipment managers time to worry about other things. Besides, the leihs system features a module for budgeting procurements and supporting the procurement process of existing and new equipment.

# <a href="https://demo.leihs.zhdk.ch" target="_blank">Live demo</a>

You can try out a live installation of leihs (the address is below). It's always pointing to the latest stable release. If the demo happens to be down, please [create an issue](https://github.com/leihs/leihs/issues).

Demo data is deleted and reset every 24 hours. It may also be deleted at any time during the day as deployment to the demo server is part of our continuous testing / deployment workflow.

Below are the login details you can use. For the description of the roles see [Roles](Roles).

### Normal User
* **Username**: lynn.steuber@strosin.co.uk
* **Password**: password

### Entitlement Group Manager
* **Username**: ruben@rempellueilwitz.biz
* **Password**: password

### Lending Manager
* **Username**: brooke.weinat@baileydaniel.com
* **Password**: password

### Inventory Manager
* **Username**: dewayne@goyettestroman.com
* **Password**: password

### Procurement Admin User
* **Username**: ava_luettgen@treutelkoepp.com
* **Password**: password

### Admin User
* **Username**: admin
* **Password**: password

The demo installation is located at https://demo.leihs.zhdk.ch.

# Documentation

* Concepts: [Roles](Roles), [Delegations](Delegations), [Availability](Availability), [Borrow: basket and timeout](Borrow:-basket-and-timeout), [Fields](Fields), [Composite field type](Composite-field-type)
* Operation: [Deployment](Deployment), [Upgrades](Upgrades), [Reverse proxy](Reverse-Proxy), [Authentication](authentication), [External authentication](external_authentication), [Email via Microsoft 365](Email-Microsoft-365), [Languages](Languages), [Admin API](Admin-API)
* Development: [Contributing](Contributing), [Feature tests](Feature-Tests), [Translation guide](Translation-Guide), [Technical documentation](Documentation)
* [Support](Support)

# Features
Please read the manual (german only) https://github.com/leihs/manual/wiki

# Release Notes
The release notes are published at https://github.com/leihs/leihs/releases.

# Installation
See [Deployment](Deployment) and [Upgrades](Upgrades).
The [leihs-instance](https://github.com/leihs/leihs-instance) repository is an example of how to set up a leihs instance, and the [leihs-deploy project](https://github.com/leihs/leihs_deploy) provides documentation on deploying leihs.

# Browsers

Firefox, Chrome and Safari are the only supported browsers.

# Support

If you are having troubles with the deployment, setting up the development environment or encounter bugs, please first take a look at our [existing issue list](https://github.com/leihs/leihs/issues). See also [Support](Support). If you can't find an answer to your problem or question, then kindly make a new issue. We will occasionally take a look at it, while we don't guarantee any particular response.

In case of our inability to support you, we encourage you or your organisation to find a suitable partner to support you. We at ZHdK do not feel obliged in any way to offer any kind of support.


# References (Who uses leihs?)

leihs is in use at several universities and organizations:

 * [Zürich University of the Arts (ZHdK)](https://www.zhdk.ch), Zürich, Switzerland
 * [Bern University of the Arts (BUA/HKB)](https://hkb.bfh.ch), Bern, Switzerland
 * [Berliner Technische Kunsthochschule (btk)](https://www.btk-fh.de/), Berlin, Germany
 * [University of Applied Sciences HTW Chur](https://www.fh-htwchur.ch), Switzerland
 * [Lucerne University of Applied Sciences and Arts](https://www.hslu.ch), Switzerland
 * [University of Applied Sciences and Arts Northwestern Switzerland](https://www.fhnw.ch), Switzerland
 * University of Brighton, United Kingdom
 * University of Worcester, United Kingdom. 3 instances of leihs
 * [Middle Tennessee State University](https://www.mtsu.edu), Tennessee, USA
 * Fachhochschule Vorarlberg, Austria
 * [Konstfack Stockholm](https://www.konstfack.se), Sweden
 * [School of Business and Engineering Vaud HEIG-VD](https://heig-vd.ch), Yverdon-les-Bains, Switzerland
 * [Fachhochschule Kärnten](https://www.fh-kaernten.at/), Austria
 * [Staatliche Hochschule für Musik Trossingen](https://www.mh-trossingen.de), Trossingen, Germany
 * [Bauhaus-Universität Weimar](https://www.uni-weimar.de), Germany
 * [Osnabrück University](https://www.uni-osnabrueck.de/en/home/), Germany
 * [Hochschule Merseburg](https://www.hs-merseburg.de), Germany
 * [Hochschule Mainz](https://www.hs-mainz.de/), Germany
 * [eikon - Berufsfachschule für Gestaltung](https://eikon.ch/berufsfachschule-fur-gestaltung/), Switzerland

 * Please create an issue if you would like to be listed here.

# Sponsors & Support
We would like to thank the financial supporters of our open source project – your contributions help us develop, maintain, and improve the software. Financial support is very welcome and greatly appreciated. For inquiries regarding sponsorship or funding, please contact info.admin@zhdk.ch.

Thank you:
 * [Lucerne University of Applied Sciences and Arts](https://www.hslu.ch), Switzerland
 * [University of Applied Sciences and Arts Northwestern Switzerland](https://www.fhnw.ch), Switzerland


# Versioning

We subscribe to the [Semantic Versioning](https://semver.org/) approach.

# License

leihs is [Free Software](https://www.gnu.org/philosophy/free-sw.html), licensed under the [GNU General Public License (GPL) version 3.0](https://www.gnu.org/licenses/gpl-3.0.txt).