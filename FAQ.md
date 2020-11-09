# Frequently Asked Questions

## Table Of Contents
Click on one of the items to scroll to the described section.

1. [Do usergroups in Shopware 6 work similar to Shopware 5?](#do-usergroups-in-shopware-6-work-similar-to-shopware-5)

#### Do usergroups in Shopware 6 work similar to Shopware 5?

Yes, in Shopware 6, "usergroups" are called "Customer Groups".

> *[Shopware 6 documentation](https://docs.shopware.com/en/shopware-6-en/settings/customergroups)*  
> Via the customer groups you have the possibility to define whether the prices in the shop are displayed net or gross.

The `<usergroups>` element is exported and the appropriate `<prices>` are also properly calculated for the relevant usergroup.

*&lt;usergroups>*  
![image](https://user-images.githubusercontent.com/20555112/98535853-17ca5f00-2287-11eb-9ca7-c872f8470629.png)  
*&lt;prices>*  
![image](https://user-images.githubusercontent.com/20555112/98536765-9f649d80-2288-11eb-8320-219bfa26d2c0.png)



* Read more about Customer Groups in the [Shopware 6 documentation](https://docs.shopware.com/en/shopware-6-en/settings/customergroups).