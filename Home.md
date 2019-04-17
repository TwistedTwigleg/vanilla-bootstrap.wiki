<sup>Things that shouldn't be in the readme can be migrated to this page, or sub-pages here.</sup>

### Getting started

For localhost development and testing the best place to start is to install [XAMPP](https://www.apachefriends.org/) for your respective platform. You will also need [Node.js](https://nodejs.org/).

Then set up a new SQL database and a user for it with the appropriate permissions. Then install vanilla configured to use the database and the corresponding user.

Remember to make sure the Stub Content plugin is activated(it's bundled with vanilla) so you have some starting content on your localhost forum. At this point is also a good time to get the customized plugins from [their repository](/TwistedTwigleg/godot-forums-vanilla-plugins). With that out of the way, git-clone this project/repository into a folder named `bootstrap` placed within the vanilla installations themes folder.

Follow the theme install & build instructions found in the [README](/TwistedTwigleg/vanilla-bootstrap/blob/master/README.md#development).

Finally in your web browser navigate to the localhosted forums dashboard in your browser and under `settings`>`Themes` enable the bootstrap theme.

### Additional Resources
* The theme uses [LESS](http://lesscss.org/usage/) for preprocessing.
* and obviously it is built upon [Bootstrap](https://getbootstrap.com/).
* [Vanilla](https://docs.vanillaforums.com/developer/) is built upon their own [Garden Framework](https://github.com/vanilla/garden)
    * and makes use of [Smarty](https://www.smarty.net/documentation) as it's template engine.
        * There is an [extension](https://marketplace.visualstudio.com/items?itemName=imperez.smarty) for [Visual Studio Code](https://code.visualstudio.com/).
* We have a [separate repository for Vanilla plugins here](/TwistedTwigleg/godot-forums-vanilla-plugins).
    * You can find the code used for the Discord embed [here](https://gist.github.com/TwistedTwigleg/697892da0dfab96da88cf0519fce281f). <sup>This is meant to be used in a [custom pocket](https://docs.vanillaforums.com/help/addons/pockets/).</sup>