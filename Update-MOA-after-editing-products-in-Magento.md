To display updated product information in MOA which has been edited in the Magento backend:
- clear the Laravel cache by running `php artisan cache:clear` from `api/` directory
- cache the new product collection by running `php artisan products` from `api/` directory
- restart the Node server