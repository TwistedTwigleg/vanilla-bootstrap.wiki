<sup>Things that shouldn't be in the readme can be migrated to this page, or sub-pages here.</sup>

### Getting started

For localhost development and testing the best place to start is to install [XAMPP](https://www.apachefriends.org/) for your respective platform. You will also need [Node.js](https://nodejs.org/).

After installing XAMPP navigate to the phpMyAdmin page, you should find it by entering `localhost/phpmyadmin/`(assuming default installation) into the browser address bar. From there you must set up a new SQL database and a user for it with the appropriate permissions.

Create a folder for the vanilla forum within the htdocs folder of your XAMPP install. Now [download vanilla](https://github.com/vanilla/vanilla/releases) and copy the contents of `vanilla-version.number.here` archive/folder into that folder. Then install vanilla by navigating to `localhost/folder-you-created/` within your web browser and configure it to use the database and the corresponding user you created in phpMyAdmin.

> _Remember to make sure the Stub Content plugin is activated(it's bundled with vanilla) so you have some starting content on your localhost forum. You can see the plugins states by navigate to the localhosted forums dashboard at `localhost/your-vanilla-install/dashboard/settings/home` in your browser and under `settings`>`Plugins` enable it if necessary. It should be on by default though._

> _At this point is also a good time to get the customized plugins from [their repository](/TwistedTwigleg/godot-forums-vanilla-plugins) and install them into the vanilla installations plugins folder. Again in your web browser navigate to the dashboard in your browser if you aren't there already and under `settings`>`Plugins` enable the respective plugins._

With that out of the way, git-clone this project/repository into a folder named `bootstrap` placed within the vanilla installations themes folder.

Follow the theme install & build instructions found in the [README](/TwistedTwigleg/vanilla-bootstrap/blob/master/README.md#development).

Finally in your web browser navigate to the localhosted forums dashboard in your browser and under `settings`>`Themes` enable the bootstrap theme.

### Additional Resources
* The theme uses [LESS](http://lesscss.org/usage/) for preprocessing
* and obviously it is built upon [Bootstrap](https://getbootstrap.com/).
* [Vanilla](https://docs.vanillaforums.com/developer/) is built upon their own [Garden Framework](https://github.com/vanilla/garden)
    * and makes use of [Smarty](https://www.smarty.net/documentation) as it's template engine.
        * There is an [extension](https://marketplace.visualstudio.com/items?itemName=imperez.smarty) for [Visual Studio Code](https://code.visualstudio.com/).
* We have a [separate repository for Vanilla plugins here](/TwistedTwigleg/godot-forums-vanilla-plugins).
    * You can find the code used for the Discord embed [here](https://gist.github.com/TwistedTwigleg/697892da0dfab96da88cf0519fce281f). <sup>This is meant to be used in a [custom pocket](https://docs.vanillaforums.com/help/addons/pockets/).</sup>