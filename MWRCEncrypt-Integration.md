##Step 1 - Setup:

Include PGP Encrypt Public key generator and MWRCEncrypt library:

```
<script language="Javascript" src="https://[RETAILER-SUDOMAIN]/js/keys/create.js" type="text/javascript"></script>
<script language="Javascript" src="https://[RETAILER-SUDOMAIN]/js/library/MWRCEncrypt.min.js" type="text/javascript"></script>
````

* create.js - Creates a PGP public key and stores it in a javascript variable `mwrc_pubkey`. An `mwrc_keyid` is also created.
* MWRCEncrypt.min.js - The minified encrypt library

##Step 2 - Encrypt Card:

Before the [place order](https://github.com/mwrc/mwrc-checkout-api/wiki/Place-Order) API endpoint can be requested the credit details for the customer need to be encrypted.
Below is a snippet of code illustrating how this is done.
To see a full example form with everything put together. [Click here](https://github.com/mwrc/mwrc-checkout-api-example/blob/master/checkout.php)
```
<html>
<head>

<!-- jQuery library -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>

<!-- MWRC Encrypt Key Generator -->
<script language="Javascript" src="https://[RETAILER-SUDOMAIN]/js/keys/create.js" type="text/javascript"></script>

<!-- MWRC Encrypt library -->
<script language="Javascript" src="https://[RETAILER-SUDOMAIN]/js/library/MWRCEncrypt.min.js" type="text/javascript"></script>

<script language="Javascript" type="text/javascript">
        
$(document).ready(function (){

    // Intercept the form submission in order to encrypt the credit card information
    $('#place_order').click(function(e) {
    
        //Get the credit details directly from the form inputs
        var cc_num = $('#card_number').val();
        var cc_cvv = $('#card_cvv').val();
        var cc_exp_m = $('#card_exp_m').val();
        var cc_exp_y = $('#card_exp_y').val();
    
        // Pass the credit card details to the encrypt() method. Encrypted card data created and stored within the lirbary object
        if(MWRCEncrypt.encrypt(cc_num, cc_cvv, cc_exp_m, cc_exp_y)) {
            
            // Update the form with the encrypted card data. Pass the hidden fields id attribute.
            MWRCEncrypt.updateForm('enc_data');
            
            // Finally, submit the form for processing...
            $('#final_checkout').submit();
        } else {
            throw "Unable to encrypt credit card data.";
        }
        
        return false;
        
    });

});

</script>

</head>

<body>

<h3>Enter Credit Card</h3>

<form action="./checkout.php" method="post" id="final_checkout" name="final_checkout">

<input type="hidden" id="enc_data" name="enc_data" value="" />

<div class="form-group">
    <label for="card_number">Card Number</label>
    <!-- This input field must not have the name attribute so that it is not submiited with the form --> 
    <input type="text" class="form-control" id="card_number" placeholder="Card Number" maxlength="16">
</div>

<div class="form-group">
    <label for="card_cvv">Card CVV</label>
    <!-- This input field must not have the name attribute so that it is not submiited with the form -->             
    <input type="text" class="form-control" id="card_cvv" placeholder="Card CVV" maxlength="4">
</div>

<div class="form-group">
    <label for="card_exp_m">Card Exp. MM</label>
    <!-- This input field must not have the name attribute so that it is not submiited with the form -->             
    <select id="card_exp_m" class="form-control">
        <option value="">MM</option>
        <?php for($i=1;$i<=12;$i++): ?>
        <option value="<?php echo $i ?>"><?php echo $i ?></option>
        <?php endfor; ?>
    </select>
</div>

<div class="form-group">
    <label for="card_exp_y">Card Exp. YYYY</label>
    <!-- This input field must not have the name attribute so that it is not submiited with the form -->             
    <select id="card_exp_y" class="form-control">
        <option value="">YYYY</option>
        <?php for($i=date("Y"); $i<=date("Y")+10; $i++): ?>
        <option value="<?php echo $i ?>"><?php echo $i ?></option>
        <?php endfor; ?>
    </select>
</div>

<button type="submit" name="place_order" id="place_order" value="checkout">Place Order</button>


</form>

</body>

```