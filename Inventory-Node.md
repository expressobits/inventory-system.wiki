This tutorial teaches you how to work with the Inventory node.

1. [Setup](https://github.com/expressobits/inventory-system/wiki/Inventory-Node/_edit#setup)

2. [Add Items to Inventory](https://github.com/expressobits/inventory-system/wiki/Inventory-Node/_edit#setup)

## Setup

Let's start with an empty scene

![image](https://github.com/expressobits/inventory-system/assets/1673249/73f81121-2288-46d6-b38c-2cf2d3ce63a3)

Add an inventory node, the inventory node is the main structure of this addon.

> **Note:** Understanding the basics is important to understand the flexibility of this addon.

![godot windows opt tools 64_FWHxsDbJGb](https://github.com/expressobits/inventory-system/assets/1673249/29e461a7-fa7e-474a-a89c-2525d0a103cc)

After adding the node, it will display a warning indicating that it needs to configure its database.

> **Note:** The inventoryDatabase is where the item structures and their attributes will be saved, important data, for example, an item's identifier, are contained within this resource.

This tutorial does not cover the database, we will use the database already available in the demo, to understand more about Inventory Database, check the tutorials about it.

![image](https://github.com/expressobits/inventory-system/assets/1673249/a87dd6b1-308c-4712-9483-266e8ae2b836)

Define the database, it should look like this.

![image](https://github.com/expressobits/inventory-system/assets/1673249/2cc35878-e94f-44d9-81f6-14c087b4458a)

In the node inspector, we can see the current inventory slots, we will use it to view what is available within the inventory. Don't change anything now.

![image](https://github.com/expressobits/inventory-system/assets/1673249/2c76aa84-34bc-46c3-8d1e-7fda7c2a38a5)

Create a test script on the parent node of the inventory node, it will be used for all our tests from now on.

![godot windows opt tools 64_elGgAzjtnD](https://github.com/expressobits/inventory-system/assets/1673249/b62be47d-67b6-4516-8183-e5a77fd02493)

## Add Items to Inventory




![Add node to script](https://github.com/expressobits/inventory-system/assets/1673249/9e696bdd-eb3b-49b8-b270-f0a5cefebe57)

