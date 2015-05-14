#Line-Item Object

####Description
The object contains all the detailed information related to specific order.

####Attributes
Name|Type|Description
---|---|---|---
name|string|Product name
permalink|string|Product permalink
product_id|integer|Product id in MWRC system
exact_product_id|integer|Exact product id in MWRC system
order_detail_id|integer|Order detail id for this line-item
brand_entity_id|integer|Brand id associated with this product
licensee_entity_id|integer|Licensee id associated with this product
retailer_entity_id|integer|Retailer id associated with this line-item
quantity|integer|Quantity in cart for this line-item
product_prompt_groups|object|Not currently supported
product_name_link|string|Product name with link to the product detail page
unit_price|integer|Unit price for this product
unit_price_formatted|string|Unit price for this product with formatting
quantity_price|integer|Total price for this line item
quantity_price_formatted|string|Total price for this line item with formatting
part_number|string|The products part number (alt_sku_inventory field from the MWRC system)
retailer|string|The retailer name associated with this product in the cart.
configs|object|An object with a key of config name and value of config value
extra_summary|string|Misc. summary text
extra_cart|string|Not currently supported
image|string|Relative path to the products image
image_uri|string|Fully qualified URI to the product image
full_sku|string|The products full_sku

#### Example Object
```
{
    "name": "Alpine Stick S",
    "permalink": "alpine-stick-s",
    "product_id": 59659,
    "exact_product_id": 341159,
    "order_detail_id": 3550793,
    "brand_entity_id": 294925,
    "licensee_entity_id": 294927,
    "retailer_entity_id": 318903,
    "quantity": 1,
    "product_prompt_groups": null,
    "product_name_link": "<a href=\"http://docsskihaus2.devel2.mwrc.net/en/product.php?product_id=59659&show_menu=yes\">Alpine Stick S</a>",
    "unit_price": 169.95,
    "unit_price_formatted": "$169.95",
    "quantity_price": 169.95,
    "quantity_price_formatted": "$169.95",
    "part_number": "691957142860",
    "retailer": "DOC'S SKI HAUS",
    "configs": {
        "Pole Length": "120 cm"
    },
    "extra_summary": "",
    "extra_cart": "",
    "image": "/images/dyn/sitemin_file.php?table=product_images&primary=product_image_id&value=189340&field=image&filename=alpineStickS_small.jpg",
    "image_uri": "http://rei1071.devel2.mwrc.net/images/dyn/sitemin_file.php?table=product_images&primary=product_image_id&value=208831&field=image&filename=T6322274_thumb1.jpg",
    "full_sku": "6376705-120"
}
```