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

We replaced "Subscriber" with "Repeat Customer" using the plugin code above; however, the CRM Dashboard is displaying "Leads" instead of "Repeat Customer". 

We've confirmed that this is due to the following code snippet that is hard-coded in ... /erp/modules/crm/views/dashboard.php, lines 34-43:

```php
<?php
    if ( $contact_key == 'customer' ) {
        echo sprintf( _n( '%s Customer', '%s Customers', $contact_value['count'], 'erp' ), number_format_i18n( $contact_value['count'] ), 0 );
    	} else if ( $contact_key == 'opportunity' ) {
        	echo sprintf( _n( '%s Opportunity', '%s Opportunites', $contact_value['count'], 'erp' ), number_format_i18n( $contact_value['count'] ), 0 );
    	} elseif( $contact_key == 'subscriber' ) {
        	echo sprintf( _n( '%s Subscriber', '%s Subscribers', $contact_value['count'], 'erp' ), number_format_i18n( $contact_value['count'] ), 0 );
    	} else {
        	echo sprintf( _n( '%s Lead', '%s Leads', $contact_value['count'], 'erp' ), number_format_i18n( $contact_value['count'] ), 0 );
    }
?>
```

Is there a filter or recommended way to override the dashboard view to display the custom life stages vs the stages hard-coded in the CRM Dashboard? 

Thanks!
