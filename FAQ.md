# Frequently Asked Questions

## Table Of Contents
Click on one of the items to scroll to the described section.

1. General
   1. [What do I have to consider when I update my plugin?](#what-do-i-have-to-consider-when-i-update-my-plugin)
1. Plugin internals
   1. [Do usergroups in Shopware 6 work similar to Shopware 5?](#do-usergroups-in-shopware-6-work-similar-to-shopware-5)

## General

### What do I have to consider when I update my plugin?

#### Patch & Minor updates

When upgrading your plugin to a patch version, e.g. **x.x.1** to **x.x.4**, or upgrading your plugin to a minor version, e.g. **x.1.x** to **x.4.x**, a plugin can **always be updated without any manual changes**. After an upgrade configurations will persist and the plugin will work as before.

*In case you experience any issues after the update, please let us know immediately (via E-Mail support@findologic.com).*

#### Major updates

When upgrading your plugin to a major version, e.g. **1.x.x** to **2.x.x**, you usually do not need any additional changes and an upgrade should work, without causing any issues. We still suggest checking the [Release Changelogs](https://github.com/findologic/plugin-shopware-6/releases) and the `UPGRADE-x.x.md` files in [our repository](https://github.com/findologic/plugin-shopware-6), in case **manual changes may be required**. 

In case you have an **Extension Plugin** installed, extension code **may break** after a major update. To make the update as easy as possible, please check the `UPGRADE-x.x.md` in [our repository](https://github.com/findologic/plugin-shopware-6), to see which parts of the plugin have been changed.

## Plugin internals

### Do usergroups in Shopware 6 work similar to Shopware 5?

Yes, in Shopware 6, "usergroups" are called "Customer Groups".

> *[Shopware 6 documentation](https://docs.shopware.com/en/shopware-6-en/settings/customergroups)*  
> Via the customer groups you have the possibility to define whether the prices in the shop are displayed net or gross.

**Example:**

* Configured customer groups (*Settings > Customer Groups*):
![image](https://user-images.githubusercontent.com/20555112/98545862-66332a00-2296-11eb-8b8a-05e6eab7f781.png)


* In the export, the `<usergroups>` element contains all Customer Groups (hashed), and the `<prices>` element contains all calculated prices for the relevant Customer Group.

![image](https://user-images.githubusercontent.com/20555112/98535853-17ca5f00-2287-11eb-9ca7-c872f8470629.png)  

![image](https://user-images.githubusercontent.com/20555112/98536765-9f649d80-2288-11eb-8320-219bfa26d2c0.png)

* In case of an API integration, the plugin will automatically detect the customers' Customer Group and will send it to Findologic via the `usergrouphash` request query parameter.