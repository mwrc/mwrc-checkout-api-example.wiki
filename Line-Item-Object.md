#Line-Item Object

####Description
The object contains all the detailed information related to specific order.

####Attributes
Name|Type|Description
---|---|---|---
name|string|
permalink|string|
product_id|object|Order prompt groups *(Not currently supported)*
order_detail_id|object|
exact_product_id|object|
quantity|array|
brand_entity_id|object|
licensee_entity_id|object|
retailer_entity_id|object|
gift_card|number|Not supported
product_prompt_groups|object|Not supported
product_name_link|string|
unit_price|number|
unit_price_formatted|string|
quantity_price|number|
quantity_price_formatted|string|
part_number|string|The products part number (alt_sku_inventory field from the MWRC system)
retailer|string|The retailer name associated with this product in the cart.
configs|object|An object with a key of config name and value of config value
extra_summary|string|
extra_cart|string|Not currently supported
image|string|Relative path to the products image
full_sku|string|The products full_sku

#### Example Object
```
{
    "name": "Micro Vario Carbon",
    "permalink": "micro-vario-carbon",
    "product_id": "62712",
    "order_detail_id": "3550292",
    "exact_product_id": "355653",
    "quantity": "1",
    "brand_entity_id": "294925",
    "licensee_entity_id": "294927",
    "retailer_entity_id": "317749",
    "gift_card": "no",
    "product_prompt_groups": null,
    "product_name_link": "<a href=\"http://rei1071.devel2.mwrc.net/en/product.php?product_id=62712&show_menu=yes\">Micro Vario Carbon</a>",
    "unit_price": 199.95,
    "unit_price_formatted": "$199.95",
    "quantity_price": 199.95,
    "quantity_price_formatted": "$199.95",
    "part_number": "T6322274",
    "retailer": "REI #107",
    "configs": "configs": {
        "Color": "Red"
    },
    "extra_summary": "",
    "extra_cart": "",
    "image": "/images/dyn/sitemin_file.php?table=product_images&primary=product_image_id&value=208831&field=image&filename=T6322274_thumb1.jpg",
    "full_sku": "T6322274"
}
```