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

### [Problem with CRM Dashboard Display of Custom Life Stages](#dashboard-problem-with-custom-life-stage)

We have confirmed that we can indeed edit life stages using the 'erp_crm_life_stages' filter; however, it looks like the default life stages are hard-coded in the CRM Dashboard. 

We replaced "Subscriber" with "Repeat Customer" using the plugin code above; however, the CRM Dashboard is displaying "Leads" instead of "Repeat Customer". Please see screenshot below. How can we show custom life stages in the CRM Dashboard? Thanks!

![Custom Life Stage Dashboard Issue](https://www.dropbox.com/s/6y8wwl6p6reeqze/WP-ERP-CRM-Custom-Life-Stages.jpg) 