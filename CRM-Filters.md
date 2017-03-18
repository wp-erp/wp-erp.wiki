### [Add New Life Stage](#add-new-life-stage)

```php
<?php

add_filter( 'erp_crm_life_stages', function ( $life_stages ) {
   $life_stages['newone'] = 'Newone';
   
   return $life_stages;
});
```
