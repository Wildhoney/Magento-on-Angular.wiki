Might be obvious, but It took me some time to figure out how to display updated product information in MOA which has been edited in the Magento backend:
- clear the Laravel cache by running `php artisan cache:clear`
- cache the new product collection by running `php artisan products`
- restart the Node server