### [Add New Life Stage](#add-new-life-stage)

```php
<?php

add_filter( 'erp_crm_life_stages', function ( $life_stages ) {
   $life_stages['newone'] = 'Newone';
   
   return $life_stages;
});
```

### [Add New Life Stage Plugin](#add-new-life-stage-plugin)

```php
<?php
/*
 * Plugin Name: WP-ERP CRM Custom Life Stages
 */
 
function customize_wperp_crm_life_stages( $life_stages ) {
	
	$life_stages = [
        'lead'        => __( 'Lead', 'wp-erp' ),
        'opportunity' => __( 'Opportunity', 'wp-erp' ),
        'customer'    => __( 'Customer', 'wp-erp' ),
        'repeat_customer'  => __( 'Repeat Customer', 'wp-erp' )
    ];
    
    return $life_stages;
}
add_filter( 'erp_crm_life_stages', 'customize_wperp_crm_life_stages' );
```