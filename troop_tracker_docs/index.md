---
title: About
layout: docs
---

This is the main documentation page for the troop tracker site.

* Do not remove this line (it will not be displayed)
{::options toc_levels="2..5" /}
{:toc}

## Your Account

When you first log in to the troop tracker, you'll see your Account page. This page will let you change your username or password, and open any troops you have access to. If you have access to two or more troops, you'll an option for inter-troop cookie transfers. For more information about transfers, see [below](#cookie-transfers).

## Troops

The troop page is the main page; you'll be able to access most features from a specific troop's page:

 - View the current balance
 - Search, add and import [orders](#orders)
 - Search and add [cookie transfers](#cookie-transfers)
 - View the troop dashboard
 - Manage [scouts](#scouts)
 - Manage troop [inventories](#inventories)

## Scouts

Of course the central part of this tracker is scouts. Each troop has a number of scouts; you can add, edit and delete them as needed.

When you add a scout, you have some options for associating them with a specific [inventory](#inventories):

 - You can _not_ associate a scout with an inventory.
 - You can create a custom inventory for the scout (e.g. named "Cool Inventory")
 - You can create the default inventory (_[Scout Name]'s Inventory_)
 - You can select an existing inventory to associate with the scout.

## Inventories

Inventories are stores of cookies. You can use them to track your cookie balance as [orders](#orders) are fulfilled throughout cookie season.

Typically, you'll have a troop inventory, and an inventory for each scout. This is a typical inventory flow through the cookie season:

 1. The initial order of cookies is added to the troop inventory.
 2. Cookies are dispersed to various scout inventories
 3. Scout inventories are depleted as orders are fulfilled; inventories can be replenished from the main troop inventory (or other inventories).
 4. At the end of the cookie season, cookies might be transferred to other troop inventories if you have a surplus

For more information about these inventory transfers, see [Transfers](#cookie-transfers) below.

## Orders

Orders are pretty much what you'd expect: An order of cookies. Orders consist of the following:

 - __Order ID__, either from Digital Cookie or a random ID
 - Which __troop__ the order is for
 - The order __method__ (digital or in-person). Note that in-person orders can either come from Digital Cookie or some other source.
 - The order __status__
   - For in-person orders, the status will either be "Awaiting Delivery" or "Order Complete". 
   - Digital orders may also have a status of "Shipped".
   - The status can either be updated manually or from a Digital Cookie [data extract](#digital-cookie-data-extracts).
 - What __scout__ (if any) is associated with the order
 - Date/time of the order
 - Customer information (name, address and email)
 - What __inventory__ is associated with the order (see [inventories](#inventories) below)
 - Who added the order, and when it was added

### Searching Orders

The __Order Search__ page lets you search for orders using the following criteria:

 - Order ID
 - Order Year (Note that there's a 2-month lead from the calendar year. For example, orders placed in December 2026 belong to Order Year 2027)
 - Scout
 - Order Method and Status

<details>
<summary>See it in action!</summary>

<img src="./assets/order_search.gif">

</details>

### Digital Cookie Data Extracts

You can download an order spreadsheet from Digital Cookie and import it into the troop tracker. Orders already entered will be updated (e.g. from "Awaiting Delivery" to "Order Complete"), and new orders will be added. 

![](./assets/order_import.png)

The file must be an Excel spreadsheet (`.xlsx`).

When ingesting an order spreadsheet, you can specify the following:

 - Scout: If the scout is not identified on the spreadsheet, the selected scout will be added to all ingested orders.
 - Inventory Option: You can specify whether to _not_ associate an inventory with an order, use the default, or select an inventory to associate with all added orders.

When adding the file, you can either click "Choose Order File" or drag the file onto the web page.

<details>
<summary>See it in action!</summary>

<img src="./assets/order_import.gif">

</details>

After you import the orders file, the added/updated orders will show at the bottom of the page: You can navigate to the order pages just as you can with the Order Search page.

## Cookie Transfers

You can think of cookie transfers as the other side of the "cookie transaction" coin (with the other side being [orders](#orders)). A transfer represents cookies moving from one inventory to another inventory. 

There are a number of different types of transfers (note that they all end up going in the same place in the backend).

 - __Intra-Troop Transfer__: Cookies move between inventories within the same troop
   - These can be transfers from the troop inventory to a scout inventory, or between scouts.

   <details>
   <summary>See example</summary>

   <em>Giving 1 carton each to Isadora</em>

   <img src="./assets/intra_troop_transfer.png" />


   </details>

 - __Inter-Troop Transfer__: Cookies move across troops (e.g. from Troop 1234 to Troop 2345)

   <details>
   <summary>For example</summary>
   
   <em>Transferring 1 carton each from Troop 2264 to Troop 1234</em>

   <img src="./assets/inter_troop_transfer.png" />
   </details>

 - __Donation Conversion__: This is generally a subset of intra-troop transfers, where you're subtracting a specific cookie balance and adding to the donation balance. See [below](#donation-conversions) for more information.

In all cases, you can specify in the transfer screen whether to move cookies in terms of _boxes_ or _cartons_ (generally 12 boxes to a carton).

Some additional notes about transfers:

 - While the "To" inventory is always required, the "From" inventory is optional. This is useful for adding to the troop inventory at the start of the season, as well as donation conversions described [below](#donation-conversions).
 - Cookie quantities specified in a transfer can be negative. This is mainly used for donation conversions. However, while you can technically specify 0 as a quantity, you won't see the entry when it's saved.

### Donation Conversions

Donation conversions are a special type of transfer. When you order cookies at the beginning of the season, you don't order a certain number of "donation" boxes&hellip;the donations come from actual boxes like Thin Mints or Trefois. Therefore, when an order comes in for donations, you'll need to at some point determine what type of cookie that donation counts toward. You can do that with a special type of cookie transfer (you'll access the transfer screen the same way, but how you fill it out will be a little different):

 - Leave the "From Inventory" blank, since you're just converting cookies in a specific inventory.
 - Enter the amount of donations as a positive number, and the cookies you're converting the donation to as a _negative_ number.

<details>
<summary>For example</summary>

<p>Converting 2 adventurefuls and 3 Caramel Chocolate Chip cookies to donation boxes

<p><img src="./assets/donation_conversion.png" />

</details>