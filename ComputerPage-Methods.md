
## selectDesktopType():

Description: selects a desktop model that is specified by the ```type``` argument, and will add its' associated price to ```totalPrice``` for accurate price validation.

Argument options:
type - ```cheap``` and ```expensive```.

***

## selectCpu():

Description: selects CPU that was specified by the ```type``` argument and will add its' associated price to ```totalPrice``` for accurate price validation.

Argument options:
type - ```fast```, ```medium```, and ```slow```.

## selectRam():

Description: selects RAM that was specified by the ```type``` argument and adds its' associated price to ```totalPrice``` for accurate price validation.

Argument options:
type - ```2gb```, ```4gb```, and ```8gb```.

## selecthdd():

Description: selects a HDD capacity that is specified by the ```size``` argument and adds its' associated price to ```totalPrice``` for accurate price validation.

Argument options:
type - ```320gb``` and ```400gb```.

## selectSoftware():

Description: select one or more pieces of additional software and their associated prices will be added to ```totalPrice``` for accurate price validation.

Argument options:

- ```imageViewer``` - Boolean
- ```officeSuite``` - Boolean
- ```otherOfficeSuite``` - Boolean

## quantity():

Description: fills out the quantity (Qty.) field with a desired number and multiplies the total price of one computer by the quantity.

Argument options:

- ```num``` - Integer.

## addToCart():

Description: selects and clicks the "Add to cart" button.


