# Frequently Asked Questions

## Table Of Contents
Click on one of the items to scroll to the described section.

1. [Do usergroups in Shopware 6 work similar to Shopware 5?](#do-usergroups-in-shopware-6-work-similar-to-shopware-5)

#### Do usergroups in Shopware 6 work similar to Shopware 5?

Yes, in Shopware 6, "usergroups" are called "Customer Groups".

> *[Shopware 6 documentation](https://docs.shopware.com/en/shopware-6-en/settings/customergroups)*  
> Via the customer groups you have the possibility to define whether the prices in the shop are displayed net or gross.

**Example:**

* Configured customer groups (*Settings > Customer Groups*):
![image](https://user-images.githubusercontent.com/20555112/98545862-66332a00-2296-11eb-8b8a-05e6eab7f781.png)


* In the export, the `<usergroups>` element contains all Customer Groups (hashed), and the `<prices>` element contains all calculated prices for the relevant Customer Group.

![image](https://user-images.githubusercontent.com/20555112/98535853-17ca5f00-2287-11eb-9ca7-c872f8470629.png)  

![image](https://user-images.githubusercontent.com/20555112/98536765-9f649d80-2288-11eb-8320-219bfa26d2c0.png)