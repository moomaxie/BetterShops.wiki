# How to create Sign Shops

## To create a buy shop:

Type into sign attached to a chest:

    [Buy]
    Material
    Price
    Amount​

Example:

    [Buy]
    Wood
    50
    64​

Here you would buy 64 Wood for $50.

## To create a sell shop:

    [Sell]
    Material
    Price
    Amount​

Example:

    [Sell]
    Wood
    50
    64​

Here you can sell 64 Wood for $50.

## You can place a ':' to signify a data value.

Example:

    [Sell]
    Wool:14
    50
    64​

This means that you can only sell Red Wool.

Item ids also work in place of names. So you can use '4' or even 'Cobble' to use Cobblestone.

The color of the first line indicates if you can perform the action.
Red = No
Green = Yes

Place items into the chest to increase stock

## Admin Sign Shops

These shops have infinite stock of the chosen item.

These are NOT placed on chests but can be placed anywhere else.

The permission:
    bettershops.sign.admin
    or
    bettershops.sign.*

is REQUIRED.

They are created the same way as a normal Sign Shop.
