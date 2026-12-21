
Ticket 1 (main.py, welcome): make_greeting() needs a name, but it was called without one. I passed the name argument.

Ticket 2 (main.py, get_product): clean_id() returned the cleaned product ID, but the value was not stored. I saved it in product_id.

Ticket 3 (store.py, calculate_gst): The function used print() instead of return. I changed it to return the GST amount.

Ticket 4 (main.py, checkout): apply_discount() arguments were in the wrong order. I passed subtotal first and percent second.

Ticket 5 (store.py, cart_subtotal): The return statement was inside the loop. I moved it outside to calculate the full cart total.

