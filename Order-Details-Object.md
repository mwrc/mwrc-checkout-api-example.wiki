#Order Details Object

####Description
The object contains all the detailed information related to specific order.

####Attributes
Name|Type|Description
---|---|---|---
licensee_ship_from|object|This is an object that has a key of the licensee id, the value is the licensee's city and state.
licensee_ship_amount|object|This is an object where the key is the licensee's id and the value is an object containing the shipping amounts for that specific licensee.
order_prompt_groups|object|Order prompt groups *(Not currently supported)*
items|object|This is an object that has a key of the order_detail_id and the value is a shopping cart [Line-Item object] (/mwrc/mwrc-checkout-api/wiki/Line-Item-Object).
totals|object|[Order Totals object] (/mwrc/mwrc-checkout-api/wiki/Order-Totals-Object)
related_products|array|An array of related products
ship_to_retailer_address|object|Ship to retailer address object *(Not currently supported)*
available_ship_to_countries|object|This is an object that has a key of the country id, the value is an object containing country abbreviation and name.
ship_to_address_cust|object|An object containing normalized address information related to the customers shipping address
item_quantity|integer|The number of items in the shopping cart
item_quantity_by_licensee|object|An object with a key of the licensee id and a value of the number of items in the  cart for that given licensee.
remaining_orderable_qty|object|An object with a key of product_id and values of remaining quantity

#### Example Object
```
{
    "licensee_ship_from": {
        "294927": "Buffalo, NY"
    },
    "licensee_ship_amount": {
        "294927": {
            "max_ship_credit": 0,
            "shipping_raw": 0,
            "shipping_formatted": "$0.00"
        }
    },
    "order_prompt_groups": null,
    "items": {
        "3550292": {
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
            "configs": [],
            "extra_summary": "",
            "extra_cart": "",
            "image": "/images/dyn/sitemin_file.php?table=product_images&primary=product_image_id&value=208831&field=image&filename=T6322274_thumb1.jpg",
            "full_sku": "T6322274"
        },
        "000000": {...},
        "000000": {...}
    },
    "totals": {
        "subtotal": {
            "0": {
                "raw": 984.7,
                "formatted": "$984.70"
            },
            "brand": {
                "294925": 984.7
            },
            "licensee": {
                "294927": 984.7
            },
            "brand_formatted": {
                "294925": "$984.70"
            },
            "licensee_formatted": {
                "294927": "$984.70"
            }
        },
        "shipping": "$0.00",
        "shipping_raw": 0,
        "tax": "$93.55",
        "tax_raw": 93.55,
        "grand_total": "$1,078.25",
        "grand_total_raw": 1078.25
    },
    "related_products": [],
    "ship_to_retailer_address": {
        "record": null,
        "formatted": ""
    },
    "available_ship_to_countries": {
        "1": {
            "abbrev": "US",
            "name": "United States"
        }
    },
    "ship_to_address_cust": {
        "country_id": "1",
        "country_abbrev": "US",
        "country_rec": {
            "country_id": "1",
            "continent_id": "4",
            "name": "United States",
            "abbrev": "US",
            "abbrev3": "USA",
            "phone_code": "1",
            "uses_postal_code": "yes",
            "is_eu": "no"
        },
        "state_id": "5",
        "state_abbrev": "CA",
        "state_other": "CA",
        "city": "Culver City",
        "postal_code": "90230",
        "residential_address": 1,
        "signature_required": 0
    },
    "item_quantity": 3,
    "item_quantity_by_licensee": {
        "294927": 3
    },
    "remaining_orderable_qty": {
        "51189": "101",
        "62712": "996",
        "62717": "998"
    }
}
```