# Interactive Room Divider

## Components:
* VHS Tapes
* Glass
* Copper tape
* ATTiny85



***

## Process:
### Step 1: 
Digitize VHS footage, disassemble tape cases.
Set tapes aside.

[![](https://images.squarespace-cdn.com/content/v1/5c4815f1da02bc7fba53a3f3/1621178942251-UXYIJD6A8KLBAUXSPWQY/ke17ZwdGBToddI8pDm48kKJYfJORgGXfFPsdfAT4r7FZw-zPPgdn4jUwVcJE1ZvWQUxwkmyExglNqGp0IvTJZUJFbgE-7XRK3dMEBRBhUpxMF1NmYypl3b-p55nLNbMsfLmWBrwwL8inVA1zcb2APjJz0LQwqRNIvg5w0G8yMLQ/Screen+Shot+2021-05-16+at+8.28.32+AM.png?format=750w)](https://www.youtube.com/H_arDqnQs48)

***
### Step 2:
Cut VHS cases into paper flowers.

The VHS cases are made of cardboard.  After some trial and error with cut settings, I used my Silhouette Cameo to cut the cases into flowers.  I used [this file](https://svgcuts.com/index.php?main_page=product_info&cPath=45&products_id=82) from svgcuts.com as a template for the pattern.

[![](https://images.squarespace-cdn.com/content/v1/5c4815f1da02bc7fba53a3f3/1621179023635-0CNOPVXCN26AYNP7YIV5/ke17ZwdGBToddI8pDm48kJAJvn4kFufXXaK2rRc9Rl1Zw-zPPgdn4jUwVcJE1ZvWQUxwkmyExglNqGp0IvTJZUJFbgE-7XRK3dMEBRBhUpzj41T9eVZUJlfM8ta9k6wpMHGThXvgzM2gUubxXfZ98gN_UQAUGEH2NyzB__CurCc/Screen+Shot+2021-05-16+at+8.30.10+AM.png?format=750w)](https://www.youtube.com/h2n8pAIKHE4)

![](https://images.squarespace-cdn.com/content/v1/5c4815f1da02bc7fba53a3f3/1621177041999-DOUCVFHW6DWWOWMSU9IV/ke17ZwdGBToddI8pDm48kKXVfAt9LsIMjK8AwFWz8mV7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0k5fwC0WRNFJBIXiBeNI5fI78j0ts3A8z_ZgW0PCOxDSlJi3w2G5bqTleurr0wG3pA/IMG_2209.JPG?format=750w)

***

### Step 3:
Begin flower assembly.

![](https://images.squarespace-cdn.com/content/v1/5c4815f1da02bc7fba53a3f3/1621177039248-9MEW0A0NQ2623B09PARG/ke17ZwdGBToddI8pDm48kKXVfAt9LsIMjK8AwFWz8mV7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0k5fwC0WRNFJBIXiBeNI5fI78j0ts3A8z_ZgW0PCOxDSlJi3w2G5bqTleurr0wG3pA/IMG_2213.JPG?format=750w)

The petals needed to be curled to look more realistic.  I alternated the VHS cover designs and the blank back of the cover to give the flowers more depth.  I used copper tape to make the flowers function as capacitive touch sensors, soldering as needed.

![](https://images.squarespace-cdn.com/content/v1/5c4815f1da02bc7fba53a3f3/1621177047023-MEYHZH1VGTB7VXXAYCX5/ke17ZwdGBToddI8pDm48kKXVfAt9LsIMjK8AwFWz8mV7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0k5fwC0WRNFJBIXiBeNI5fI78j0ts3A8z_ZgW0PCOxDSlJi3w2G5bqTleurr0wG3pA/IMG_2339.JPG?format=750w)

![](https://images.squarespace-cdn.com/content/v1/5c4815f1da02bc7fba53a3f3/1621177054010-WXU7RZ0QKFB0DT1V37WG/ke17ZwdGBToddI8pDm48kK60W-ob1oA2Fm-j4E_9NQB7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0kD6Ec8Uq9YczfrzwR7e2Mh5VMMOxnTbph8FXiclivDQnof69TlCeE0rAhj6HUpXkw/IMG_2345.JPG?format=750w)

I initially planned to use conductive paint, but lost my pen somewhere in the mess I'm looking to critique and examine.  /lolsob

***


### Step 4:

Program the ATTiny85.

I used an Arduino Uno as my ISP to program an ATTiny using the code provided by [High-Low Tech.](http://highlowtech.org/?p=1653)


***


### Step 5:

Diagram the circuit.
![](https://images.squarespace-cdn.com/content/v1/5c4815f1da02bc7fba53a3f3/1621185078153-1PBWUJ6G7GWSLVUVW7IK/ke17ZwdGBToddI8pDm48kLGzfeTj89fNjhxKf4CBKKB7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z5QPOohDIaIeljMHgDF5CVlOqpeNLcJ80NK65_fV7S1UcTZBUdlJAIoZHlcWjl2BZ5jMJDXPRLjJkiAgjkQri3ubSexTd1-frD7527z4SM9QQ/Interactive+Wallpaper+Sketch.png?format=750w)

I drew it out and then made a draft of the circuit with copper tape to get a feel for the workflow and aesthetic elements the tape could provide for the project.

This was particularly helpful in getting an understanding of how thin the strips of tape would need to be in order to avoid contacting multiple legs of the ATTiny and getting a handle on the best way to make them that size.  The ATTiny will be glued in place in the next iteration, but I just placed it here with scotch tape to get a feel for the elements.

I used this to test the tiny/circuit process and prototype different wiring outcomes.


***

### Step 6:

Create base.

This is the step where I got out the gorilla glue and dove into a pile of VHS tapes and broken glass.  

Not super technical, but intense.

***
### Step 7:
Create a general wiring foundation under and around the base.

I used copper tape and wire to wire the circuit.

***
### Step 8:
Place LEDs and cap sensor VHS flowers.

This happened kind of in conjunction with step 7 in order to get the wiring right, but this is the process of going from hidden wires to decorative wires.  I moved the elements around to see how they would best interact with the base I built.

***
### Step 9:
Cleaning up loose ends.

Test the circuit, secure the flowers, put in the battery, solder all the things, and put the piece in place.  